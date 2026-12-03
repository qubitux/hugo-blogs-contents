---
title: "loader-04——Execution Context of the FreeBSD EFI Lua Loader"
author: ["Hongbin Qu"]
date: 2026-11-20T00:00:00+08:00
tags: ["bootloader", "UEFI", "Lua", "runtime", "bindings"]
categories: ["FreeBSD"]
draft: false
---

## Summary {#summary}

[Source] Source revision: FreeBSD-src `a0a11b87f4f1` on `main` . The bundled Lua source identifies itself as 5.4.8 in `contrib/lua/src/lua.h:19-24` . Scope: the EFI loader with `LOADER_INTERP=lua` ; entry assembly and the ordinary ELF kernel handoff use amd64 as the concrete example. No loader binary was built or booted for this investigation.

[Source] There is no `stand/efi/lua` directory in this checkout. `stand/efi/loader_lua/Makefile:1-4` selects Lua and includes the shared EFI loader Makefile. It is a build entry, while the implementation spans the EFI loader, common interpreter interface, Lua bindings, Lua engine and boot scripts.

[Source] The firmware supplies EFI handles and service tables. C loader code establishes a heap, device access and environment variables. The loader then creates a Lua state and installs C bindings before executing boot scripts. These are distinct layers of context connected by ordinary calls within the same loader image.


## Why this design {#why-this-design}

[Source] `stand/man/loader_lua.8:32-57` describes the final-stage loader and scripting for automation, pre-configuration and recovery. `stand/lua/loader.lua:34-58` reads configuration, handles console customization and password checks, then runs the menu or prepares kernel loading.

[Inference] Expressing all menu and configuration rules in C is possible, but changing those rules would require rebuilding the corresponding native loader. Keeping policy in scripts makes customization easier while C supplies device access and execution mechanisms. This is a benefit inferred from the implementation, not a verified statement of the authors' complete language-selection rationale.

[Source] Lua is embedded as a library: `stand/liblua/Makefile:11-35` compiles its parser, virtual machine and collector alongside adapters, with `-ffreestanding -nostdlib` . The build still supports Lua, Forth and a simple interpreter in `stand/loader.mk:90-104` . Some standard libraries are omitted; `stand/common/interp_lua.c:75-96` explains that they lack support or have little boot-time use. The loader configuration uses `int64_t` for `LUA_NUMBER` and defines `LUA_AVOID_FLOAT` in `stand/liblua/luaconf.local.h:38-73` .

[Source] The introduction commit `7cafeaa1fde9` records that the Lua loader was about 60k larger than the Forth loader at that time. This historical figure is not a current size measurement. [Inference] The flexibility costs interpreter code, memory and binding/error-handling complexity.


## How execution context is established {#how-execution-context-is-established}


### Firmware entry and native services {#firmware-entry-and-native-services}

[Source] `stand/efi/loader/arch/amd64/start.S:41-60` adapts the entry parameters, calls `self_reloc` and then `efi_main` . The C entry saves the supplied interfaces in `stand/efi/loader/efi_main.c:75-90` :

```c
IH = image_handle;
ST = system_table;
BS = ST->BootServices;
RS = ST->RuntimeServices;
```

[Source] `IH` identifies the loader image; `ST` points to the system table; `BS` and `RS` point to Boot Services and Runtime Services. Their globals are defined in `stand/efi/libefi/libefi.c:32-35` . The pointers retain firmware-provided interfaces; the Lua state does not own those tables.

[Source] `efi_main.c:98-106` requests 64 MiB through `BS->AllocatePages` and passes the region to `setheap` . This is the shared loader heap, not a Lua-only allocation. `stand/libsa/sbrk.c:35-62` records its aligned base and capacity and supplies memory to the loader allocation machinery. `efi_main.c:194-195` subsequently calls the loader's `main` .

[Source] Before Lua starts, `stand/efi/loader/main.c` initializes the console at line 1375, time source at 1384, block cache at 1389 and devices at 1426. It reads early loader environment files at 1459-1460, selects the current device at 1628, adds EFI environment information at 1634 and calls `interact()` at 1636. This `main` is a loader function, not the kernel entry.


### Interpreter creation and script execution {#interpreter-creation-and-script-execution}

[Source] `stand/common/interp.c:49-90` contains this sequence:

```text
interact()
  -> interp_preinit()    create the execution engine and register bindings
  -> interp_init()       execute the selected startup script
  -> autoboot_maybe()
  -> prompt loop -> interp_run(input), if execution reaches the loop
```

[Source] `stand/common/interp_lua.c:102-133` creates the state with:

```c
luap = lua_newstate(interp_lua_realloc, NULL);
softc->luap = luap;
```

[Source] The callback at lines 64-72 delegates to loader `realloc` and `free` . The second argument is allocator-specific user data. `contrib/lua/src/lstate.c:378-379` saves the callback and user-data pointer in the global state. Passing NULL does not mean the interpreter lacks an execution environment: EFI pointers and loader facilities remain available through C code.

