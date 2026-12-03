---
title: "loader-01——FreeBSD 引导：从 CPU 复位到内核入口"
author: ["Hongbin Qu"]
date: 2026-11-20T00:00:00+08:00
tags: ["引导程序", "UEFI", "BIOS", "Lua"]
categories: ["FreeBSD"]
draft: false
---

## 概要 {#概要}

源码版本：FreeBSD-src 的 `a0a11b87f4f1` 。范围：普通 x86-64 PC 从本地硬盘启动，使用 Lua 版 loader 和普通 ELF 内核。其他体系结构和启动配置的路径可能不同。

从主 CPU 的角度，引导始于脱离复位状态，并从处理器规定的复位入口取指执行固件。固件初始化先于 FreeBSD 引导程序。下面的上电与复位说明属于通用硬件原理。本次没有读取具体主板的固件镜像，因此确切的第一条指令和主板内部初始化顺序仍未核实。


## 为什么这样设计 {#为什么这样设计}

BIOS 引导块占用的固定空间有限，因此通过逐级加载获得文件系统读取能力，再进入功能完整的 loader。UEFI 能从 EFI 系统分区（ESP）直接装载 EFI 可执行文件。参见 `sbin/reboot/boot_i386.8:60-66` 和 `stand/man/loader.efi.8:39-67` 。

代码将 Lua 配置、菜单策略与原生装载、平台交接分开。从这种职责划分可以推测，一个实际收益是方便通过脚本定制界面；这里是在解释实现带来的效果，并非引用作者已经确认的设计动机。loader 也需要携带解释器，并处理脚本执行失败。


## 按顺序梳理引导阶段 {#按顺序梳理引导阶段}


### 共同的开端 {#共同的开端}

1.  平台电源和时钟稳定，复位信号被释放。其他平台控制器可能更早就在运行。
2.  现代 x86 CPU 最初在物理地址 `0xFFFFFFF0` 取指，平台硬件将固件映射到此处。确切的第一条指令由固件决定，本次未检查。
3.  固件初始化必要的 CPU、芯片组、DRAM、控制台和存储设施，使后续程序能够被装载。固件内部的具体执行顺序因平台而异。
4.  固件选择启动项，此后 BIOS 与 UEFI 路径分开。


### UEFI 路径 {#uefi-路径}

1.  固件从 FAT 格式的 ESP 装载 EFI 程序。amd64 默认回退路径为 `/EFI/BOOT/BOOTX64.EFI` ，已配置的启动项也能指定其他路径。FreeBSD 常把 loader 放在该位置。参见 `share/man/man8/uefi.8:43-82` 。
2.  执行链为 `_start -> self_reloc -> efi_main -> main` 。详见 [UEFI loader 入口]({{< relref "uefi-loader-entry" >}})。
3.  loader 初始化控制台、缓存和设备访问，选择 `currdev` ，然后进入 `interact()` 。参见 `stand/efi/loader/main.c:1329-1636` 。
4.  部分旧安装在 `/boot/loader.efi` 前还有 `boot1.efi` 。新安装已不推荐使用它，它并非 UEFI 必经阶段。


### BIOS 配合 GPT {#bios-配合-gpt}

1.  BIOS 将磁盘起始引导扇区读入内存，常规物理地址为 `0x7C00` ，然后转交执行。入口约定参见 `stand/i386/boot0/boot0.S:44-106` 。
2.  FreeBSD PMBR 搬移自身，读取并检查 GPT 头，查找 `freebsd-boot` 分区，将其中的引导代码装入内存并跳转。磁盘访问使用 BIOS 服务。参见 `stand/i386/pmbr/pmbr.S:95-194` 。
3.  该分区通常存放用于 UFS 的 `gptboot` 或用于 ZFS 的 `gptzfsboot` 。映像还包含 `gptldr` 和 BTX。入口汇编安排代码位置、启用 A20，再进入 BTX；BTX 建立保护模式环境，并提供调用 BIOS 服务的通路。
4.  引导代码选择文件系统，再读取完整 loader，通常为 `/boot/loader` 。UFS 和 ZFS 的选择机制不同。 `gptboot` 也包含直接尝试内核的回退逻辑，这不属于常规 Lua loader 路径。
5.  BIOS loader 建立堆、控制台、设备、启动设备变量和内存映射信息，再进入 `interact()` 。参见 `stand/i386/loader/main.c:107-270` 。


### BIOS 配合传统 MBR 分区 {#bios-配合传统-mbr-分区}

另一条常见路径是 `BIOS -> boot0 等 MBR 代码 -> boot1 -> boot2/BTX -> /boot/loader` 。这些阶段对应传统分区布局，与 GPT 路径不同。 `boot1` 读取后续引导块， `boot2` 利用文件系统读取能力装载 loader。参见 `stand/i386/boot2/boot1.S:173-218` 和 `stand/i386/boot2/boot2.c:236-267` 。


### 从 loader 到内核交接 {#从-loader-到内核交接}

