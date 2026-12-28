# Mica 原生工程、构建配置与静态库 / Native projects, build configurations and static libraries

**Mica Studio · Mica Engine 3.0.0-native-preview.6**

## 中文

### 在 Studio 中创建项目

按 **Ctrl+N**，先选目标平台，再从当前工具包支持的类型中选择一项。输入项目名，在“项目位置”选择父目录，核对最终根目录和产物名后点击“创建项目”。默认父目录为当前工作区。选择其他位置时请先保存工作并停止调试、热重载和生成任务。创建后 Studio 会单独打开新项目。一个新项目只为选定的平台生成预设。

| 目标平台 | 可选项目类型 | 普通产物 |
|---|---|---|
| Windows | 控制台程序、窗口程序、动态库、静态库 | `.exe`、`.dll`、`.lib` |
| Linux | 控制台程序、动态库、静态库 | ELF 程序、`.so`、`.a` |
| 原生系统 UEFI | 固件应用 | `BOOTX64.EFI`，仅支持 x64 |

项目以 **Debug、x64** 打开。工具栏分别控制构建配置和目标架构。切到 x86 会选择 `Debug-x86`，再切到 Release 会选择 `Release-x86`。下一次检查、生成或运行使用新的预设。旧项目仍使用原有预设。跨系统生成的程序需在目标系统中运行。

**双位宽调用**是本机控制台和动态库的可选功能。可在向导中勾选，也可在项目工具栏切换。在双位宽模式下，架构决定主执行域，预设名附加 `-dual`，例如 `Debug-x64-dual`。Mica 运行器通过两个进程执行 x86 和 x64 原生代码，两边函数可相互调用。指针必须留在所属进程。交付文件是 `.m3d`，不能用系统的 DLL/SO 加载接口直接打开。运行前请确认系统支持两种位宽。

### 构建与保存符号

| 配置 | 在 Studio 中生成的文件 |
|---|---|
| Debug | 主产物和 `主产物文件名.mdbg.json`。x64 单域控制台程序、窗口程序及动态库还会在镜像内保存私有函数符号。 |
| Release | 主产物。默认不请求源码符号文件或镜像内的私有调试符号。 |

两种配置共用当前代码生成器，切换到 Release 不会启用额外的优化级别。普通 DLL/SO 的公开导出规则在两种配置下相同。

Debug 的 `MDBG1` 文件包含源文件序号、位置、名称、类型和控制流信息。它不记录机器指令地址，也不含完整源码，但可能暴露内部标识符。Release 不会删除之前保存在磁盘上的 Debug 文件。建议分目录保存两种配置的产物，发布前核对交付清单。

按 **Ctrl+Shift+B** 成功后，Studio 会把产物写入磁盘。用“项目 → 打开输出目录”查看文件，在“构建产物”中可以复制路径、定位文件或另存副本。默认目录从项目根目录开始。

| 用途 | 默认模板 |
|---|---|
| 输出目录 | `bin/$(Platform)/$(Configuration)/$(Architecture)` |
| 中间目录 | `obj/$(Platform)/$(Configuration)/$(Architecture)` |

例如 Windows 的 `Debug-x86` 控制台程序生成到 `bin/windows/Debug/x86/Demo.exe`。双位宽预设按主域确定架构，两个目录都自动追加 `dual`。在“项目 → 项目属性…”中，为“全部配置”设置默认值，或在“当前预设”单独覆盖任一项。留空逐项继承，核对“实际目录”后保存。更改目录不会移动旧文件。设置仅保存在本机当前用户下。

“重新生成项目”重新编译。若编译失败，原先生成的文件仍可能存在，请按本次生成结果判断是否可交付。“清理项目”只处理当前预设可确认归属的文件和缓存。需要清理原目录时先在原配置下执行。

也可以在独立 Engine 根目录直接构建 Studio 创建的项目。CLI 自行指定输出路径。例如项目目录为 `Demo`，使用本机控制台、单域模式。以下命令分别生成 x86 调试版与 x64 发布版。

