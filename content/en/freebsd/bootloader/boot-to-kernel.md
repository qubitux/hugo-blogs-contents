---
title: "loader-01——FreeBSD Boot: From CPU Reset to the Kernel Entry"
author: ["Hongbin Qu"]
date: 2026-11-20T00:00:00+08:00
tags: ["bootloader", "UEFI", "BIOS", "Lua"]
categories: ["FreeBSD"]
draft: false
---

## Summary {#summary}

Source revision: FreeBSD-src at `a0a11b87f4f1` . Scope: an x86-64 PC booting from a local disk, using the Lua loader and an ordinary ELF kernel. Other architectures and boot configurations have different paths.

The main CPU begins booting by leaving reset and fetching firmware instructions at its architecturally defined reset entry. Firmware initialization precedes the FreeBSD bootstrap. The power-up and reset discussion below describes general hardware principles. This session did not inspect a motherboard firmware image, so the exact first instruction and board-specific initialization order remain unverified.


## Why this design {#why-this-design}

BIOS boot blocks have limited fixed storage; progressively larger stages reach a filesystem and then the full loader. UEFI can directly load an EFI executable from the EFI System Partition (ESP). See `sbin/reboot/boot_i386.8:60-66` and `stand/man/loader.efi.8:39-67` .

The code separates Lua configuration and menu policy from native loading and platform handoff. A likely practical benefit is that the interface can be customized through scripts. This is an interpretation of the implementation rather than a documented statement of author intent. The loader also needs an interpreter and a path for handling script errors.


## Ordered boot sequence {#ordered-boot-sequence}


### Common beginning {#common-beginning}

1.  Platform power and clocks stabilize and reset is released. Other platform controllers may already be running.
2.  On modern x86, the initial CPU instruction fetch is at physical address `0xFFFFFFF0` . Platform hardware maps firmware there. The exact first instruction is firmware-specific and was not inspected.
3.  Firmware initializes enough CPU, chipset, DRAM, console and storage facilities to load a program. Exact internal ordering varies by firmware.
4.  Firmware selects a boot option. BIOS and UEFI paths then diverge.


### UEFI path {#uefi-path}

1.  Firmware loads an EFI program from the FAT ESP. The amd64 fallback path is `/EFI/BOOT/BOOTX64.EFI` ; a configured boot entry can choose another path. FreeBSD commonly places its loader there. See `share/man/man8/uefi.8:43-82` .
2.  Execution reaches `_start -> self_reloc -> efi_main -> main` . Details: [UEFI loader entry]({{< relref "uefi-loader-entry" >}}).
3.  The loader initializes the console, cache and device access, selects `currdev` and enters `interact()` . See `stand/efi/loader/main.c:1329-1636` .
4.  Some older installations insert `boot1.efi` before `/boot/loader.efi` . It is deprecated for new installations and is not a mandatory UEFI stage.


### BIOS with GPT {#bios-with-gpt}

1.  BIOS loads the initial disk boot sector, conventionally to physical address `0x7C00` , and transfers execution. See the entry conventions in `stand/i386/boot0/boot0.S:44-106` .
2.  FreeBSD PMBR relocates itself, reads and checks GPT headers, finds a `freebsd-boot` partition, loads its bootcode and jumps to it. Disk access uses BIOS services. See `stand/i386/pmbr/pmbr.S:95-194` .
3.  Bootcode is normally `gptboot` for UFS or `gptzfsboot` for ZFS. Their image includes `gptldr` and BTX. The entry assembly arranges code in memory, enables A20 and enters BTX, which establishes a protected-mode environment and bridges calls to BIOS services.
4.  The bootcode selects a filesystem and loads the full loader, normally `/boot/loader` . UFS and ZFS have different selection logic. `gptboot` also contains fallback attempts to load a kernel directly; these do not describe the usual Lua-loader path.
5.  BIOS loader initialization establishes a heap, console, devices, boot-device variables and memory-map information before `interact()` . See `stand/i386/loader/main.c:107-270` .


### BIOS with traditional MBR partitioning {#bios-with-traditional-mbr-partitioning}

A common alternative is `BIOS -> MBR code such as boot0 -> boot1 -> boot2/BTX -> /boot/loader` . These names describe a different disk layout from the GPT path. `boot1` reads subsequent boot blocks; `boot2` understands enough filesystem structure to load the loader. See `stand/i386/boot2/boot1.S:173-218` and `stand/i386/boot2/boot2.c:236-267` .


### Loader through kernel handoff {#loader-through-kernel-handoff}

