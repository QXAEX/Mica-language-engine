# Mica Engine

<img src="branding/mica-engine.png" width="96" height="96" alt="Mica Engine">

**公开预览版 · Public Preview**　`3.0.0-native-preview.6` · Windows x64 · Linux x86-64

Mica 是一门面向原生程序开发的编程语言。用随附的编译器可以生成应用和库，也可以把 x86 和 x64 代码放进同一个 `.m3d` 包，观察两个进程如何互调、更新代码和恢复状态。此版本供试用与验证，语法、工具接口和文件格式仍可能调整。

Mica is a programming language for native applications and libraries. The included compiler can also package x86 and x64 code in one `.m3d` file. Explore calls between two processes, update code and inspect the state after a rollback. Syntax, tool interfaces and file formats may change during the preview.

[四组可运行示例 · Examples](Examples/README.md) · [实验方法和结果 · Study](Research/StateReload/README.md) · [204 条观测 · CSV](Research/StateReload/observations.csv) · [AI Skills](Skills/README.md)

**获取完整预览版 · Get the preview**　从可写目录运行以下命令，然后打开[示例指南](Examples/README.md)。第一个程序用退出码返回 **42**。仅使用本机平台的工具包。

Run the commands in a writable directory and open the [example guide](Examples/README.md). Your first program should exit with **42**. Use the kit for your host OS.

```sh
git clone --depth 1 --branch main https://github.com/QXAEX/Mica-language-engine.git
cd Mica-language-engine
```

**分支**　`main` 跟随最新预览版，`1.0.3` 是版本维护分支。具体工具包版本以所选平台的 `kit.json` 为准。

**Branches**　`main` tracks the latest preview. `1.0.3` is the version branch. Check the selected platform’s `kit.json` for the exact build.

[中文使用手册](USAGE.zh-CN.md) · [English guide](USAGE.en.md)

| Windows x64 | Linux x86-64 | AI 中文 | AI English |
|---|---|---|---|
| [windows-x64/](windows-x64/) | [linux-x64/](linux-x64/) | [mica-dev-zh](Skills/mica-dev-zh/SKILL.md) | [mica-dev-en](Skills/mica-dev-en/SKILL.md) |

**直接交给聊天助手 · Single-file AI guides**　[中文](Skills/Mica.zh-CN.md) · [English](Skills/Mica.en.md)

[文件校验 · Checksums](SHA256SUMS.txt) · [AI 使用说明 · Skill setup](Skills/README.md)

## 切回相同代码，结果为什么不同？ · Same code, different result

两个计数器从 `(40, −1)` 开始。先用 A 计分，再热重载 B 计分，此时结果依次为 **42、47**。接下来只改一条请求，再次运行 A 的 `step()`。

Two counters start at `(40, −1)`. Score once with A, reload B and score again for **42, 47**. Change just one request before calling A's `step()` again.

| 请求 · Request | 再次计分前的状态 · State before the next call | 计算 · Calculation |
|---|---|---|
| 重新加载 A · Reload A | 保留当前值 · Keep current values `(43, 4)` | (43 + 1) + (4 + 2) = **50** |
| 回滚 · Roll back | 恢复切换时的快照 · Restore the snapshot `(41, 1)` | (41 + 1) + (1 + 2) = **45** |

在 Windows 10 和 Debian 13 虚拟机上，分别选用 32 位与 64 位主域。四组各重复三次，共 48 个独立会话、108 次调用。结论限于这两个类型兼容的计数器和串行操作。未测量吞吐量、切换耗时或并发一致性。

The study used Windows 10 and Debian 13 VMs, each with 32-bit and 64-bit primary workers. Three runs of four groups per configuration produced 48 independent sessions and 108 calls. The findings apply to sequential operations on these two compatible fields. The study did not measure throughput, switch latency or concurrent consistency.

[运行 A 与 B · Run the example](Examples/README.md) · [复现实验 · Reproduce the study](Research/StateReload/README.md) · [逐步数据 · Observations](Research/StateReload/observations.csv)

## 继续探索 · Explore the language