```powershell
./bin/mica.exe build Demo --modules modules --preset Debug-x86 -o Demo32.exe --sidecar native.symbols@1=Demo32.exe.mdbg.json
./bin/mica.exe build Demo --modules modules --preset Release-x64 -o Demo64.exe
```

```sh
./bin/mica build Demo --modules modules --preset Debug-x86 --executable -o Demo32 --sidecar native.symbols@1=Demo32.mdbg.json
./bin/mica build Demo --modules modules --preset Release-x64 --executable -o Demo64
```

命令行的 `-o` 指定主产物，`--sidecar native.symbols@1=文件名` 指定源码符号文件。两者路径必须不同。对含多个输出的 Debug 预设，如只需主产物，可显式选择预设中的目标，例如本机单域控制台用 `--goal executable@1`。显式设置 `native.debug@1=0` 同时请求源码符号会得到 `E_DEBUG`。

### 独立引擎的命令行模板

从所选平台的 Engine 根目录运行下列命令。Windows 在 PowerShell 中使用 `./bin/mica.exe`，Linux 使用 `./bin/mica`。每次 `new` 需要一个尚不存在的目录。生成的 `main.mica` 和 `project.mica3.json` 可以直接编辑。64 位引擎可为 x86 和 x64 生成代码。

| 模板 | 预设 | 产物 | 示例行为 |
|---|---|---|---|
| `console32`、`console64` | `run` | Windows EXE 或 Linux ELF | 退出码为 42 |
| `window32`、`window64` | `window` | Windows GUI 子系统 EXE | 弹出标题为 Mica Window 的对话框，关闭后正常退出 |
| `library32`、`library64` | `library` | Windows DLL 或 Linux SO | 公开 `Evaluate`，隐藏 `increment` |
| `static32`、`static64` | `static` | Windows COFF 静态库或 Linux ELF 静态库 | 构建时将函数链接到调用方 |
| `native-dual` | `native32`、`native64` | 双域执行包 `.m3d` | 按函数执行域调度工作进程 |
| `uefi64` | `firmware` | 未签名的 `BOOTX64.EFI` | 由兼容的 x64 UEFI 固件加载，详见 [UEFI 系统应用](native-uefi.md) |

以上模板名和预设名用于 `mica new`。`native-dual` 是命令行的双位宽示例。兼容模板 `console` 仍生成 64 位控制台工程。模板里的 32 和 64 表示目标位宽。普通动态库和静态库必须与调用程序的目标系统、架构和接口匹配。

### Windows 窗口与控制台

```powershell
./bin/mica.exe new Hello --template window64
./bin/mica.exe build Hello --modules modules --preset window -o Hello.exe
./Hello.exe
./bin/mica.exe new Terminal --template console32
./bin/mica.exe build Terminal --modules modules --preset run -o Terminal.exe
./Terminal.exe
$LASTEXITCODE
```

`window32` 和 `window64` 都使用 `i32 main()`。预设通过 `native.subsystem@1=windows` 选择 PE 子系统 2，并将 `MessageBoxA` 映射到 `user32.dll`。窗口由示例源码调用系统 API 创建。仅选择子系统不会自动创建窗口。控制台是默认值，也可显式设为 `console`。在 Linux 上新建窗口工程可交叉生成 Windows EXE。ELF 目标指定 Windows 子系统会报 `E_SUBSYSTEM`。本模板不提供 Linux 图形工具包。

### 把函数编入程序

先创建以下 `client.mica`。公开名称和参数、返回类型都要与静态库一致。

```mica
extern "C" i32 Evaluate(i32 value);

i32 main() {
    return Evaluate(40);
}
```

Windows x64 示例

```powershell
./bin/mica.exe new Math64 --template static64
./bin/mica.exe build Math64 --modules modules --preset static -o Math64.lib
./bin/mica.exe build client.mica --modules modules --goal executable@1 --input native.library64@1=Math64.lib -o Client.exe
./Client.exe
$LASTEXITCODE
```

Linux x86 示例，运行时需要内核支持 IA32

