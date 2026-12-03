---
title: "loader-03——FreeBSD UEFI Loader Entry: From _start to main"
author: ["Hongbin Qu"]
date: 2026-11-20T00:00:00+08:00
tags: ["UEFI", "assembly", "ABI", "relocation"]
categories: ["FreeBSD"]
draft: false
---

## Summary {#summary}

FreeBSD-src revision `a0a11b87f4f1` , amd64 EFI loader. This note follows the assembly entry, self-relocation, firmware interfaces, heap setup and argument construction. It covers stage A3 in [the boot overview]({{< relref "boot-to-kernel" >}}): firmware has loaded the program; startup code prepares execution before loader device initialization.

```text
firmware -> _start -> self_reloc -> back to _start -> efi_main -> main
```


## Why this design {#why-this-design}

The EFI entry uses the Microsoft x64 ABI; ordinary C functions here use System V AMD64 conventions. Assembly adapts arguments and stack alignment, while a small C routine fixes address-dependent data. The loader then establishes its own allocation environment before using malloc.

A likely benefit of this split is a smaller assembly entry, with table traversal and argument parsing expressed in C. That benefit is inferred from the implementation; no author rationale was established in this session. Early C functions must still avoid facilities that are not ready yet.


## \_start: stack and argument adaptation {#start-stack-and-argument-adaptation}

`stand/efi/loader/arch/amd64/start.S:42-60` :

```asm
subq $8, %rsp
pushq %rcx
pushq %rdx
lea ImageBase(%rip), %rdi
lea _DYNAMIC(%rip), %rsi
popq %rcx
popq %rdx
pushq %rcx
pushq %rdx
call self_reloc
popq %rdi
popq %rsi
call efi_main
```

The firmware supplies a usable stack and 64-bit execution environment. RCX holds the image handle H and RDX holds the system-table pointer T. The eight-byte adjustment provides the required alignment before the C calls: at entry RSP is 8 modulo 16; before each call it is 0 modulo 16. CALL pushes another eight-byte return address.

The pushes preserve the EFI parameters across self-relocation. The intermediate pops and pushes reverse their stack order:

```text
After first two pushes, stack top first: T, H, padding, firmware return
After pop/pop/push/push:                H, T, padding, firmware return
After self_reloc returns and two pops:  RDI=H, RSI=T
```

RDI and RSI first receive the actual image base and dynamic-table address for `self_reloc` . RIP-relative LEA computes addresses without reading memory at those addresses. The C functions may overwrite caller-saved registers; the original parameters remain on the stack.


## self_reloc: make absolute addresses correct {#self-reloc-make-absolute-addresses-correct}

`amd64.ldscript:3-8` sets the entry to `_start` and links the image at zero. `self_reloc.c:78-95` scans the dynamic table to obtain the relocation table, total size and entry size. On amd64 the records are `Elf64_Rela` . Relative relocations are processed as follows:

```c
newaddr = (Elf_Addr *)(rel->r_offset + baseaddr);
*newaddr = baseaddr + rel->r_addend;
```

With load base B, record offset O and addend A, write B+A to address B+O. For B=0x400000, O=0x2000 and A=0x1234, write 0x401234 at 0x402000. The routine relies on a zero link base; it is a limited relocator, not a general dynamic linker. Scanning D dynamic entries and R relocation records takes O(D+R).

`start.S:66-75` supplies a dummy PE relocation section. The linker/build keeps the ELF dynamic and relocation sections in the EFI output; `self_reloc` applies the relevant internal relocations. See `stand/efi/loader/Makefile:123-150` .


## efi_main: establish basic services {#efi-main-establish-basic-services}


### Save firmware interfaces and try text mode {#save-firmware-interfaces-and-try-text-mode}

`efi_main.c:87-96` stores the image handle and table pointers:

```c
IH = image_handle;
ST = system_table;
BS = ST->BootServices;
RS = ST->RuntimeServices;
```

A GUID identifies the optional console-control protocol. If lookup succeeds, the code attempts text mode; it ignores the SetMode result. Protocols expose typed interfaces, often through function-pointer tables. Firmware owns these service tables; the globals retain pointers to them.


### Allocate a heap and initialize logging {#allocate-a-heap-and-initialize-logging}

