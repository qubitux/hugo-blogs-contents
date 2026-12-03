---
title: "loader-02——Why Boot Assembly Can Call C Functions"
author: ["Hongbin Qu"]
date: 2026-11-20T00:00:00+08:00
tags: ["assembly", "C", "linking", "ABI"]
categories: ["FreeBSD"]
draft: false
---

## Summary {#summary}

C is compiled before boot. Its machine instructions are linked together with the assembly instructions in one loader image. At runtime, the CPU follows machine instructions. The startup entry can call a compiled C function, return to assembly, and call another function as soon as their execution and ABI requirements are satisfied.

Example: FreeBSD-src `a0a11b87f4f1` , amd64 EFI entry `_start` calls `self_reloc` and `efi_main` . See [the entry walkthrough]({{< relref "uefi-loader-entry" >}}).


## Build order and execution order {#build-order-and-execution-order}

```text
Before boot:
start.S      -> preprocess/assemble -> start.o
self_reloc.c -> compile/assemble    -> self_reloc.o
efi_main.c   -> compile/assemble    -> efi_main.o
                         linker + format conversion -> loader.efi

During boot:
firmware loads the image
  -> _start machine instructions
  -> CALL self_reloc machine instructions
  -> RET to _start
  -> CALL efi_main machine instructions
  -> main
```

`stand/efi/loader/Makefile:25-35` lists the C sources; `arch/amd64/Makefile.inc:1-6` includes `start.S` . The linker script selects `_start` as entry; the build converts the linked ELF artifact into EFI format.


## Why startup still uses assembly {#why-startup-still-uses-assembly}

Generated C code assumes an appropriate CPU mode, usable stack, ABI-compliant arguments and accessible data. Startup assembly can prepare these conditions directly. A C function can run as soon as its own requirements are satisfied; the complete allocator, console and filesystem need not all exist first.

UEFI already supplies a 64-bit environment and usable stack here. `_start` aligns the stack and adapts arguments. `self_reloc` uses local variables and supplied pointers, with no malloc call. `efi_main` establishes a heap before later allocations. The standalone build uses `-ffreestanding` in `stand/defs.mk:156` .

From this implementation, a likely benefit of gradual initialization is that only a small part needs architecture-specific assembly, while the main algorithms can be expressed in C. This is an inferred benefit rather than a verified statement of author intent. Early functions must still control their dependencies: each service must be implemented and initialized before use.


## What CALL and RET do {#what-call-and-ret-do}

An ordinary near CALL saves the address of the next instruction on the stack and transfers control. A matching RET retrieves the return address. Caller and callee also agree on argument registers, stack alignment, register preservation and return values through the ABI.

```text
Before CALL:            After CALL, at callee entry:
RSP -> caller data      RSP -> return address
                             caller data
```

The linker resolves the function symbol to the appropriate machine-code address. CALL then transfers execution to that address using the same instruction semantics regardless of the source language. Returning to assembly after a C function is normal; the image may alternate between both kinds of source many times.


## Calling before relocation {#calling-before-relocation}

If call site P and target F move together by B, their distance is unchanged:

```text
(B + F) - (B + P) = F - P
For an encoded relative CALL, P means the next instruction address.
```

RIP-relative address calculation and suitable relative calls let the early code locate its own contents. The amd64 build enables `-fPIC` . Data requiring an absolute runtime address are then repaired by `self_reloc` using the actual base address. This explains bootstrapping a relocator; it does not imply every arbitrary C function can execute before relocation.


## Data structures and lifetime {#data-structures-and-lifetime}

-   Object files contain machine instructions, symbols and relocation information used during linking.
-   The runtime stack preserves the two EFI parameters across `self_reloc` . They are then moved to RDI/RSI for `efi_main` .
-   The dynamic table and relocation records reside in the loaded image. They are input to address repair before general loader initialization.
-   Stack temporaries belong to a call's execution lifetime; heap allocation is a separate facility. The entry sequence studied here is a sequential call chain.


## Key source locations {#key-source-locations}

-   `stand/efi/loader/arch/amd64/start.S:42-60` : actual assembly-to-C calls.
-   `stand/efi/loader/arch/amd64/amd64.ldscript:3-8` : entry and link base.
-   `stand/efi/loader/arch/amd64/Makefile.inc:13` : position-independent code.
-   `stand/common/self_reloc.c:66-123` : early C without allocator use.
-   `stand/efi/loader/efi_main.c:98-106` : establish the heap.
-   `sys/sys/efi-edk2.h:44-53` : firmware-call ABI annotation.


## Pitfalls and misconceptions {#pitfalls-and-misconceptions}

-   Executing assembly first does not require finishing all assembly code before any C function runs.
-   The CPU does not interpret C source at boot, and it does not wait for main before executing compiled C.
-   Freestanding C does not require an already running OS; each used service still needs an implementation and initialized prerequisites.
-   This startup borrows an existing firmware stack. Other boot contexts may need assembly to create one first.


## Glossary {#glossary}

| 中文   | English                   | Meaning                                                    |
|------|---------------------------|------------------------------------------------------------|
| 目标文件 | object file               | Compiled code plus link-time information                   |
| 链接   | linking                   | Combining code and resolving symbol references             |
| 调用约定 | calling convention        | Contract between caller and callee                         |
| 独立运行环境 | freestanding environment  | C execution without the assumptions of a hosted OS process |
| 位置无关代码 | position-independent code | Code designed to work at varying load locations            |


## Self-check and paper exercise {#self-check-and-paper-exercise}

-   Q: Must malloc work before any C function can run? A: Only a function requiring it needs that facility; the early relocator does not.
-   Q: What makes assembly-to-C calls possible? A: Compiled machine code, a resolved target and matching execution/ABI requirements.
-   Exercise: Set H=0x1111 and T=0x2222, follow the pushes/pops in start.S. Expected before efi_main: RDI=H and RSI=T. This checks argument preservation and ordering without running code.


## Next steps {#next-steps}

-   [ ] Read `self_reloc` and identify every runtime facility it actually uses.
-   Return to [the full boot sequence]({{< relref "boot-to-kernel" >}}).