```sh
./bin/mica new Math32 --template static32
./bin/mica build Math32 --modules modules --preset static -o Math32.a
./bin/mica build client.mica --modules modules --goal executable@1 --bind target@1=mica.target-32 --bind executable@1=mica.native-executable32 --input native.library32@1=Math32.a --executable -o Client
./Client
echo "$?"
```

两种示例都应返回 42。编译完成后可单独分发调用程序。传入多个库时，重复使用 `--archive native.library64@1=库文件` 或其 32 位对应项，勿在同一输入上混用 `--input` 与 `--archive`。Mica 按完整成员链接，重名的公开函数会触发链接诊断。为避免路径歧义，工程预设的 `values` 只接收文本选项，二进制库通过 CLI 传入。

### 目标与边界

| 选项 | 含义 |
|---|---|
| `--value target.os@1=windows`、`--value target.os@1=linux` | 在解析和类型检查前确定目标系统。省略时使用宿主约定。 |
| `native.pe32@1`、`native.pe64@1`、`native.dll32@1`、`native.dll64@1` | 明确选择 Windows 镜像写入器 |
| `native.elf32@1`、`native.elf64@1`、`native.so32@1`、`native.so64@1` | 明确选择 Linux 镜像写入器 |
| `static@1` | 使用 `mica.native-static64` 或 `mica.native-static32`，按目标系统生成 `.lib` 或 `.a` |
| `--bind target@1=mica.target-32` | 所有 32 位目标都需要此选择。工程模板已配置。 |

跨系统构建时同时给出目标系统和对应的镜像目标。命令行的 `executable@1`、`shared@1` 使用宿主镜像格式。例子中的 `--goal` 直接用于源文件。如需通过工程构建，请将同样的目标、绑定和文本值写进对应预设。

```sh
./bin/mica build Math32/main.mica --modules modules --goal native.dll32@1 --value target.os@1=windows --bind target@1=mica.target-32 -o Math32.dll
./bin/mica build Math32/main.mica --modules modules --goal static@1 --value target.os@1=windows --bind target@1=mica.target-32 --bind static@1=mica.native-static32 -o Math32.lib
```

静态库采用标准归档索引、单个 COFF 或 ELF 可重定位对象和平台 C ABI 导出。Windows x86 使用 cdecl 名称修饰。Mica 读取对象里的 `.mica` 节来核对签名和内部入口。保持该节完整，使用本工具包生成的库。Mica 链接器当前不接受任意第三方静态库。首版适合自包含函数，使用定宽标量作为公开参数及结果。库不支持可写全局存储、外部动态导入或需要运行时分配器的代码。静态库和普通共享库均不能直接用作可执行入口。

## English

### Create a project in Studio

Press **Ctrl+N**, select the target platform, then choose an available project type. Enter a name, select a parent folder under **项目位置** and check the root and filename before creating the project. The parent defaults to the current workspace. Before selecting a different parent, save your work and stop builds, debugging and live sessions. Studio opens the new root as a separate workspace. It generates presets for the selected platform only.

| Target | Project types | Regular outputs |
|---|---|---|
| Windows | Console, window, shared library, static library | `.exe`, `.dll`, `.lib` |
| Linux | Console, shared library, static library | ELF executable, `.so`, `.a` |
| UEFI | Firmware application | `BOOTX64.EFI`, x64 only |

New projects open in **Debug, x64**. Configuration and architecture have separate toolbar controls. Selecting x86 activates `Debug-x86`. Changing the configuration to Release then activates `Release-x86`. The next check, build or run uses the active preset. Existing projects keep their original presets. Run cross-built programs on their target system.

**Dual-width calls** are optional for console and shared-library projects targeting the host OS. Enable them in the wizard or the project toolbar. The selected architecture sets the primary domain and the preset gains a `-dual` suffix, as in `Debug-x64-dual`. The Mica runner executes native x86 and x64 code in separate processes. Functions can call each other in either direction. Pointers stay in their owning process. The output is a `.m3d` package. The OS library loader cannot open it as a DLL or SO. Running it requires support for both widths.