[Source] `interp_preinit` registers `loadedlibs[]` through `luaL_requiref` , then invokes extension initializers from `LUA_FOREACH_SET` . `interp_init` at lines 139-157 chooses the `loader_lua` environment override or the default `/boot/lua/loader.lua` . `interp_include` at lines 221-227 runs the file in the saved state.


## Data structures, ownership and lifetime {#data-structures-ownership-and-lifetime}

[Source] The relevant representation is:

```text
Firmware-owned interfaces                 Loader-owned data
  IH, ST, BS, RS                             heap, devices, environ
                \                           /
                 C implementations and bindings
                              ^
                              | ordinary calls
                         Lua scripts
                              |
                         lua_softc.luap
                              v
                         lua_State
                           stack       Lua values
                           ci          current call information
                           errorJmp    error recovery point
                           l_G ------> global_State
                                         frealloc / ud
                                         registry -> global table
                                         string hash table
                                         GC state and object lists
```

[Source] `contrib/lua/src/lstate.h:254-324` defines the state fields. `lstate.c:35-47` combines the main thread state and global state in one `LG` allocation; `lua_newstate` at 363-415 allocates and initializes it. `stack_init` and `init_registry` at 180-224 create the value stack, registry and global table. The Lua value stack is distinct from the CPU call stack. A Lua "thread" here is an interpreter state, not a FreeBSD kernel-scheduled thread.

[Source] `lua_softc` is static. `preinit_done` prevents repeated initialization, and script inclusion and prompt execution reuse its state. The inspected wrapper has no `lua_close` call or mutex protecting state creation. [Theory] A boolean initialization guard alone is not a thread-safety mechanism. [Inference] The traced loader path executes the interpreter synchronously; this does not establish that firmware interrupts or callbacks cannot occur.

[Source] The loader environment is another structure: `stand/libsa/stand.h:367-375` defines `struct env_var` with a name, value, flags, set/unset callbacks and next/previous pointers. `environment.c:43-50` searches the linked list by name; for N entries, lookup uses O(N) name comparisons. Values marked `EV_DYNAMIC` are environment-owned allocations; replacement or removal frees them. Ordinary `setenv` requests a copy through `EV_VOLATILE` . See `environment.c:54-58,86-88,133-166` .

[Source] Registering L entries in `loadedlibs[]` takes O(L) iterations. The array is static and ends with a NULL function pointer. Memory/cache optimization is not central to understanding this initialization path; the concrete string-table and garbage-collector algorithms were not audited here.


## Which modules the bindings connect {#which-modules-the-bindings-connect}

[Source] The call directions are:

```text
C loader initialization
  -> common interp_* interface
  -> embedded Lua engine
  -> stand/lua scripts

stand/lua configuration, menu and boot operations
  -> loader / io / gfx C bindings
  -> common boot commands, libsa and platform implementations in libefi
  -> filesystems, devices and firmware services as appropriate
```

[Source] `stand/liblua/lutils.c:388-449` maps names such as `getenv` , `setenv` and `perform` to C functions and creates the `loader` table. Its `io` table is loader-specific, defined at 407-415 and 476-479, rather than the ordinary Lua I/O library. `stand/liblua/lstd.h:37-68` supplies a minimal FILE/DIR adapter.

[Source] Extensions use a linker set: `stand/liblua/lutils.h:36-42` defines `LUA_COMPILE_SET` and `LUA_FOREACH_SET` . `stand/liblua/gfx_utils.c:250-275` adds `gfx_init_md` to the set; that initializer registers the `gfx` module. These are compiled-in initializers.


### One complete data-access trace {#one-complete-data-access-trace}

```text
loader.getenv("currdev")
  -> lua_getenv(L)                         stand/liblua/lutils.c:207-211
  -> getenv("currdev")                    stand/libsa/environment.c:148-158
  -> env_getenv("currdev")                stand/libsa/environment.c:43-50
  -> search environ and obtain its value
  -> lua_pushstring(L, value)              return the result to Lua
```

[Source] Lua globals, loader environment variables and EFI variables are separate stores. The above trace reads the C loader list. EFI variable access instead uses `RS->GetVariable` in `stand/efi/libefi/efienv.c:36-52` . `efi_init_environment` explicitly converts the system-table version into a loader variable named `efi-version` in `stand/efi/libefi/env.c:423-429` ; it does not import every EFI variable.


### Boot dispatch and the end of this context {#boot-dispatch-and-the-end-of-this-context}

[Source] For an ordinary amd64 ELF kernel, the relevant path is:

```text
core.boot() -> loader.perform(...) -> lua_perform()
  -> interp_builtin_cmd() -> command_boot()
  -> file_formats[fp->f_loader]->l_exec(fp) -> elf64_exec()
  -> bi_load(..., true) -> firmware memory map / Boot Services exit
  -> trampoline(...) -> kernel entry
```

