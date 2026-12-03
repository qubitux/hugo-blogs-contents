---
title: "loader-03——FreeBSD UEFI loader 入口：从 _start 到 main"
author: ["Hongbin Qu"]
date: 2026-11-20T00:00:00+08:00
tags: ["UEFI", "汇编", "ABI", "重定位"]
categories: ["FreeBSD"]
draft: false
---

## 概要 {#概要}

源码版本为 FreeBSD-src 的 `a0a11b87f4f1` ，范围是 amd64 EFI loader。本文依次解释汇编入口、自身重定位、固件接口、堆初始化和参数构造，对应 [引导总览]({{< relref "boot-to-kernel" >}}) 中的 A3 阶段：固件已经装载程序，入口代码先准备执行条件，再进入 loader 的设备初始化流程。

```text
固件 -> _start -> self_reloc -> 返回 _start -> efi_main -> main
```


## 为什么这样设计 {#为什么这样设计}

EFI 入口使用 Microsoft x64 ABI，此处普通 C 函数使用 System V AMD64 调用约定。汇编负责参数适配和栈对齐，小段 C 代码修补依赖装载地址的数据。之后 loader 建立自己的内存分配环境，再使用 malloc。

从实现上看，这种分工可能有利于缩小汇编入口，并用 C 表达表格遍历和参数解析。这里的收益是根据代码推导的，本次没有确认作者对设计动机的说明。早期 C 函数仍必须避免使用尚未准备好的设施。


## \_start：栈与参数适配 {#start-栈与参数适配}

`stand/efi/loader/arch/amd64/start.S:42-60` ：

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

固件已经提供可用栈和 64 位执行环境。RCX 保存映像句柄 H，RDX 保存系统表指针 T。减去八字节用于满足后续 C 调用的栈对齐：入口处 RSP 模 16 为 8，每条 call 执行前模 16 为 0；CALL 还会压入八字节返回地址。

入栈保护 EFI 参数，使其跨越自身重定位调用。中间四条出栈、入栈指令还会交换两个参数的顺序：

```text
最初两次 push 后，从栈顶开始：T，H，填充，返回固件的地址
pop/pop/push/push 后：       H，T，填充，返回固件的地址
self_reloc 返回再 pop 两次：RDI=H，RSI=T
```

RDI 和 RSI 首先用于传递 `self_reloc` 所需的实际映像基址和动态表地址。RIP 相对的 LEA 计算地址，不读取该地址中的内容。C 函数可以覆盖调用者负责保存的寄存器，原始参数则留在栈中。


## self_reloc：修补绝对地址 {#self-reloc-修补绝对地址}

`amd64.ldscript:3-8` 指定入口 `_start` 并将映像链接于零地址。 `self_reloc.c:78-95` 扫描动态表，取得重定位表的位置、总大小和单项大小。amd64 使用 `Elf64_Rela` 记录。相对重定位的核心代码是：

```c
newaddr = (Elf_Addr *)(rel->r_offset + baseaddr);
*newaddr = baseaddr + rel->r_addend;
```

设实际装载基址为 B，记录中的位置偏移为 O，加数为 A，则在 B+O 处写入 B+A。例如 B=0x400000、O=0x2000、A=0x1234 时，在 0x402000 处写入 0x401234。实现依赖零链接基址，是有限的重定位器，并非通用动态链接器。扫描 D 个动态表项和 R 个重定位项的时间复杂度为 O(D+R)。

`start.S:66-75` 提供占位的 PE 重定位节。链接与构建流程将 ELF 动态信息和重定位节保留在 EFI 输出中；相关内部地址由 `self_reloc` 修补。参见 `stand/efi/loader/Makefile:123-150` 。


## efi_main：建立基础设施 {#efi-main-建立基础设施}


### 保存固件接口，尝试文本模式 {#保存固件接口-尝试文本模式}

`efi_main.c:87-96` 保存映像句柄与表指针：

```c
IH = image_handle;
ST = system_table;
BS = ST->BootServices;
RS = ST->RuntimeServices;
```

用 GUID 查找可选的控制台控制协议，成功后尝试切到文本模式，SetMode 的返回值被忽略。协议提供带类型的接口，通常包含函数指针表。服务表由固件管理，这些全局变量保存其指针。


### 分配堆并初始化日志 {#分配堆并初始化日志}

