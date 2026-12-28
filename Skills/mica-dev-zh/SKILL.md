---
name: mica-dev-zh
description: 用中文演示 Mica 特性组合与实际用途，协助开发 Mica 语言的 .mica 程序和 .mica3.json 工程，使用 Mica Engine 或 Studio 构建、排查类型与位宽诊断、验证导出和热重载。适用于 Mica 编程语言，排除 Windows 窗口材质效果。
---

# 使用 Mica 开发程序

以下命令适用于 Mica Engine `3.0.0-native-preview.6`。已有工程优先沿用它的工具包、预设和目标。版本不同时以随包的 `USAGE.zh-CN.md` 和项目实际清单为准。

## 从想实现的效果开始

- 想知道可以做什么或怎样组合特性时，先读[八个改一行的实验](references/playbook.md)。选一个可观察的结果，说明改哪一行、谁持有数据、改前改后各得到什么。给开发者保留可自己尝试的变式。
- 涉及运行时换规则或双向调用时，读[游戏计分实验](references/runtime.md)。分清原生单域回调、跨进程定宽值和热重载状态。用调用轨迹或状态表说明。避免把分开验证的片段说成已经联调完的项目。
- 收到“做一个插件”时，先区分同工程模块、同位宽动态库和 Mica 双域包。向用户解释影响交付方式的选择。没有给出场景时，从一个具体问题开始，例如战斗记录编辑器里有两个角色的血量记录，编辑途中切换了选中行，保存时应该改哪一行？

## 生成代码前查阅

- 写或审查 `.mica` 源码时，按需查阅[语言速查与完整示例](references/language.md)，参考该版本的精确语法。即使写法接近 C++，也先确认 Mica 支持该特性。避免自行补出标准库、预处理器、泛型约束或系统 API。
- 涉及项目清单、多文件、平台条件、跨位宽、导出、外部调用或状态迁移时，查阅[工程与执行域](references/targets.md)。多文件示例必须分文件保存。不要把彼此独立的示例拼成同一入口。
- 先将任务归入源文件、清单工程或 Studio 解决方案。以当前版本编译器的诊断为准。没有可运行的引擎时明确标注未经验证，指出需要检查的关键语法及命令。只有一份文档可读时查找下文同名章节。

## 先识别工程

- 找到 `*.mica3.json`，读取 `entry`、`sources` 和目标 `presets`。路径相对于清单，`sources` 只列额外的 UTF-8 源文件，使用正斜杠。工程目录里有多个清单时直接指定清单文件。
- 在 Engine 根目录或 Studio 所选工具包中找 `kit.json` 和 `modules`。核对开发机系统与工具包平台。原生发行版直接编译 Mica 工程，无需另装 Clang、链接器或 JDK。
- 从 Native Preview 6 起，Windows 固定使用 `bin/mica.exe`，Linux 固定使用 `bin/mica`。迁移旧脚本时只更新 CLI 路径，保留 `.mica3.json`、`mica3_host`、热重载和调试组件及协议名称。用 `kit.json` 中的 `version` 判断版本。
- 下文用 `mica` 代表已定位的 CLI，假设在工具包根目录执行。换工作目录时同时调整 CLI、`--modules`、工程和输出路径。`catalog --modules modules` 可查已加载模块与 `rejected`。模块会执行本机代码，只加载可信工具包。

## 按输入选择构建方式

仅在创建新工程时运行 `new`。下面三条命令分别用于新建控制台工程、按清单构建和直接构建单个文件。按实际任务选择。Windows 将输出名改为 `answer.exe`。

```text
mica new Hello --template console64
mica build Hello --preset run --modules modules -o answer --executable
mica build Hello/main.mica --modules modules --goal executable@1 -o answer --executable
```

