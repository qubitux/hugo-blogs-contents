---
title: "loader-04——FreeBSD EFI Lua loader 的执行上下文与模块关系"
author: ["Hongbin Qu"]
date: 2026-11-20T00:00:00+08:00
tags: ["引导程序", "UEFI", "Lua", "运行环境", "绑定"]
categories: ["FreeBSD"]
draft: false
---

## 概要 {#概要}

[Source] 源码版本为 FreeBSD-src 的 `main` 分支提交 `a0a11b87f4f1` 。 `contrib/lua/src/lua.h:19-24` 将内含 Lua 版本标识为 5.4.8。范围是启用 Lua 解释器的 EFI loader；入口汇编和普通 ELF 内核交接以 amd64 为例。本次没有构建或启动 loader 二进制。

[Source] 当前源码没有 `stand/efi/lua` 目录。 `stand/efi/loader_lua/Makefile:1-4` 选择 Lua，再包含共用的 EFI loader Makefile。它是构建入口，具体实现分布在 EFI loader、通用解释器接口、Lua 绑定、Lua 引擎和启动脚本中。

[Source] 固件提供 EFI 句柄与服务表；C loader 建立堆、设备访问和环境变量；随后 loader 创建 Lua 状态、安装 C 绑定，再执行启动脚本。这些是不同层次的上下文，通过同一 loader 映像内的普通函数调用连接。


## 为什么这样设计 {#为什么这样设计}

[Source] `stand/man/loader_lua.8:32-57` 将其描述为内核引导的最后阶段，脚本用于自动化、预配置和恢复操作。 `stand/lua/loader.lua:34-58` 读取配置，处理控制台定制和密码检查，再运行菜单或准备内核装载。

[Inference] 所有菜单与配置规则都可以用 C 编写，但修改规则就需要重新构建对应的原生 loader。脚本表达策略，C 提供设备访问与执行机制，可以方便定制。这是从实现效果推导出的收益，并非已经核实的作者选择 Lua 的完整历史理由。

[Source] Lua 作为库嵌入： `stand/liblua/Makefile:11-35` 编译解析器、虚拟机、垃圾回收器和适配代码，使用 `-ffreestanding -nostdlib` 。 `stand/loader.mk:90-104` 仍支持 Lua、Forth 和简单解释器。部分标准库没有启用， `stand/common/interp_lua.c:75-96` 解释其缺少支持或在引导时用途不大。 `stand/liblua/luaconf.local.h:38-73` 将 `LUA_NUMBER` 配为 `int64_t` ，并定义 `LUA_AVOID_FLOAT` 。

[Source] 引入提交 `7cafeaa1fde9` 记录，当时 Lua loader 比 Forth loader 大约多 60k。这是历史记录，不是当前体积的测量值。 [Inference] 灵活性的代价包括解释器代码、内存和绑定及错误处理的复杂度。


## 执行上下文怎样建立 {#执行上下文怎样建立}


### 固件入口与原生服务 {#固件入口与原生服务}

[Source] `stand/efi/loader/arch/amd64/start.S:41-60` 适配入口参数，调用 `self_reloc` ，再调用 `efi_main` 。C 入口在 `stand/efi/loader/efi_main.c:75-90` 保存传入接口：

```c
IH = image_handle;
ST = system_table;
BS = ST->BootServices;
RS = ST->RuntimeServices;
```

[Source] `IH` 标识 loader 映像； `ST` 指向系统表； `BS` 和 `RS` 分别指向 Boot Services 与 Runtime Services。这些全局变量定义于 `stand/efi/libefi/libefi.c:32-35` 。指针保存固件提供的接口，服务表不归 Lua 状态所有。

[Source] `efi_main.c:98-106` 通过 `BS->AllocatePages` 申请 64 MiB，再把区域交给 `setheap` 。这是 loader 的共享堆，不是 Lua 独占的内存。 `stand/libsa/sbrk.c:35-62` 保存对齐后的基址和容量，为 loader 的内存分配机制提供内存。随后 `efi_main.c:194-195` 调用 loader 自己的 `main` 。