### Build and save symbols

| Configuration | Studio build outputs |
|---|---|
| Debug | The main file and `<main filename>.mdbg.json`. Single-domain x64 console programs, window programs and shared libraries also embed private function symbols. |
| Release | The main file. The default preset omits the source symbol file and embedded private debug symbols. |

Both configurations use the current code generator. Release adds no extra optimization level. Public DLL/SO export rules stay the same in both configurations.

The `MDBG1` file records source unit indices, locations, names, types and control flow. It omits machine instruction addresses and the complete source text but can expose internal identifiers. Release leaves previously saved Debug files on disk. Save the two configurations in separate directories and check the files you distribute.

Press **Ctrl+Shift+B**. A successful build writes files to disk. Choose **项目 → 打开输出目录** (Project → Open output folder) or use **构建产物** (Build artifacts) to copy paths, locate files or save copies. The default paths are relative to the project root.

| Purpose | Default template |
|---|---|
| Output | `bin/$(Platform)/$(Configuration)/$(Architecture)` |
| Intermediate | `obj/$(Platform)/$(Configuration)/$(Architecture)` |

For example, a Windows `Debug-x86` console build produces `bin/windows/Debug/x86/Demo.exe`. Dual-width builds use the primary architecture and append `dual` to both paths. Under **项目 → 项目属性…** (Project → Project properties), set project-wide defaults in **全部配置** or override either field for **当前预设**. Blank fields inherit independently. Check **实际目录** (Resolved folder) before saving. Settings apply to the current local user. Changing paths leaves previous files in place.

**重新生成项目** (Rebuild) recompiles the project. An earlier build may remain after a failed compile, so check the latest build result before delivery. **清理项目** (Clean) acts only on verified outputs and cache files for this preset. Clean under the old configuration before changing folders if you want to remove the previous output.

You can also build Studio projects from your installed Engine directory. The CLI uses explicit output paths. These commands assume a local single-domain console project in `Demo` and produce an x86 debug build and an x64 release build.

```powershell
./bin/mica.exe build Demo --modules modules --preset Debug-x86 -o Demo32.exe --sidecar native.symbols@1=Demo32.exe.mdbg.json
./bin/mica.exe build Demo --modules modules --preset Release-x64 -o Demo64.exe
```

```sh
./bin/mica build Demo --modules modules --preset Debug-x86 --executable -o Demo32 --sidecar native.symbols@1=Demo32.mdbg.json
./bin/mica build Demo --modules modules --preset Release-x64 --executable -o Demo64
```

Use different paths for the main output (`-o`) and the source symbol file (`--sidecar native.symbols@1=FILE`). To save only the main product of a multi-output Debug preset, select its goal explicitly, for example `--goal executable@1` for a local single-domain console project. Requesting source symbols together with an explicit `native.debug@1=0` produces `E_DEBUG`.

### Standalone Engine CLI templates

Run the examples from your installed Engine directory. Use `./bin/mica.exe` in Windows PowerShell or `./bin/mica` on Linux. Each `new` command needs a fresh directory. Edit the generated `main.mica` and `project.mica3.json` directly. The 64-bit engine generates x86 and x64 code.

| Template | Preset | Product | Sample behavior |
|---|---|---|---|
| `console32`, `console64` | `run` | Windows EXE or Linux ELF | Exits with status 42 |
| `window32`, `window64` | `window` | Windows GUI executable | Shows a dialog titled Mica Window and exits when dismissed |
| `library32`, `library64` | `library` | Windows DLL or Linux SO | Publishes `Evaluate` and keeps `increment` private |
| `static32`, `static64` | `static` | Windows COFF or Linux ELF archive | Links the functions into the client at build time |
| `native-dual` | `native32`, `native64` | Dual-domain `.m3d` package | Dispatches functions to workers by execution width |
| `uefi64` | `firmware` | Unsigned `BOOTX64.EFI` | Loaded by compatible x64 UEFI firmware. See [UEFI applications](native-uefi.md). |