`efi_main.c:98-111` requests 64 MiB using `AllocatePages(AllocateAnyPages, EfiLoaderData, ...)` . Failure is printed through firmware ConOut and exits the application. Success passes the interval [heap, heap+heapsize) to `setheap` , enabling the loader allocator, then calls `tslog_init` .

EFI pages are 4096 bytes: 64 MiB / 4096 = 16384 pages. `stand/libsa/sbrk.c:39-44` aligns the heap start and records capacity. `stand/common/tslog.c:39-49` allocates a log buffer after the heap is available.


### Obtain image information and construct argv {#obtain-image-information-and-construct-argv}

`efi_main.c:113-192` opens Loaded Image Protocol using IH. The resulting structure supplies the parent handle, file path, load options and their byte size. Lookup failure calls `efi_exit` .

Optional load options are copied into a mutable CHAR16 buffer. The ASCII heuristic is the actual condition `LoadOptionsSize == strlen(LoadOptions) + 1` ; the preceding comment uses different wording, so the executable condition is authoritative. ASCII bytes are widened, otherwise the existing data are copied. This is not general character-encoding detection.

Program-name insertion uses a heuristic based on parent and device-path information; the code includes a TODO. It counts words, allocates a pointer vector, then replaces separators with zero terminators. Separators are spaces, tabs and newlines; quoting and escaping are not implemented.

```text
Example with an inserted program name:
LoadOptions: -s boot_verbose=YES
argc = 3
argv = ["loader.efi", pointer into args, pointer into args, NULL]
args = "-s\0boot_verbose=YES\0"     (CHAR16 elements)
```

Two scans take O(n) time. The pointer array and copied option buffer use loader heap storage. Individual arguments point into that buffer; an inserted program name points to a literal. These allocations remain available while main executes, and this routine does not free them individually before the final exit path.


### Call main and handle return {#call-main-and-handle-return}

`efi_main.c:194-196` calls `main(argc, argv)` . If main returns, efi_exit checks whether Boot Services remain active. When they do, it frees the heap and invokes `BS->Exit` ; when they do not, it requests a cold reset through Runtime Services. `__unreachable()` records that control is not expected to return.

The assembly has `addq $8, %rsp; ret` as a return epilogue, but the current C exit path normally terminates first. Normal kernel handoff happens deeper in the loader and does not return here as a successful ordinary call.


## Key source locations {#key-source-locations}

-   `stand/efi/loader/arch/amd64/start.S:42-75` , `_start` : entry adaptation and dummy relocation section.
-   `stand/efi/loader/arch/amd64/amd64.ldscript:3-8` : entry and zero link base.
-   `stand/common/self_reloc.c:66-123` , `self_reloc` : relocation traversal.
-   `stand/efi/loader/efi_main.c:36-46` , `efi_exit` : termination behavior.
-   `stand/efi/loader/efi_main.c:76-196` , `efi_main` : service pointers, heap and arguments.
-   `sys/sys/efi-edk2.h:44-53` : EFIAPI selects ms_abi on standalone amd64.
-   `sys/contrib/edk2/Include/Protocol/LoadedImage.h:43-72` : image protocol structure.
-   `stand/efi/loader/main.c:1329` : next loader initialization entry.


## Glossary {#glossary}

| 中文 | English            | Meaning                                       |
|----|--------------------|-----------------------------------------------|
| 调用约定 | calling convention | Rules for arguments, registers and stack      |
| 重定位 | relocation         | Fixing addresses for the actual load location |
| 句柄 | handle             | Firmware object identifier                    |
| 协议 | protocol           | GUID-identified firmware interface            |
| 堆   | heap               | Region used by dynamic allocation             |


## Self-check {#self-check}

-   Q: Why preserve the EFI parameters? A: self_reloc may overwrite caller-saved registers; efi_main still needs the original values.
-   Q: Why copy LoadOptions? A: Argument splitting writes zero terminators into its buffer.
-   Q: Is main the kernel entry? A: It is the loader's own initialization function.


## Next steps {#next-steps}

-   [ ] Read `main` through its call to `interact` .
-   See [why assembly can call C before a full runtime exists]({{< relref "assembly-c-calls" >}}).