[Source] Lua 启动前， `stand/efi/loader/main.c` 已在第 1375 行初始化控制台、第 1384 行初始化时间源、第 1389 行初始化块缓存、第 1426 行初始化设备。第 1459-1460 行读取早期 loader 环境文件，第 1628 行选择当前设备，第 1634 行补充 EFI 环境信息，第 1636 行调用 `interact()` 。这里的 `main` 是 loader 函数，不是内核入口。


### 创建解释器与执行脚本 {#创建解释器与执行脚本}

[Source] `stand/common/interp.c:49-90` 包含以下顺序：

```text
interact()
  -> interp_preinit()    建立执行引擎，注册绑定
  -> interp_init()       执行选定的启动脚本
  -> autoboot_maybe()
  -> 提示符循环 -> interp_run(input)，前提是执行到这里
```

[Source] `stand/common/interp_lua.c:102-133` 用下面的代码创建状态：

```c
luap = lua_newstate(interp_lua_realloc, NULL);
softc->luap = luap;
```

[Source] 第 64-72 行的回调转调 loader 的 `realloc` 和 `free` 。第二个参数是分配器的自定义附加数据， `contrib/lua/src/lstate.c:378-379` 将回调和附加指针保存在全局状态中。传入 NULL 不意味着解释器缺少执行环境：EFI 指针和 loader 功能仍由 C 代码访问。

[Source] `interp_preinit` 用 `luaL_requiref` 注册 `loadedlibs[]` ，然后通过 `LUA_FOREACH_SET` 调用扩展初始化函数。第 139-157 行的 `interp_init` 选择环境变量 `loader_lua` 指定的脚本，或默认的 `/boot/lua/loader.lua` 。第 221-227 行的 `interp_include` 在已保存的状态中执行文件。


## 数据结构、所有权与生命周期 {#数据结构-所有权与生命周期}

[Source] 相关结构可以画成：

```text
固件管理的接口                         loader 管理的数据
  IH、ST、BS、RS                         堆、设备、environ
              \                         /
                   C 实现与绑定函数
                          ^
                          | 普通函数调用
                       Lua 脚本
                          |
                     lua_softc.luap
                          v
                     lua_State
                       stack       Lua 值栈
                       ci          当前调用信息
                       errorJmp    错误恢复位置
                       l_G ------> global_State
                                     frealloc / ud
                                     注册表 -> 全局变量表
                                     字符串哈希表
                                     GC 状态及对象链表
```

[Source] `contrib/lua/src/lstate.h:254-324` 定义这些字段。 `lstate.c:35-47` 用一个 `LG` 分配块容纳主线程状态与全局状态；第 363-415 行的 `lua_newstate` 分配并初始化它。第 180-224 行的 `stack_init` 和 `init_registry` 创建值栈、注册表和全局变量表。Lua 值栈不同于 CPU 调用栈。这里的 Lua “线程”是解释器状态，不是由 FreeBSD 内核调度的线程。

[Source] `lua_softc` 是静态对象。 `preinit_done` 防止重复初始化，脚本包含和提示符执行复用同一个状态。所读包装代码没有调用 `lua_close` ，也没有用互斥锁保护状态创建。 [Theory] 布尔初始化标记本身不提供线程安全。 [Inference] 已追踪的 loader 路径同步调用解释器，这不证明固件中断或回调不可能发生。

[Source] loader 环境是另一套结构： `stand/libsa/stand.h:367-375` 定义 `struct env_var` ，包含名称、值、标志、设置与删除回调，以及前后节点指针。 `environment.c:43-50` 沿链表按名称查找，N 项时需要 O(N) 次名称比较。带 `EV_DYNAMIC` 标志的值是环境管理的动态分配内存，替换或删除时释放。普通 `setenv` 用 `EV_VOLATILE` 请求复制值。参见 `environment.c:54-58,86-88,133-166` 。