| 想实现的效果 · Try this | 观察结果 · What to look for | 动手实验 · Hands-on guide |
|---|---|---|
| 绑定字段、替换回调、调整倍率 · Field references, callbacks and multipliers | 红方剩 78 或 90 点，倍率改变让得分从 30 变成 45 · Red ends at 78 or 90. A capture changes 30 to 45. | [中文 1–3](Skills/mica-dev-zh/references/playbook.md) · [English 1–3](Skills/mica-dev-en/references/playbook.md) |
| 只改榜单的一段、设计存档 · Update a slice and design a save format | 结构体占 8 或 16 字节，换成编号后两种位宽都占 8 字节 · A record grows from 8 to 16 bytes. IDs keep it at 8. | [中文 4–6](Skills/mica-dev-zh/references/playbook.md) · [English 4–6](Skills/mica-dev-en/references/playbook.md) |
| 资源释放、批量领号 · Cleanup and ticket reservations | 异常时观察清理顺序，领取 3 张票后下个号码为 103 · Trace cleanup and reserve tickets 100–102. | [中文 7–8](Skills/mica-dev-zh/references/playbook.md) · [English 7–8](Skills/mica-dev-en/references/playbook.md) |
| 局中改规则再回滚 · Update scoring without ending a session | 分数依次为 **42 → 47 → 45**，可查每次更新后的状态 · Inspect both counters after each update. | [中文实验一](Skills/mica-dev-zh/references/runtime.md) · [English lab 1](Skills/mica-dev-en/references/runtime.md) |
| 两种位宽互相调用 · Call across widths and back | **64 → 32 → 64** 或 **32 → 64 → 32**，在同一个 `.m3d` 中跨域两次 · Two crossings in a single package. | [中文实验二](Skills/mica-dev-zh/references/runtime.md) · [English lab 2](Skills/mica-dev-en/references/runtime.md) |
| 导出插件或启动固件 · Expose a plugin or boot firmware | 检查导出表中的 `Twice`，或在 UEFI 中看到 `Mica UEFI 42` · Inspect the export table or the firmware console. | [插件](Skills/mica-dev-zh/references/targets.md) · [Plugins](Skills/mica-dev-en/references/targets.md) · [UEFI](native-uefi.md) |

**让 AI 一起做**　把上方单文件指南发给助手，指定一个实验。让它在修改前预测结果，说明对象寿命和执行域，再用实际编译器复核。每个小程序单独保存。

**Try it with an AI**　Share one of the single-file guides above. Ask the assistant to predict the effect of one edit, explain lifetime and execution domains, then verify the result with the compiler. Save each example separately.

## 安装与运行环境 · Installation and runtime

选择**开发机**对应的目录，完整复制该目录到可写位置。下文所有命令均从复制后的目录运行。更新时保留自己的工程和设置，完整替换程序文件。两个系统的数据不可混放。

Copy the folder matching your **development machine** to a writable location, keeping its contents together. Run the commands below from that folder. When upgrading, keep your projects and settings and replace the complete program tree. Keep files for different hosts separate.

**可选固件示例 · Optional firmware demo**　[BOOTX64.EFI](Examples/Firmware/EFI/BOOT/BOOTX64.EFI) 在 x64 UEFI 测试环境下打印 `Mica UEFI 42` 后返回固件。编译器不依赖它。请参考[固件指南](native-uefi.md)。

This unsigned x64 UEFI sample prints `Mica UEFI 42` and returns to firmware. It is independent of the compiler and IDE.

Mica Engine 可以从同一份 Mica 源码生成 Windows 和 Linux 的 x86、x64 控制台程序、共享库与静态库，还能生成 Windows 窗口程序。你可以选择单一位宽，也可以把两种位宽的代码放进一个 `.m3d` 包，用内置命令调用、热重载和回滚。

Mica Engine compiles Mica source into Windows and Linux console programs, shared libraries and static libraries for x86 and x64. Windows GUI applications are also supported. Choose a single target or package both widths in one `.m3d` file. The CLI can call exported functions, reload code and roll back a live session.

Windows 的 `bin/mica.exe` 内含多尺寸引擎图标。Linux 用户可将桌面启动器的图标指向仓库里的 `branding/mica-engine.png`。编译器是命令行工具，请在终端运行。

The Windows `bin/mica.exe` includes a multi-size icon. On Linux, a launcher can use `branding/mica-engine.png` in the repository. Run the compiler from a terminal.

## 命令行升级 · CLI migration

从 Native Preview 6 起，Windows 固定使用 `bin/mica.exe`，Linux 固定使用 `bin/mica`。更新构建脚本、CI 和编辑器任务时，只去掉编译器主文件名末尾的数字 `3`，参数保持原样。通过 `kit.json` 的 `version` 字段读取版本。保留 `project.mica3.json`、`mica3_host`、`mica3-live32`、`mica3-live64` 和调试库的现有名称。

Starting with Native Preview 6, the stable compiler paths are `bin/mica.exe` on Windows and `bin/mica` on Linux. In build scripts, CI and editor tasks, remove the trailing `3` from the compiler basename only. Keep the arguments unchanged. Read `version` from `kit.json`. Keep the existing names for `project.mica3.json`, `mica3_host`, `mica3-live32`, `mica3-live64` and the debug libraries.

## 第一个程序 · First program