`efi_main.c:98-111` 用 `AllocatePages(AllocateAnyPages, EfiLoaderData, ...)` 申请 64 MiB。失败时通过固件 ConOut 输出错误并退出程序。成功后将区间 [heap, heap+heapsize) 传给 `setheap` ，使 loader 的分配器可用，然后调用 `tslog_init` 。

EFI 页大小为 4096 字节，因此 64 MiB / 4096 = 16384 页。 `stand/libsa/sbrk.c:39-44` 对齐堆起点并记录容量。 `stand/common/tslog.c:39-49` 在堆可用后申请日志缓冲区。


### 取得加载信息并构造 argv {#取得加载信息并构造-argv}

`efi_main.c:113-192` 用 IH 打开 Loaded Image Protocol，取得父映像句柄、文件路径、加载选项及其字节数。查找失败时调用 `efi_exit` 。

可选的加载选项被复制为可修改的 CHAR16 缓冲区。ASCII 启发式判断的实际条件是 `LoadOptionsSize == strlen(LoadOptions) + 1` ；前面的注释措辞有所不同，应以执行条件为准。ASCII 字节被扩展到 16 位，其他情况则复制原始数据；这不是通用的字符编码检测。

是否补上程序名，根据父句柄和设备路径进行启发式判断，源码还保留 TODO。随后先数单词、申请指针数组，再通过写入零终止符切分。分隔符为空格、制表符和换行符，不支持引号和转义。

```text
假设需要补上程序名：
LoadOptions: -s boot_verbose=YES
argc = 3
argv = ["loader.efi", 指向 args 的指针, 指向 args 的指针, NULL]
args = "-s\0boot_verbose=YES\0"     （元素类型为 CHAR16）
```

两次扫描合计 O(n)。指针数组和复制后的参数缓冲区来自 loader 堆，各参数指向缓冲区内部，补上的程序名指向字面量。这些分配结果在 main 执行期间保持可用，本函数在最终退出路径前不逐个释放它们。


### 调用 main 并处理返回 {#调用-main-并处理返回}

`efi_main.c:194-196` 调用 `main(argc, argv)` 。如果 main 返回，efi_exit 会检查 Boot Services 是否仍有效：有效时释放堆并调用 `BS->Exit` ；已经退出时，通过 Runtime Services 请求冷复位。 `__unreachable()` 表达不应从此处返回的约定。

汇编中还存在 `addq $8, %rsp; ret` 的返回收尾，但当前 C 退出路径通常先结束执行。正常的内核交接发生在 loader 更深处，不会作为普通的成功函数调用返回这里。


## 关键源码位置 {#关键源码位置}

-   `stand/efi/loader/arch/amd64/start.S:42-75` ， `_start` ：入口适配与占位重定位节。
-   `stand/efi/loader/arch/amd64/amd64.ldscript:3-8` ：入口和零链接基址。
-   `stand/common/self_reloc.c:66-123` ， `self_reloc` ：重定位遍历。
-   `stand/efi/loader/efi_main.c:36-46` ， `efi_exit` ：退出行为。
-   `stand/efi/loader/efi_main.c:76-196` ， `efi_main` ：服务指针、堆和参数。
-   `sys/sys/efi-edk2.h:44-53` ：独立运行的 amd64 代码使用 ms_abi 定义 EFIAPI。
-   `sys/contrib/edk2/Include/Protocol/LoadedImage.h:43-72` ：映像协议结构。
-   `stand/efi/loader/main.c:1329` ：下一步 loader 初始化入口。


## 术语表 {#术语表}

| 中文 | English            | 此处含义        |
|----|--------------------|-------------|
| 调用约定 | calling convention | 参数、寄存器和栈的使用规则 |
| 重定位 | relocation         | 按实际装载位置修补地址 |
| 句柄 | handle             | 固件中的对象标识 |
| 协议 | protocol           | 使用 GUID 标识的固件接口 |
| 堆   | heap               | 用于动态分配的内存区域 |


## 自测 {#自测}

-   问：为什么保存 EFI 参数？答：self_reloc 可以覆盖调用者保存的寄存器，而 efi_main 仍需要原始参数。
-   问：为什么复制 LoadOptions？答：参数切分要在缓冲区中写入零终止符。
-   问：main 是内核入口吗？答：它是 loader 自己的初始化函数。


## 下一步 {#下一步}

-   [ ] 阅读 `main` ，直到其调用 `interact` 。
-   参见 [运行环境尚未完整时，汇编为何能调用 C]({{< relref "assembly-c-calls" >}})。