[Source] 注册 `loadedlibs[]` 中的 L 项需要 O(L) 次循环。该数组具有静态存储期，以 NULL 函数指针结束。内存与缓存优化不是理解本初始化路径的重点；本次没有深入审查字符串表或垃圾回收算法。


## 绑定连接了哪些模块 {#绑定连接了哪些模块}

[Source] 两个方向的调用关系是：

```text
C loader 初始化流程
  -> 通用 interp_* 接口
  -> 内嵌 Lua 引擎
  -> stand/lua 脚本

stand/lua 中的配置、菜单和启动操作
  -> loader / io / gfx 的 C 绑定
  -> 通用引导命令、libsa、libefi 中的平台实现
  -> 按实际需要访问文件系统、设备和固件服务
```

[Source] `stand/liblua/lutils.c:388-449` 将 `getenv` 、 `setenv` 和 `perform` 等名称映射到 C 函数，并创建 `loader` 表。第 407-415、476-479 行定义的是 loader 专用 `io` 表，而非普通 Lua I/O 库。 `stand/liblua/lstd.h:37-68` 提供精简的 FILE/DIR 适配层。

[Source] 扩展使用链接器集合： `stand/liblua/lutils.h:36-42` 定义 `LUA_COMPILE_SET` 和 `LUA_FOREACH_SET` 。 `stand/liblua/gfx_utils.c:250-275` 将 `gfx_init_md` 加入集合，初始化时注册 `gfx` 模块。这些都是编译进程序的初始化函数。


### 一条完整的数据读取路径 {#一条完整的数据读取路径}

```text
loader.getenv("currdev")
  -> lua_getenv(L)                         stand/liblua/lutils.c:207-211
  -> getenv("currdev")                    stand/libsa/environment.c:148-158
  -> env_getenv("currdev")                stand/libsa/environment.c:43-50
  -> 查找 environ，取得对应的值
  -> lua_pushstring(L, value)              将结果返回 Lua
```

[Source] Lua 全局变量、loader 环境变量、EFI 变量是不同的存储。上述路径读取 C loader 的链表。EFI 变量访问则通过 `stand/efi/libefi/efienv.c:36-52` 中的 `RS->GetVariable` 。 `stand/efi/libefi/env.c:423-429` 的 `efi_init_environment` 显式读取系统表版本，将其转换为名为 `efi-version` 的 loader 变量，并非导入所有 EFI 变量。


### 启动分发与上下文结束 {#启动分发与上下文结束}

[Source] 对普通 amd64 ELF 内核，相关路径为：

```text
core.boot() -> loader.perform(...) -> lua_perform()
  -> interp_builtin_cmd() -> command_boot()
  -> file_formats[fp->f_loader]->l_exec(fp) -> elf64_exec()
  -> bi_load(..., true) -> 固件内存映射 / 退出 Boot Services
  -> trampoline(...) -> 内核入口
```

[Source] `stand/lua/core.lua:433-439` 调用 `stand/liblua/lutils.c:97-109` 的绑定。 `stand/common/interp.c:178-199` 通过命令函数指针分发。 `stand/common/boot.c:88-118` 检查已装载内核并调用对应格式的处理函数。 `stand/efi/loader/arch/amd64/elf64_freebsd.c:48-65` 提供 ELF 处理函数，第 179-238 行准备数据并调用跳板。 `stand/efi/include/efilib.h:78-85` 在 `ExitBootServices` 成功后清除 `boot_services_active` 。 `amd64_tramp.S:40-56` 切换栈和页表，再转到内核入口。

[Source] `stand/efi/loader/bootinfo.c:433-462` 复制环境，并将其地址记录到元数据。 `stand/common/modinfo.c:165-197` 序列化允许传递的变量，跳过 `EV_NOKENV` 项。这里向内核传递选定的数据，不传递正在运行的 Lua 解释器。如果 EFI 程序在 Boot Services 仍有效时退出， `efi_main.c:36-45` 会先释放堆，再通过 `BS->Exit` 交还控制权。


## 错误路径 {#错误路径}