在能看到 `kit.json`、`bin` 和 `modules` 的引擎目录打开终端。编译 Mica 项目无需安装 Clang、GCC、外部链接器、Python、JDK 或 Mica Studio。

Open a terminal in the engine directory containing `kit.json`, `bin` and `modules`. Building Mica projects requires no separate Clang, GCC, linker, Python, JDK or Mica Studio installation.

请逐行运行，确认每条命令成功后再继续。已有 `Hello` 工程时跳过 `new`。构建成功时编译器输出 JSON 并返回 **0**，最后运行的示例程序返回 **42**。

Run one command at a time. Skip `new` for an existing `Hello` project. A successful compiler invocation prints JSON and exits with **0**. The sample application you then launch exits with **42**.

**Windows · PowerShell**

```powershell
.\bin\mica.exe new Hello --template console
.\bin\mica.exe build Hello --preset run --modules modules -o answer.exe --executable
if ($LASTEXITCODE -eq 0) {
    .\answer.exe
    $LASTEXITCODE
}
```

**Linux · Shell**

```sh
chmod +x ./bin/mica
./bin/mica new Hello --template console
if ./bin/mica build Hello --preset run --modules modules -o answer --executable; then
    result=0
    ./answer || result=$?
    echo "$result"
fi
```

打开 `Hello/main.mica` 可以看到下面的程序。它用退出码传递计算结果，没有终端文字输出。

Open `Hello/main.mica` to see the program below. It returns the calculation as its exit code without printing any text.

```mica
i32 main() {
    return 6 * 7;
}
```

**下一步**　用 UTF-8 保存修改，再从 `build` 开始运行。把 `6 * 7` 改成 `6 * 8`，退出码应变成 **48**。`Hello/project.mica3.json` 决定预设和编译目标。`-o` 决定产物位置。将项目与工具包分目录存放、排查旧文件或模块加载问题，见[中文手册](USAGE.zh-CN.md)第 1、8 节。

**Next step**　Change `6 * 7` to `6 * 8`, save as UTF-8, then repeat from `build`. The new exit code should be **48**. `Hello/project.mica3.json` defines the preset and target. `-o` chooses the output location. Sections 1 and 8 of the [English guide](USAGE.en.md) cover separate project directories, stale outputs and module loading.

## 选择项目 · Choose a project

| `new` 参数 · Option | 预设 · Preset | 用途 · Use |
|---|---|---|
| `--template console` | `run` | 本机 x64 程序 · Host x64 program |
| `--template console32`, `console64` | `run` | 显式选择 x86 或 x64 · Explicit x86 or x64 console target |
| `--template window32`, `window64` | `window` | Windows 窗口程序 · Windows GUI application |
| `--template static32`, `static64` | `static` | Windows `.lib` 或 Linux `.a` · Link functions into the client |
| `--template library32` | `library` | x86 DLL 或 SO · x86 DLL or shared object |
| `--template library64` | `library` | x64 DLL 或 SO · x64 DLL or shared object |
| `--template uefi64` | `firmware` | x64 固件应用 · Unsigned `BOOTX64.EFI` |
| `--template native-dual` | `native64`, `native32` | 同一包内双向调用与热重载 · Bidirectional calls and hot reload in one package |

`native64` 预设的示例从 64 位调用 32 位，再返回 64 位执行。改选 `native32`，调用方向反转。两种情况下，公开函数 `Evaluate(40)` 均返回 **42**。

With the `native64` preset, the starter calls from 64-bit code into 32-bit code and back into 64-bit code. Select `native32` to reverse the route. The exported `Evaluate(40)` returns **42** in either case.

```powershell
.\bin\mica.exe new Dual --template native-dual
.\bin\mica.exe build Dual --preset native64 --modules modules -o dual.m3d
.\bin\mica.exe run dual.m3d --call Evaluate 40
```

```sh
./bin/mica new Dual --template native-dual
./bin/mica build Dual --preset native64 --modules modules -o dual.m3d
./bin/mica run dual.m3d --call Evaluate 40
```

## 源码符号 · Source symbols

为上面的 `Hello` 工程添加 `--sidecar`，即可在一次构建中输出程序和源码符号文件。Studio 新建工程采用 `Debug-x86`、`Release-x64` 等预设，双位宽组合带 `-dual` 后缀。请按清单中的预设名构建。

Use `--sidecar` to build the `Hello` program above and its source symbol file together. New Studio projects use presets such as `Debug-x86` and `Release-x64`, with a `-dual` suffix for dual-width builds. Choose a name listed in your project manifest.

```powershell
.\bin\mica.exe build Hello --preset run --modules modules --sidecar native.symbols@1=answer.exe.mdbg.json -o answer.exe
```