1.  `interact()` 初始化 Lua 并执行 `/boot/lua/loader.lua` ；环境变量 `loader_lua` 可以覆盖入口路径。脚本执行出错时打印错误并关闭自动启动。
2.  Lua 加载模块，从 `/boot/defaults/loader.conf` 开始读取配置，处理控制台、本地扩展和密码检查，并按设置显示菜单。
3.  `core.boot()` 在需要时通过 `config.loadelf()` 装载内核，再执行原生 `boot` 命令。默认内核通常是 `/boot/kernel/kernel` 。
4.  ELF 装载器复制 `PT_LOAD` 段，并将只占内存的部分清零，例如 BSS；同时装载配置要求的模块。此时内核已在内存中，但还没有开始执行。
5.  `command_boot()` 选择文件格式对应的 `l_exec` 回调。平台代码准备元数据、启动标志、环境、内存信息、页表和跳板代码。
6.  UEFI amd64 路径先清理设备，取得最终固件内存映射，再调用 `ExitBootServices()` 。剩余交接工作继续执行，此后不能再依赖 Boot Services。
7.  跳板关闭可屏蔽中断、切换栈、完成可能存在的暂存区复制、安排参数，将准备好的页表地址写入 `CR3` ，再转到 ELF 入口。
8.  amd64 内核从 `sys/amd64/amd64/locore.S:61` 的 `btext` 开始执行，切换到自己的栈，取得元数据指针，调用 `hammer_time()` 和 `mi_startup()` 。这里是内核初始化的起点。


## 数据结构与理论 {#数据结构与理论}

`struct preloaded_file` 是已装载文件的链表，记录文件名、类型、参数、元数据、地址、大小和下一项指针。内核最先装载。loader 管理这些记录，交接时将模块信息序列化给内核。遍历链表的工作量与已装载文件数成正比。本次没有审查该链表的并发访问约束。

`modulep` 指向模块目录及元数据； `kernend` 标记内核装载区域的结束位置。UEFI 服务表提供可调用的接口。

ELF 清零字节数为 `p_memsz - p_filesz` 。有效装载段需要满足 `p_memsz >= p_filesz` 。


## stand/lua 的位置和作用 {#stand-lua-的位置和作用}

`stand/lua/Makefile:16-32` 将脚本安装到 `LUAPATH` ，其默认值在 `stand/defs.mk:69-73` 定义为 `/boot/lua` 。 `loader.lua` 串起脚本流程； `config.lua` 处理配置与装载请求； `menu.lua` 处理菜单事件； `core.lua` 提供启动操作； `cli.lua` 衔接命令分发；绘图模块负责界面。

`stand/liblua` 提供 Lua 运行支持， `stand/common/interp_lua.c` 启动解释器， `stand/liblua/lutils.c:96-109` 实现从 Lua 调用原生命令的 `loader.perform()` 。


## 关键源码位置 {#关键源码位置}

-   `stand/common/interp.c:49-90` ， `interact` ：解释器初始化与命令提示符。
-   `stand/common/interp_lua.c:139-157` ， `interp_init` ：入口脚本选择与错误处理。
-   `stand/lua/loader.lua:30-59` ：脚本启动顺序。
-   `stand/lua/core.lua:433-439` ， `core.boot` ：装载准备与原生启动命令。
-   `stand/common/load_elf.c:631-697` ：ELF 段装载与清零。
-   `stand/common/bootstrap.h:222-261` ：已装载文件链表与文件格式回调。
-   `stand/common/boot.c:54-118` ， `command_boot` ：分发到执行回调。
-   `stand/efi/loader/bootinfo.c:347-521` ， `bi_load` ：元数据和 UEFI 交接信息。
-   `stand/efi/loader/bootinfo.c:280-304` ：最终内存映射与退出 Boot Services。
-   `stand/efi/loader/arch/amd64/amd64_tramp.S:40-56` ：最终执行交接。
-   `stand/i386/libi386/amd64_tramp.S:73-111` ：BIOS 路径进入长模式。


## 易错点与常见误解 {#易错点与常见误解}

-   `0xFFFFFFF0` 是现代 x86 复位后的取指地址； `0x7C00` 是 BIOS 引导扇区的常见装入地址。它们属于不同阶段。
-   UEFI 不必执行 PMBR 和 BIOS 引导块。分区方案与固件接口是两个不同维度。
-   `BS->Exit()` 结束当前 EFI 程序； `ExitBootServices()` 结束固件启动服务阶段。Runtime Services 有独立的生命周期。
-   `currdev` 帮助 loader 定位文件，内核之后仍要进行设备初始化和根文件系统挂载。
-   `main.c:839-844` 的注释表明，直接提供 EFI 加载参数时可以不读取 `/boot.config` 和 `/boot/config` 。因此不能把它们写成直接启动 loader 的必经阶段。


## 术语表 {#术语表}

| 中文     | English      | 此处含义           |
|--------|--------------|----------------|
| 固件     | firmware     | 在操作系统引导程序之前执行的平台代码 |
| 复位向量 | reset vector | 处理器规定的最初指令入口 |
| 引导程序 | bootloader   | 准备并启动内核的代码 |
| EFI 系统分区 | ESP          | 保存 EFI 程序的 FAT 分区 |
| 跳板代码 | trampoline   | 改变执行条件并转交控制权的小段程序 |


## 自测 {#自测}

-   问：显示 Lua 菜单时内核运行了吗？答：CPU 正在运行 loader 及其内嵌的 Lua 解释器。
-   问：内核文件装入内存就开始执行了吗？答：还需要准备交接环境，再转到内核入口。
-   问：本文引导流程的终点在哪里？答：CPU 开始执行内核的 `btext` 入口。


## 下一步 {#下一步}

-   [ ] 追踪 `btext -> hammer_time -> mi_startup` 。
-   继续阅读 [A3 入口实现]({{< relref "uefi-loader-entry" >}}) 和 [汇编调用 C 的原理]({{< relref "assembly-c-calls" >}})。