[Source] 若 `lua_newstate` 无法完成初始化， `lstate.c:410-415` 释放已建立的部分状态并返回 NULL； `interp_preinit` 报错并终止。启动脚本出错时， `interp_init` 打印错误并把 `autoboot_delay` 设为 `NO` 。

[Source] `lua_perform` 将原生命令状态返回 Lua。 `interp_builtin_cmd` 处理未知命令；没有可启动内核时， `command_boot` 返回 `CMD_ERROR` 并报告 “no bootable kernel”。 `stand/common/interp_lua.c:163-217` 的 `interp_run` 还为提示符输入提供 Lua、CLI 和内建命令之间的回退处理。


## 数学与理论 {#数学与理论}

[Theory] 有解释力的模型是初始化依赖图：先有服务，使用它的模块才能运行。

```text
EFI 服务 -> loader 堆 -> Lua 状态 -> 已注册绑定 -> 启动脚本
EFI 设备和文件系统 -------------------------------^ （读取文件）
```

[Theory] 实际初始化顺序遵守这些依赖。本题不需要复杂数学。嵌入解释器的关键是由宿主环境满足其依赖，不要求预先存在普通操作系统进程。


## 易错点与常见误解 {#易错点与常见误解}

-   [Source] `loader_lua` 是构建变体， `stand/lua` 保存共用的启动脚本。
-   [Theory] FreeBSD 内核未启动，不意味着没有 CPU、栈、内存或固件服务。
-   [Source] Lua 状态、C loader 环境、EFI 变量存储是不同的数据。
-   [Source] 64 MiB 属于整个 loader 的共享堆。
-   [Source] `preinit_done` 是初始化标记，不是互斥锁。
-   [Source] `BS->Exit` 结束 EFI 程序； `ExitBootServices` 结束启动服务阶段，Runtime Services 的生命周期不同。


## 术语表 {#术语表}

| 中文   | English                  | 此处含义            |
|------|--------------------------|-----------------|
| 执行上下文 | execution context        | 执行所需的状态与可用服务 |
| 宿主程序 | host                     | 嵌入 Lua 的原生 loader |
| 绑定   | binding                  | 暴露给 Lua 的 C 接口 |
| 注册表 | registry                 | 保存解释器范围内对象的 Lua 内部表 |
| 链接器集合 | linker set               | 由链接器汇集到指定区间的编译期指针 |
| 独立运行环境 | freestanding environment | 不采用普通操作系统进程假设的执行环境 |


## 自测与只读实验 {#自测与只读实验}

-   问：为什么 `lua_newstate(..., NULL)` 仍能使用 loader 功能？答：NULL 是分配器的附加数据；C 绑定仍能访问 loader 的全局变量与服务。
-   问： `loader.getenv("currdev")` 读取固件变量吗？答：它查找 loader 的 C 环境变量链表。
-   问：内核会继承正在运行的 Lua 虚拟机吗？答：本交接路径传递准备好的数据并进入内核，不继续运行 Lua 解释器。

[Theory] 在一次性虚拟机的 Lua EFI loader 中，中断自动启动，再输入：

```lua
print(loader.getenv("script.lang"))
print(loader.getenv("currdev"))
print(loader.getenv("efi-version"))
```

预期分别看到 `lua` 、当前设备标识和 EFI 接口版本。它验证 Lua 能通过绑定访问 C 预先建立的数据，不修改持久配置。本实验仅为建议，尚未执行。


## 系列与下一步 {#系列与下一步}

1.  [loader-01：引导总览]({{< relref "boot-to-kernel" >}})
2.  [loader-02：汇编调用 C 的前提]({{< relref "assembly-c-calls" >}})
3.  [loader-03：UEFI 入口与原生初始化]({{< relref "uefi-loader-entry" >}})
4.  本篇为 loader-04：Lua 执行上下文。
5.  [ ] 按分配状态、注册库、初始化扩展三个语义组阅读 `interp_preinit` 。
6.  [ ] 从 `io.open` 出发，追踪一次文件读取如何到达选定的文件系统与设备实现。