1.  `interact()` initializes Lua and runs `/boot/lua/loader.lua` , unless `loader_lua` overrides it. Script failure reports an error and disables autoboot.
2.  Lua loads modules, reads configuration starting with `/boot/defaults/loader.conf` , handles console/local customization and password checks, and presents the menu when enabled.
3.  `core.boot()` loads the kernel when needed through `config.loadelf()` , then issues the native `boot` command. The default kernel is normally `/boot/kernel/kernel` .
4.  ELF loading copies `PT_LOAD` segments and zeroes the extra memory portion, such as BSS. Configured modules are loaded as well. Loading a kernel into memory does not yet execute it.
5.  `command_boot()` selects the format-specific `l_exec` handler. Platform code prepares metadata, boot flags, environment, memory information, page tables and a trampoline.
6.  On the UEFI amd64 path, execution preparation cleans up devices, obtains the final firmware memory map and calls `ExitBootServices()` . Remaining handoff work continues without Boot Services.
7.  The trampoline disables maskable interrupts, switches stack, finishes any staging copy, places arguments and changes `CR3` to the prepared page tables before transferring to the ELF entry.
8.  The amd64 kernel starts at `btext` in `sys/amd64/amd64/locore.S:61` . It adopts its own stack and metadata pointers, then calls `hammer_time()` and `mi_startup()` . Kernel initialization begins at this boundary.


## Data structures and theory {#data-structures-and-theory}

`struct preloaded_file` is a linked list describing loaded files: name, type, arguments, metadata, address, size and next pointer. The kernel is loaded first. The loader owns these records, and handoff serializes module information for the kernel. A linked-list walk is linear in the number of loaded files. This session did not audit the list's concurrency requirements.

`modulep` identifies the module directory and metadata; `kernend` marks the end of the kernel loading area. UEFI service tables contain callable interfaces.

ELF zero-fill size is `p_memsz - p_filesz` . A valid loadable segment must have `p_memsz >= p_filesz` .


## Role of stand/lua {#role-of-stand-lua}

`stand/lua/Makefile:16-32` installs scripts into `LUAPATH` , defaulting to `/boot/lua` in `stand/defs.mk:69-73` . `loader.lua` orchestrates startup; `config.lua` handles configuration and load requests; `menu.lua` handles menu events; `core.lua` exposes boot operations; `cli.lua` bridges command dispatch; drawing modules render the interface.

`stand/liblua` supplies the Lua runtime support, `stand/common/interp_lua.c` starts it, and `stand/liblua/lutils.c:96-109` implements the Lua-to-native `loader.perform()` interface.


## Key source locations {#key-source-locations}

-   `stand/common/interp.c:49-90` , `interact` : interpreter initialization and prompt.
-   `stand/common/interp_lua.c:139-157` , `interp_init` : script selection and failure handling.
-   `stand/lua/loader.lua:30-59` : script startup order.
-   `stand/lua/core.lua:433-439` , `core.boot` : load preparation and native boot command.
-   `stand/common/load_elf.c:631-697` : segment loading and zero fill.
-   `stand/common/bootstrap.h:222-261` : loaded-file list and format callbacks.
-   `stand/common/boot.c:54-118` , `command_boot` : dispatch to the execution handler.
-   `stand/efi/loader/bootinfo.c:347-521` , `bi_load` : metadata and UEFI handoff data.
-   `stand/efi/loader/bootinfo.c:280-304` : final memory map and Boot Services exit.
-   `stand/efi/loader/arch/amd64/amd64_tramp.S:40-56` : final transfer.
-   `stand/i386/libi386/amd64_tramp.S:73-111` : BIOS path enters long mode.


## Pitfalls and misconceptions {#pitfalls-and-misconceptions}

-   `0xFFFFFFF0` is the modern x86 reset fetch address; `0x7C00` is the conventional BIOS boot-sector address. They belong to different stages.
-   UEFI boot does not require executing PMBR or the BIOS boot blocks. Partition scheme and firmware interface are separate choices.
-   `BS->Exit()` ends an EFI application; `ExitBootServices()` ends the firmware boot-service phase. Runtime Services have a separate lifetime.
-   `currdev` helps the loader locate files. The kernel performs its own device initialization and root mount later.
-   This repository contains a comment in `main.c:839-844` showing that direct EFI load arguments can be used without consulting `/boot.config` or `/boot/config` . Those files are not a universal mandatory direct-loader stage.


## Glossary {#glossary}

| 中文     | English      | Meaning                                                               |
|--------|--------------|-----------------------------------------------------------------------|
| 固件     | firmware     | Platform code that executes before the OS loader                      |
| 复位向量 | reset vector | Architecturally defined initial instruction entry                     |
| 引导程序 | bootloader   | Code that prepares and starts the kernel                              |
| EFI 系统分区 | ESP          | FAT partition containing EFI programs                                 |
| 跳板代码 | trampoline   | Small routine that changes execution conditions and transfers control |


## Self-check {#self-check}

-   Q: Is the kernel running while the Lua menu is visible? A: The CPU is executing the loader and its embedded Lua interpreter.
-   Q: Does loading the kernel file start it? A: No. Handoff preparation and transfer to the entry point are still required.
-   Q: Where is the end of the bootstrap covered here? A: When execution reaches the kernel's `btext` entry.


## Next steps {#next-steps}

-   [ ] Trace `btext -> hammer_time -> mi_startup` .
-   Continue with [the A3 entry implementation]({{< relref "uefi-loader-entry" >}}) and [assembly-to-C calls]({{< relref "assembly-c-calls" >}}).