[Source] `stand/lua/core.lua:433-439` calls the binding at `stand/liblua/lutils.c:97-109` . `stand/common/interp.c:178-199` dispatches through a command function pointer. `stand/common/boot.c:88-118` validates the loaded kernel and calls its format handler. `stand/efi/loader/arch/amd64/elf64_freebsd.c:48-65` supplies the ELF handler; lines 179-238 prepare data and call the trampoline. `stand/efi/include/efilib.h:78-85` clears `boot_services_active` after successful `ExitBootServices` . `amd64_tramp.S:40-56` switches the stack and page table and transfers to the kernel entry.

[Source] `stand/efi/loader/bootinfo.c:433-462` copies the environment and records its address in metadata. `stand/common/modinfo.c:165-197` serializes eligible variables and skips `EV_NOKENV` entries. This passes selected data, not the running Lua interpreter, to the kernel. If the EFI application exits while Boot Services are active, `efi_main.c:36-45` releases its heap before returning control through `BS->Exit` .


## Error paths {#error-paths}

[Source] If `lua_newstate` cannot complete initialization, `lstate.c:410-415` frees the partial state and returns NULL; `interp_preinit` reports failure and aborts. A startup-script error is printed and sets `autoboot_delay` to `NO` in `interp_init` .

[Source] `lua_perform` returns the native command status to Lua. `interp_builtin_cmd` reports an unknown command; `command_boot` returns `CMD_ERROR` with "no bootable kernel" if nothing suitable was loaded. `interp_run` at `stand/common/interp_lua.c:163-217` also provides Lua/CLI/builtin fallback handling for prompt input.


## Math and theory {#math-and-theory}

[Theory] The useful model is an initialization dependency graph. Services must exist before their consumers use them:

```text
EFI services -> loader heap -> Lua state -> registered bindings -> startup script
EFI devices/filesystems ------------------------------^ (file access)
```

[Theory] The actual initializer order follows these dependencies. No advanced mathematics is central here. Embedding an interpreter means satisfying its dependencies in the host environment, not requiring an already running OS process.


## Pitfalls and misconceptions {#pitfalls-and-misconceptions}

-   [Source] `loader_lua` is a build variant, while `stand/lua` contains shared startup scripts.
-   [Theory] No FreeBSD kernel yet does not mean no CPU, stack, memory or firmware services.
-   [Source] Lua state, C loader environment and EFI variable storage are distinct.
-   [Source] The 64 MiB allocation belongs to the whole loader heap.
-   [Source] `preinit_done` is an initialization guard, not a mutex.
-   [Source] `BS->Exit` ends an EFI application; `ExitBootServices` ends the Boot Services phase. Runtime Services have a different lifetime.


## Glossary {#glossary}

| 中文   | English                  | Meaning here                                              |
|------|--------------------------|-----------------------------------------------------------|
| 执行上下文 | execution context        | State and available services needed for execution         |
| 宿主程序 | host                     | The native loader embedding Lua                           |
| 绑定   | binding                  | C interface exposed to Lua                                |
| 注册表 | registry                 | Lua's internal table retaining interpreter-wide objects   |
| 链接器集合 | linker set               | Compiled-in pointers gathered into a linker-defined range |
| 独立运行环境 | freestanding environment | Execution without normal OS-process assumptions           |


## Self-check and read-only experiment {#self-check-and-read-only-experiment}

-   Q: Why can `lua_newstate(..., NULL)` still use loader facilities? A: NULL is allocator user data; C bindings retain access to the loader globals and services.
-   Q: Does `loader.getenv("currdev")` read firmware variable storage? A: It searches the loader's C environment list.
-   Q: Does the kernel inherit a running Lua VM? A: This handoff transfers prepared data and enters the kernel; it does not continue the Lua interpreter.

[Theory] In a disposable VM with the Lua EFI loader, interrupt autoboot and enter:

```lua
print(loader.getenv("script.lang"))
print(loader.getenv("currdev"))
print(loader.getenv("efi-version"))
```

Expected: `lua` , the current device identifier, and the EFI interface version. This checks access to C-established context through Lua bindings without modifying persistent configuration. This experiment was proposed, not run.


## Series and next steps {#series-and-next-steps}

1.  [loader-01: Boot overview]({{< relref "boot-to-kernel" >}})
2.  [loader-02: Assembly-to-C prerequisites]({{< relref "assembly-c-calls" >}})
3.  [loader-03: UEFI entry and native initialization]({{< relref "uefi-loader-entry" >}})
4.  This note: loader-04, Lua execution context.
5.  [ ] Read `interp_preinit` in semantic groups: allocation, library registration and extension initialization.
6.  [ ] Trace a single file read from `io.open` through the selected filesystem and device implementation.