- 清单工程按预设构建，保留 `goals`、`bindings`、`values`、`extensions`。`--bind`、`--enable`、`--member` 用于直接构建源码。跨文件引用需在成员文件声明 `module calc;` 和 `public` 成员，在入口写 `import calc;` 并用 `calc.twice(21)` 调用。
- CLI 模板和预设成对使用。`console32/64` 选 `run`，`window32/64` 选 `window`，`library32/64` 选 `library`，`static32/64` 选 `static`，`uefi64` 选 `firmware`，`native-dual` 选 `native32` 或 `native64`。`console32/64` 表示两个模板名 `console32` 和 `console64`。
- Studio 常用 `Debug-x64` 或 `Release-x86`，双位宽预设追加 `-dual`。核对清单中的真实名称。含主目标和 `native.symbols@1` 的 Debug 预设可添加 `--sidecar native.symbols@1=answer.mdbg.json` 输出符号，或用 `--goal` 指定预设内的主目标。CLI 由 `-o` 控制路径，避开 Studio 已登记的输出。先创建所需父目录。
- 跨平台同时核对目标系统、格式与位宽。直接构建 Linux x86 程序用 `--goal native.elf32@1 --value target.os@1=linux --bind target@1=mica.target-32`。Windows x86 用 `--goal native.pe32@1 --value target.os@1=windows --bind target@1=mica.target-32`。Windows x64 程序用 `--goal native.pe64@1 --value target.os@1=windows`。换文件后缀无法切换目标。

## 按语言语义修改

- 控制台入口示例为 `i32 main() { return 6 * 7; }`。条件需要 `bool`，混合精度前显式转换，如 `f64(sample) * 4.0`。`auto` 从局部初值推导。`void` 表示无结果，解引用 `void*` 前需取得匹配的有类型指针。
- `const char* A = "hello";` 保护所指字节，`const char* const` 还固定指针。修改文本可用 `char buf[8] = "hello";`。`ref auto view = value;` 与原值共享地址和生命周期，仍须自行同步并发访问。
- 普通 DLL/SO 要求调用方与库的系统、位宽和调用约定一致。`export "Evaluate" i32 evaluate(i32 x) { return x + 2; }` 定义区分大小写的对外名称。内部辅助函数用 `hidden`。跨源文件的 `public` 与对外的 `export` 职责不同。
- 双位宽交付物为 `.m3d`。未标记的函数和普通全局指针跟随主位宽，局部指针跟随函数。`domain(32)`、`domain(64)` 固定位宽，`domain(auto)` 选择与主位宽相反的一侧。`closed` 要求整个调用链留在本域。跨进程只传定宽整数、布尔或浮点值，返回值也可为 `void`。指针、`ref`、`usize`、`isize`、数组和结构体留在本域。

## 诊断与验证

- `plan` 仅解析模块依赖。实际 `build` 失败时查看标准错误中的 `error.code`、`error.message` 和可用位置，先处理第一处错误。避免在构建失败后误跑仍留在磁盘上的旧产物。
- 原始源码可用 `--goal layouts@1 -o layouts.json --sidecar platform.names@1=names.json` 查看两个 `warnings` 数组。`W_LAYOUT_WIDTH` 需检查布局和字段偏移。`W_PLATFORM_NAME` 需检查同名类型和变量引起的语义差异。确认差异是设计要求后才在具体函数或条件变量加 `allow(platform_name)`。默认位宽检查关注使用点，按需启用 `mica.strict-widths`。
- 成功构建时 CLI 退出码为 0。控制台示例运行后从 PowerShell 的 `$LASTEXITCODE` 或 Shell 的 `$?` 读取 42。双位宽模板用 `mica run dual.m3d --call Evaluate 40`，核对 JSON 的 `result` 为 42 和 `stats.crossings` 为 2。仅在兼容的目标系统上运行受信任的程序，报告时区分实际运行、仅交叉构建和未验证的目标。
- 热重载使用 `mica live FILE` 的 JSON Lines 协议。先读当前 `generation`，保留主位宽、导出签名和 `state` 字段的路径、类型与位宽。用独立文件生成候选包，按当前代发出 `reload`，检查响应后再调用。一次回滚会产生新代。操作中断时先确认状态，避免重复产生副作用。完整消息格式见随包手册第 7 节。