```sh
./bin/mica build Hello --preset run --modules modules --sidecar native.symbols@1=answer.mdbg.json -o answer --executable
```

Studio 的 Debug 预设会请求 `.mdbg.json`。普通 x64 程序和动态库还会嵌入私有符号。Release 默认省略这两项。配置不改变优化级别。分发前请检查内部名称。

Studio's Debug presets request `.mdbg.json`. Ordinary x64 applications and shared libraries also include private symbols in the image. Release omits both by default. These options leave optimization levels unchanged. Check for internal names before shipping.

## UEFI x64 系统应用 · Firmware applications

两类开发机都支持 Windows、Linux 和 UEFI 三类目标。用 `new Firmware --template uefi64` 创建工程，再用 `build Firmware --preset firmware --modules modules -o BOOTX64.EFI` 生成未签名的 x64 UEFI 应用。该文件需由兼容固件加载，不能在 Windows 或 Linux 中直接启动。此模板仅提供固件应用入口。详见 [UEFI 系统应用](native-uefi.md)。

Both development hosts can target Windows, Linux and UEFI. Use `new Firmware --template uefi64` followed by `build Firmware --preset firmware --modules modules -o BOOTX64.EFI` to create an unsigned x64 UEFI application. It runs under compatible firmware. Windows and Linux cannot start it directly. This template covers firmware applications only. See [UEFI applications](native-uefi.md).

## 选择链接方式 · Choosing how to link

希望程序包含库函数时，使用 `static32` 或 `static64`。将生成的库通过 `--input native.library32@1=FILE` 或 `--input native.library64@1=FILE` 传给调用方的构建命令。使用当前版本 Mica 生成的库，确保系统、架构及公开签名一致。需要在运行时替换独立库时，使用 `library32` 或 `library64`。完整命令见[原生工程与静态库](native-products.md)。

For a self-contained client, use `static32` or `static64`. Pass the resulting archive to the client build with `--input native.library32@1=FILE` or `--input native.library64@1=FILE`. Use a library produced by this Mica release and match the operating system, architecture and public signatures. Choose `library32` or `library64` for a separately loaded library. See [Native products and static libraries](native-products.md) for commands.

## 发行说明 · Distribution notes

- 此仓库公开编译好的引擎、配置、文档、教学示例与实验数据。编译器和 Studio 的实现源码未公开。`bin/` 中是 CLI 和宿主库，`modules/` 包含 47 个原生发行模块，`kit.json` 和 `templates/studio.json` 用于识别工具包和项目模板。保持目录结构完整。<br>
  This repository distributes the compiled engine, configuration, documentation, teaching examples and research data. Compiler and Studio implementation sources are private. Keep the CLI and host library in `bin/`, all 47 modules in `modules/`, and the kit metadata in `kit.json` and `templates/studio.json`.
- 普通 DLL 或 SO 要求加载进程与库同位宽。`.m3d` 通过 Mica 调度独立进程。跨进程传递定宽标量，指针和引用留在各自进程内。  
  A DLL or shared object must match the loading process's width. Mica runs a `.m3d` through separate processes. Pass fixed-width scalars between them and keep pointers and references local.
- 运行 x86 代码需要 Windows WOW64 或 Linux 内核的 IA32 支持。请为目标程序提供同位宽的动态依赖，并在目标系统上验证交叉编译的产物。  
  Running x86 code requires WOW64 on Windows or IA32 support in the Linux kernel. Supply matching runtime libraries and test cross-compiled outputs on their target OS.

使用手册包含指针与 `const`、多文件工程、跨系统构建、C 接口和热重载示例。反馈问题时请提供系统、引擎版本、目标位宽、预设、诊断代码与最小复现步骤，移除私人路径和敏感数据。

The guides cover pointers and `const`, multiple files, cross-compilation, C interfaces and live updates. When reporting an issue, include the OS, engine version, target width, preset, diagnostic code and minimal reproduction steps. Remove private paths and sensitive data.

完整工具包有 55 个文件。`bin/` 还包含供 Studio 使用的 32 位和 64 位热重载宿主，以及 `mica3dbg32` 和 `mica3dbg64` 两个插桩调试库，Windows 后缀为 `.dll`，Linux 为 `.so`。Linux 上使用 32 位动态库时请准备对应的 32 位系统加载器和 libc。只加载自己信任的项目与依赖。主机位宽和目标位宽须满足调用要求。

The 55-file kit includes Studio's two live hosts and the `mica3dbg32` and `mica3dbg64` instrumentation libraries in `bin/`. Their suffix is `.dll` on Windows and `.so` on Linux. On Linux, loading ordinary 32-bit shared libraries requires the system’s 32-bit loader and libc. Run only trusted projects and dependencies. Keep the host binaries and debug libraries beside the CLI.