The names and presets above apply to `mica new`. The CLI retains `native-dual` as a dual-width sample and `console` as a 64-bit console template. Width suffixes specify the target architecture. Match the platform, architecture and signature of each regular shared or static library with the client.

### Windows GUI and console

```powershell
./bin/mica.exe new Hello --template window64
./bin/mica.exe build Hello --modules modules --preset window -o Hello.exe
./Hello.exe
./bin/mica.exe new Terminal --template console32
./bin/mica.exe build Terminal --modules modules --preset run -o Terminal.exe
./Terminal.exe
$LASTEXITCODE
```

Both GUI templates start in `i32 main()`. The preset selects PE subsystem 2 using `native.subsystem@1=windows` and maps `MessageBoxA` to `user32.dll`. The sample creates the dialog through this API. The subsystem setting alone creates no window. Console is the default and accepts the explicit value `console`. Creating a window project on Linux cross-compiles a Windows EXE. ELF builds reject the Windows subsystem with `E_SUBSYSTEM`. These templates do not include a Linux GUI toolkit.

### Link library functions into a client

Save this as `client.mica`. The public alias, argument types and result must match the library.

```mica
extern "C" i32 Evaluate(i32 value);

i32 main() {
    return Evaluate(40);
}
```

Windows x64

```powershell
./bin/mica.exe new Math64 --template static64
./bin/mica.exe build Math64 --modules modules --preset static -o Math64.lib
./bin/mica.exe build client.mica --modules modules --goal executable@1 --input native.library64@1=Math64.lib -o Client.exe
./Client.exe
$LASTEXITCODE
```

Linux x86 on an IA32-capable kernel

```sh
./bin/mica new Math32 --template static32
./bin/mica build Math32 --modules modules --preset static -o Math32.a
./bin/mica build client.mica --modules modules --goal executable@1 --bind target@1=mica.target-32 --bind executable@1=mica.native-executable32 --input native.library32@1=Math32.a --executable -o Client
./Client
echo "$?"
```

Both clients should exit with status 42 and run without the library file. To link several libraries, repeat `--archive native.library64@1=FILE` or the 32-bit equivalent. Use either `--input` or `--archive` for any given kind. Mica links whole members and reports duplicate public definitions. Project `values` accept text options only. Supply binary library inputs through the CLI.

### Target selection and limits

| Option | Meaning |
|---|---|
| `--value target.os@1=windows`, `--value target.os@1=linux` | Select target semantics before parsing and checking. Defaults to host conventions. |
| `native.pe32@1`, `native.pe64@1`, `native.dll32@1`, `native.dll64@1` | Explicit Windows image writers |
| `native.elf32@1`, `native.elf64@1`, `native.so32@1`, `native.so64@1` | Explicit Linux image writers |
| `static@1` | Select `mica.native-static64` or `mica.native-static32`. The target OS determines the archive format. |
| `--bind target@1=mica.target-32` | Required for 32-bit targets. The templates already set this. |

For a cross build select the target OS and corresponding image goal together. The `executable@1` and `shared@1` aliases select the host image format. These examples use source-file builds. For a project, put the same goals, bindings and values in its preset.

```sh
./bin/mica build Math32/main.mica --modules modules --goal native.dll32@1 --value target.os@1=windows --bind target@1=mica.target-32 -o Math32.dll
./bin/mica build Math32/main.mica --modules modules --goal static@1 --value target.os@1=windows --bind target@1=mica.target-32 --bind static@1=mica.native-static32 -o Math32.lib
```

Each static library has a standard archive index and one COFF or ELF relocatable object with platform C ABI exports. Windows x86 uses cdecl name decoration. Mica checks signatures and private entry offsets using the object's `.mica` section. Preserve this section and use archives from this kit. The Mica linker does not yet consume arbitrary third-party archives. This release supports self-contained functions with fixed-width scalar interfaces. Writable globals, dynamic imports and runtime allocator dependencies are unsupported in static libraries. Static and shared libraries require a separate client program.
