# Mica Engine 使用手册

**3.0.0-native-preview.6** · Windows x64 · Linux x86-64

[概览](README.md) · [可运行示例](Examples/README.md) · [状态回滚实验](Research/StateReload/README.md) · [English guide](USAGE.en.md)

想先看语言能做什么，可以从[绑定字段、切换规则等八个小实验](Skills/mica-dev-zh/references/playbook.md)或[热重载和双位宽实验](Skills/mica-dev-zh/references/runtime.md)开始。每个实验都列出了预期结果与使用限制。

第一次使用时，先按第 1 节跑通示例，再从第 2 节选一个语法示例。已有工程可以直接查看下表。

| 我想做什么 | 从哪里开始 |
|---|---|
| 生成 Windows 窗口程序、Linux 程序、静态库或固件应用 | 第 3 节，先确认目标系统和位宽 |
| 用命令行构建已有 Studio 工程，或增加源文件 | 第 4 节，查看 `project.mica3.json` 中的 `presets` |
| 给其他语言提供 DLL 或 SO | 第 5 节，确定导出名称与二进制调用约定 |
| 替换正在运行的代码并保留状态 | 第 6 节介绍同位宽宿主，第 7 节介绍 `.m3d` |
| 找不到产物、构建失败或需要调查警告 | 第 8 节，先区分创建、构建和启动三个步骤 |

## 1. 安装引擎并运行程序

按开发机系统选择 `windows-x64` 或 `linux-x64`。两种版本都能生成 Windows、Linux 和 UEFI 产物。完整复制所选目录后，在能同时看到 `bin`、`modules` 和 `kit.json` 的目录打开终端。Windows 使用 PowerShell，Linux 使用兼容 POSIX 的 Shell。除“把工程放在引擎目录之外”一节外，命令都假定当前目录是可写的引擎根目录。

| 路径 | 内容 |
|---|---|
| `bin/` | Windows 使用 `mica.exe` 和 `mica3_host.dll`，Linux 使用 `mica` 和 `mica3_host.so` |
| `bin/mica3-live32`、`bin/mica3-live64` | Studio 热重载宿主，Windows 文件带 `.exe` 后缀 |
| `bin/mica3dbg32`、`bin/mica3dbg64` | Studio 插桩调试库，Windows 后缀为 `.dll`，Linux 为 `.so` |
| `modules/` | 47 个适用于开发机的编译与分析模块 |
| `kit.json` | 版本、宿主平台、ABI 和引擎文件的 SHA-256 校验值 |
| `templates/studio.json` | Studio 使用的模板信息 |

**升级旧脚本**　从 Native Preview 6 起，命令行入口固定为 Windows 的 `bin/mica.exe` 和 Linux 的 `bin/mica`。更新 CI、编辑器或本地脚本的编译器路径时，去掉主文件名末尾的版本数字 `3`，保留参数。用 `kit.json` 的 `version` 字段判断版本。`project.mica3.json`、宿主库、热重载和调试组件名称保持不变，避免对整个项目批量替换。

请保留工具包 55 个文件的目录结构。此包直接编译 Mica 源码，无需另装 C 编译器、链接器、Python 或 JDK。发行包未包含 C11 兼容后端。系统仍需提供相应运行库，Linux 引擎使用 glibc 和 C++ 运行库。模块和双域包会执行原生代码，请使用可信来源。

**Windows**

```powershell
.\bin\mica.exe catalog --modules modules
.\bin\mica.exe new Hello --template console
.\bin\mica.exe build Hello --preset run --modules modules -o answer.exe --executable
if ($LASTEXITCODE -eq 0) {
    .\answer.exe
    $LASTEXITCODE
}
```

**Linux**

```sh
chmod +x ./bin/mica
./bin/mica catalog --modules modules
./bin/mica new Hello --template console
if ./bin/mica build Hello --preset run --modules modules -o answer --executable; then
    result=0
    ./answer || result=$?
    echo "$result"
fi
```

逐步确认以下结果。如果已经按 README 创建过 `Hello`，跳过 `new` 步骤。

1. `catalog` 返回的 `modules` 数组应含 47 个条目，`rejected` 数组应为空。
2. `new` 创建之前不存在的 `Hello` 目录。`Hello/main.mica` 是入口源码。`Hello/project.mica3.json` 声明使用哪些文件、预设和编译模块。
3. `build` 成功时输出 JSON 并以 **0** 退出。`--preset run` 选择本机 x64 控制台预设，`-o` 指定当前目录中的 `answer.exe` 或 `answer`。Linux 下 `--executable` 给程序添加执行权限。
4. 运行产物。示例没有打印语句，终端显示的 **42** 来自读取进程的退出码。若按 README 改成了 `6 * 8`，结果为 **48**。还原下面的内容并保存，重新执行 `build` 和运行步骤即可恢复为 **42**。

```mica
i32 main() {
    return 6 * 7;
}
```

第 3 节要复用 `Hello/main.mica`，先保留原文件。后续单文件示例保存为引擎根目录下的 UTF-8 文件，再传给 `build`。构建成功会输出 JSON 计划。失败时上次的产物可能仍在原位，请先确认构建成功再运行。

### 把工程放在引擎目录之外

日常开发可以把工具包和自己的代码分别存放。假设完整发行目录名为 `Engine`，旁边有可写的 `Projects`。从 GitHub 克隆后若保留了默认目录名，请把示例路径中的 `Engine` 换成 `Mica-language-engine`。只复制了一个平台时，直接将 `kit` 设为包含 `kit.json` 的目录。在 **Projects** 打开终端，按操作系统运行以下命令。`Calculator` 是新的工程名。以后更新引擎时只需调整工具包路径。

```powershell
$kit = (Resolve-Path '..\Engine\windows-x64').Path
$mica = Join-Path $kit 'bin\mica.exe'
& $mica new Calculator --template console64
& $mica build Calculator --preset run --modules "$kit\modules" -o Calculator\calc.exe
if ($LASTEXITCODE -eq 0) {
    .\Calculator\calc.exe
    $LASTEXITCODE
}
```

```sh
kit=../Engine/linux-x64
"$kit/bin/mica" new Calculator --template console64
if "$kit/bin/mica" build Calculator --preset run --modules "$kit/modules" -o Calculator/calc --executable; then
    result=0
    ./Calculator/calc || result=$?
    echo "$result"
fi
```

此时源码、清单和程序都在 `Projects/Calculator`。在编辑器中打开整个工程目录，保留 UTF-8 编码和 `.mica` 后缀。修改源文件后重复构建与运行即可。若命令含空格路径，请给整个路径加引号。`--modules` 与 `-o` 的相对路径都从终端当前目录算起，清单中 `entry` 与 `sources` 的路径则相对于清单。继续阅读下文前，请回到引擎根目录。

## 2. Mica 编程入门

将以下源码保存为 `text.mica`。辅助函数接收指向可写字节的指针。`A` 指向的字面量保持只读。将局部数组首字节改为星号后，程序返回它的 ASCII 码 42。

```mica
const char* A = "hello";

void mark(char* p) {
    *p = u8'*';
}

i32 main() {
    if (*A != u8'h') { return 1; }
    char buffer[8] = "hello";
    mark(&buffer[0]);
    return i32(buffer[0]);
}
```

```powershell
.\bin\mica.exe build text.mica --modules modules --goal executable@1 -o text.exe --executable
.\text.exe
$LASTEXITCODE
```

```sh
./bin/mica build text.mica --modules modules --goal executable@1 -o text --executable
./text
echo $?
```

| 用途 | 类型与语法 |
|---|---|
| 定宽整数 | `i8`、`i16`、`i32`、`i64` 以及 `u8`、`u16`、`u32`、`u64` |
| 其他标量 | `bool`、`f32`、`f64`。无返回值函数使用 `void` |
| 本机位宽 | `isize`、`usize` 和指针随当前位宽变化。`long`、`wchar_t` 等别名也受目标系统影响 |
| 文本 | `"hello"`、`u8"hello"` 使用字节，`u"字"` 使用 UTF-16，`U"字"` 使用 UTF-32，`L"字"` 使用目标系统的宽字符 |
| 间接访问 | `&value` 取址，`*p` 读写所指的值，`nullptr` 表示空指针。解引用 `void*` 前先取得匹配的有类型指针 |

`const char*` 限制对所指字节的修改。写成 `const char* const` 还能禁止给指针重新赋值。未指定域的全局指针跟随主目标，局部指针跟随所在函数的位宽，`void*` 也遵循此规则。工作进程中的指针只能留在所属地址空间。

### 小数、类型推导和条件

将下面的程序保存为 `scale.mica`。复用上面 `text.mica` 的构建命令，将输入和输出文件的 `text` 换成 `scale`。首次运行应返回 **42**。再将 `10.5f32` 改成 `-1.0f32`，重新构建，程序会从条件分支返回 **1**。

```mica
i32 main() {
    auto sample = 10.5f32;
    const f64 gain = 4.0;
    if (sample < 0.0f32) { return 1; }
    return i32(f64(sample) * gain);
}
```

`auto` 依据局部变量的初值推导类型。这里的 `sample` 是 `f32`，没有后缀的 `4.0` 是 `f64`。混用不同精度前先显式转换，最终的 `i32(...)` 把结果转换成入口要求的整数。`if` 的条件类型为 `bool`。`const` 防止已初始化的 `gain` 被重新赋值。

### 引用与并发访问

`ref` 为原变量创建别名。下例中 `&view` 和 `&counter` 指向同一存储。引用本身不提供线程同步。两种位宽的单域程序都支持原子操作。原子加法返回旧值 40，随后读取得到 42。`relaxed` 保证这次更新的原子性，其他内存写入的跨线程可见性需单独同步。

```mica
extern "mica" i32 atomic_fetch_add_i32_relaxed(i32* cell, i32 delta);
extern "mica" i32 atomic_load_i32_acquire(const i32* cell);

i32 main() {
    i32 counter = 40;
    ref auto view = counter;
    if (atomic_fetch_add_i32_relaxed(&view, 2) != 40) { return 1; }
    return atomic_load_i32_acquire(&counter);
}
```

原子整数按自身大小对齐。例如 Linux x86 结构体内的 `i64` 字段可能只有 4 字节对齐，原子访问仍需 8 字节对齐。操作字节缓冲区时，`memory_read_T`、`memory_write_T` 支持非对齐读写，`memory_move` 允许区域重叠，`memory_fill` 重复填充一个字节。调用方要保证缓冲区有效并传入真实长度。范围越界触发 `E_BOUNDS`，通过空指针进行非零长度访问触发 `E_NULL`。

### 动态数组与切片

切片共享原分配区，使用期间要保证原数组有效。这里 `view[1]` 对应 `data[2]`。单个动态数组的元素数据上限为 256 KiB。

```mica
array Values = i32[];

i32 main() {
    heap Values data = Values{3};
    Values view = data.slice(1, 2);
    view[1] = 42;
    return data[2];
}
```

### 读取命令行参数

保存为 `args.mica`，按 `text.mica` 的方式编译并将产物命名为 `args.exe` 或 `args`。运行 `.\args.exe "*"` 或 `./args "*"` 会得到退出码 42。索引 0 对应程序名。Windows 将 UTF-16 转为 UTF-8，Linux 保留原始字节。长度和偏移按字节计算，长度不含末尾零字节。索引或偏移越界触发 `E_BOUNDS`。这些函数仅用于可执行程序，在共享库和热重载镜像中使用会报告 `E_ARGUMENTS`。

```mica
extern "mica" i32 argument_count();
extern "mica" usize argument_size(i32 index);
extern "mica" u8 argument_byte(i32 index, usize offset);

i32 main() {
    if (argument_count() < 2) { return 0; }
    if (argument_size(1) == 0usize) { return 1; }
    return i32(argument_byte(1, 0usize));
}
```

## 3. 选择目标和跨系统编译

`--goal` 选择输出格式，`-o` 指定文件名。`--bind target@1=mica.target-32` 选择 32 位布局与代码生成。Windows 和 Linux 桌面目标用 `--value target.os@1=windows` 或 `--value target.os@1=linux` 选择平台声明和 ABI 规则。跨系统构建 x86 目标时请同时指定格式、位宽和系统。

| 产物 | x64 目标 | x86 目标，还需绑定 `target@1` |
|---|---|---|
| UEFI 应用 | `native.uefi64@1` | 不支持 |
| Windows EXE | `native.pe64@1` | `native.pe32@1` |
| Windows DLL | `native.dll64@1` | `native.dll32@1` |
| Linux ELF | `native.elf64@1` | `native.elf32@1` |
| Linux SO | `native.so64@1` | `native.so32@1` |
| Mica 对象 | `native.object64@1` | `native.x86@1` |

**Windows → Windows x86 / Linux x64**

```powershell
.\bin\mica.exe build Hello/main.mica --modules modules --goal native.pe32@1 --bind target@1=mica.target-32 -o win32.exe --executable
.\bin\mica.exe build Hello/main.mica --modules modules --goal native.elf64@1 --value target.os@1=linux -o linux64
```

**Linux → Linux x86 / Windows x64**

```sh
./bin/mica build Hello/main.mica --modules modules --goal native.elf32@1 --bind target@1=mica.target-32 -o linux32 --executable
./bin/mica build Hello/main.mica --modules modules --goal native.pe64@1 --value target.os@1=windows -o win64.exe
```

请在对应目标系统上运行交叉编译的文件。复制到 Linux 后如有必要，执行 `chmod +x ./linux64`。在 x64 系统运行 x86 代码需要 Windows WOW64 或 Linux 内核 IA32 执行支持。x86 浮点和 64 位原子加载使用 SSE2，64 位原子更新使用 CMPXCHG8B。

一份源码可以包含 `platform(windows)` 和 `platform(linux)` 声明。系统也会影响 `wchar_t`、`long` 和结构体布局。例如 Windows x86 的 `alignof(i64)` 为 8，Linux x86 为 4。跨系统构建涉及平台差异的源码时，缺少系统设置可能产生 `E_NATIVE_PLATFORM`。输出格式和系统不匹配，例如 ELF 配合 `windows`，会产生 `E_TARGET_OS`。

### 当前系统的构建目标

以下快捷目标用于当前系统。例如生成本机 32 位程序时，传入 `--goal executable@1 --bind executable@1=mica.native-executable32 --bind target@1=mica.target-32`。在默认环境中使用 x64 提供模块。

| `--goal` | x64 提供模块 | x86 提供模块，还需绑定 `target@1` |
|---|---|---|
| `executable@1` | `mica.native-executable` | `mica.native-executable32` |
| `shared@1` | `mica.native-shared` | `mica.native-shared32` |
| `hot.program@1` | `mica.native-hot-program` | `mica.native-hot-program32` |
| `hot.shared@1` | `mica.native-hot-shared` | `mica.native-hot-shared32` |

### 新建带目标的工程

在 `new 目录 --template 模板` 中选择模板。`console` 和 `console64` 默认生成本机 x64 程序，`console32` 创建 x86 工程，三者均使用 `run` 预设。`library32` 和 `library64` 使用 `library`，`static32` 和 `static64` 使用 `static`。双位宽程序选择 `native-dual`，见第 7 节。

`window32` 和 `window64` 的 `window` 预设用于 Windows GUI 程序。以 x64 为例，在 Windows 上执行下列命令。运行示例后会弹出对话框。

~~~powershell
.\bin\mica.exe new Welcome --template window64
.\bin\mica.exe build Welcome --preset window --modules modules -o Welcome.exe
.\Welcome.exe
~~~

模板从 `i32 main()` 调用 `user32.dll` 的 `MessageBoxA`。选择 Windows 子系统只设置可执行文件的启动方式，窗口需要在源码中创建。Linux 下也能用同一模板交叉生成 Windows EXE。跨平台使用预设前要核对系统、目标和位宽。ELF 目标指定 Windows 子系统会报 `E_SUBSYSTEM`。

### 在 Windows 或 Linux 生成 UEFI x64 应用

引擎可运行在 Windows x64 和 Linux x86-64 两类开发机上，生成目标分为 Windows、Linux、UEFI 三类。固件模板 `uefi64` 使用 `firmware` 预设，将目标设为 `native.uefi64@1`，并写入 `target.os@1=uefi`。两端任选一组命令。

**Windows PowerShell**

~~~powershell
.\bin\mica.exe new Firmware --template uefi64
.\bin\mica.exe build Firmware --preset firmware --modules modules -o BOOTX64.EFI
~~~

**Linux**

~~~sh
./bin/mica new Firmware --template uefi64
./bin/mica build Firmware --preset firmware --modules modules -o BOOTX64.EFI
~~~

`BOOTX64.EFI` 是未签名的 x64 UEFI 应用，须在兼容固件中运行。Windows、Linux 不能直接执行它。固件的安全启动策略可能拒绝未签名文件。该模板的范围是固件应用，不包含操作系统内核或完整系统映像。环境要求与使用步骤见 [UEFI 系统应用指南](native-uefi.md)。

### 将静态库链接进调用程序

`static@1` 由 `mica.native-static32` 或 `mica.native-static64` 提供，目标系统决定生成 Windows COFF 静态库或 Linux ELF 静态库。把下面的入口保存到 `use_numbers.mica`。调用方按大小写完全一致的公开名称声明函数，参数和返回类型也必须匹配。

~~~mica
extern "C" i32 Evaluate(i32 value);
i32 main() { return Evaluate(40); }
~~~

**Windows x64**

~~~powershell
.\bin\mica.exe new Numbers --template static64
.\bin\mica.exe build Numbers --preset static --modules modules -o Numbers.lib
.\bin\mica.exe build use_numbers.mica --goal executable@1 --modules modules --input native.library64@1=Numbers.lib -o result.exe
.\result.exe
$LASTEXITCODE
~~~

**Linux x64**

~~~sh
./bin/mica new Numbers --template static64
./bin/mica build Numbers --preset static --modules modules -o Numbers.a
./bin/mica build use_numbers.mica --goal executable@1 --modules modules --input native.library64@1=Numbers.a -o result --executable
./result
echo "$?"
~~~

两个示例的预期退出码均为 42。链接后调用方无需在运行时加载 `Numbers` 库。构建 x86 时使用 `static32` 和 `native.library32@1`，调用方同时绑定 `target@1=mica.target-32` 及 `executable@1=mica.native-executable32`。

请使用本版 Mica 生成的同系统、同位宽静态库，保留对象的 `.mica` 节。静态库适合使用定宽标量的自包含函数。可写全局存储、外部动态导入和依赖运行时分配器的库代码超出本版支持范围。普通第三方归档不保证可用。多个库可重复使用 `--archive` 传入，同一输入种类不可与 `--input` 混用。详见[原生工程与静态库](native-products.md)。

## 4. 多文件工程和预设参数

执行 `.\bin\mica.exe new Pair` 或 `./bin/mica new Pair`。替换模板文件，再添加 `calc.mica`。这里用 `public` 让其他源码模块访问函数。第 5 节的 `export` 则用于对外提供二进制接口。

**Pair/main.mica**

```mica
import calc;
i32 main() { return calc.twice(21); }
```

**Pair/calc.mica**

```mica
module calc;
public i32 twice(i32 n) { return n * 2; }
```

**Pair/project.mica3.json**

```json
{
  "schema": 1,
  "entry": "main.mica",
  "sources": ["calc.mica"],
  "presets": {
    "run": {
      "goals": ["executable@1"],
      "bindings": {"executable@1": "mica.native-executable"},
      "values": {"native.debug@1": "1"}
    },
    "linux32": {
      "goals": ["native.elf32@1"],
      "bindings": {"target@1": "mica.target-32"},
      "extensions": ["mica.strict-widths"],
      "values": {"target.os@1": "linux"}
    }
  }
}
```

```powershell
.\bin\mica.exe build Pair --preset run --modules modules -o pair.exe --executable
.\bin\mica.exe build Pair --preset linux32 --modules modules -o pair32
```

```sh
./bin/mica build Pair --preset run --modules modules -o pair --executable
./bin/mica build Pair --preset linux32 --modules modules -o pair32 --executable
```

- 可以传入清单路径或只包含一份 `*.mica3.json` 的目录。有多个预设时用 `--preset NAME` 选择。`-o FILE` 指定主文件。多目标预设可用 `--goal KIND` 指定主目标，用 `--sidecar KIND=FILE` 另存一个附加目标。
- `sources` 只列附加源文件，路径相对清单，用 `/` 分隔。包含入口共限 256 个源文件，合计 4 MiB。多文件工程自动选用 `mica.units`。
- 工程的成员、绑定和扩展都写在清单中。直接编译 `Pair/main.mica` 时，可附加 `--member Pair/calc.mica --bind syntax@1=mica.units`。默认在使用处检查位宽，增加 `--enable mica.strict-widths` 后也会检查未使用的声明。

### 从命令行构建 Studio 工程和源码符号

CLI 的 `new` 仍沿用第 3 节的模板和预设名。Studio 新建的工程按目标系统生成一组预设。假设已在 Studio 中创建本机控制台工程 `StudioDemo`，并将整个工程目录放在引擎根目录下。以下命令分别生成带源码符号的 x86 程序和 x64 发布程序。按开发机系统选择一组命令。

```powershell
.\bin\mica.exe build StudioDemo --preset Debug-x86 --modules modules --sidecar native.symbols@1=StudioDemo.exe.mdbg.json -o StudioDemo.exe
.\bin\mica.exe build StudioDemo --preset Release-x64 --modules modules -o StudioDemo64.exe
```

```sh
./bin/mica build StudioDemo --preset Debug-x86 --modules modules --sidecar native.symbols@1=StudioDemo.mdbg.json -o StudioDemo --executable
./bin/mica build StudioDemo --preset Release-x64 --modules modules -o StudioDemo64 --executable
```

Studio 预设名由配置和架构组成。只有本机控制台与动态库额外提供带 `-dual` 后缀的组合，例如 `Debug-x86-dual`。该预设生成以 x86 为主域的 `.m3d` 包。UEFI 只支持 x64。`profile` 中的 `kind` 和 `configuration` 供 Studio 显示，实际目标、提供模块和输入由 `goals`、`bindings`、`values` 指定。

- `--sidecar native.symbols@1=FILE` 请求一份源码符号文件。主文件、符号文件和源码请使用不同路径。若预设只有主目标和符号目标，给出 `--sidecar` 即可确定主目标。上述本机控制台 Debug 示例若只要程序，将 `--sidecar ...` 替换为 `--goal executable@1`。这不改变预设中的 `native.debug@1`。
- 第 1 节的 CLI 工程也可在 `build Hello --preset run` 命令中加入 `--sidecar native.symbols@1=answer.mdbg.json`。即使预设只列一个目标，也可以这样请求附加目标。请勿同时显式设置 `native.debug@1=0`，否则会报告 `E_DEBUG`。
- Studio 按主文件完整名追加 `.mdbg.json`，例如 `Hello.exe.mdbg.json`、`Demo.m3d.mdbg.json` 或 `BOOTX64.EFI.mdbg.json`。格式为 `MDBG1` JSON，包含目标系统与位宽，以及语义、类型和控制流信息。`units` 按入口和 `sources` 中的文件顺序记录索引、起始行、行数、字节数和 CRC32。
- Studio 的 Debug 配置默认请求源码符号，普通 x64 程序与动态库还会写入私有符号。Release 默认省略这两项。两种配置未引入不同的优化级别。符号可能包含内部名称，分发时请单独保管。

### 在哪里找生成的文件

Studio 默认在工程目录下按平台、配置和架构分开存放产物。Windows 的 `Debug-x86` 使用 `bin/windows/Debug/x86`，Linux 的 `Release-x64` 使用 `bin/linux/Release/x64`。双位宽组合在末尾再加 `dual`。相同规则下的 `obj` 目录存放中间文件、缓存和生成记录。旧预设没有 `profile.configuration` 时，配置段取预设名。用户在项目属性中修改过路径时，请以 Studio 显示的实际目录为准。

独立 CLI 以 `-o` 和 `--sidecar` 指定的位置为准。请为 CLI 构建另选目录，避免替换 Studio 已登记的文件。Studio 重新生成前会核对归属，手动替换的产物可能触发 `E_OUTPUT`。先保留有用的文件，再移走冲突项或另选目录。分发时检查主产物和所需动态库，`obj` 下的缓存无需随应用交付。

### 本工具包接受的设置

当前工具包的模块登记了以下五个预设 `values` 键。每个值须为非空白 UTF-8 字符串，最多 8,192 字节，不能含控制字符。`"1"` 和 `"0"` 要保留引号。直接编译源文件时使用 `--value KIND=TEXT`。命令行与预设重复提供同一键会报告 `E_INPUT`。

| 键 | 含义 |
|---|---|
| `target.os@1` | `"windows"`、`"linux"` 或 `"uefi"`，用于目标系统语义。另行选择配套的输出目标 |
| `native.imports32@1` | x86 的 C 导入映射，例如 `"abs=msvcrt.dll"` |
| `native.imports64@1` | x64 的 C 导入映射，例如 `"abs=libc.so.6"` |
| `native.subsystem@1` | 控制台默认值为 `"console"`。Windows 窗口程序使用 `"windows"` |
| `native.debug@1` | `"1"` 为普通 x64 程序和库写入本地符号，默认 `"0"` 关闭 |

受支持的 x64 映像在关闭符号时也包含栈展开信息。启用符号后，PE 的 COFF 符号表或 ELF 符号表会包含内部函数名。若需隐藏这些名称，发布时请关闭该设置。此预览版不生成 PDB 或机器指令地址到源码行号的映射。

## 5. 共享库与 C 接口

CLI 的 `library32` 和 `library64` 模板都使用 `library` 预设，默认构建当前系统的库。两者都导出 `Evaluate`，传入 `40` 返回 `42`。内部的 `increment` 不公开。加载库的进程须与库同位宽。需要在同一份交付物中调度两种位宽时，请使用第 7 节的 `.m3d` 包。

```powershell
.\bin\mica.exe new Math32 --template library32
.\bin\mica.exe new Math64 --template library64
.\bin\mica.exe build Math32 --preset library --modules modules -o Math32.dll
.\bin\mica.exe build Math64 --preset library --modules modules -o Math64.dll
```

```sh
./bin/mica new Math32 --template library32
./bin/mica new Math64 --template library64
./bin/mica build Math32 --preset library --modules modules -o libMath32.so
./bin/mica build Math64 --preset library --modules modules -o libMath64.so
```

### 导出接口

将以下文件保存到引擎目录。`export` 指定公开名称，`hidden` 函数只供内部使用。共享库需要至少一个导出，无需 `main`。x86 的公开函数使用 `cdecl`，x64 使用 Win64 或 System V AMD64 调用约定。接口支持标量和同进程指针，不支持 `ref` 参数或按值传递的结构体。

**twice.mica**

```mica
hidden i32 doubleValue(i32 n) { return n * 2; }
export "Twice" i32 work(i32 n) { return doubleValue(n); }
```

```powershell
.\bin\mica.exe build twice.mica --modules modules --goal native.dll64@1 -o twice.dll
.\bin\mica.exe build twice.mica --modules modules --goal native.dll32@1 --bind target@1=mica.target-32 -o twice32.dll
.\bin\mica.exe build twice.mica --modules modules --goal native.so64@1 --value target.os@1=linux -o libtwice.so
```

```sh
./bin/mica build twice.mica --modules modules --goal native.so64@1 -o libtwice.so
./bin/mica build twice.mica --modules modules --goal native.so32@1 --bind target@1=mica.target-32 -o libtwice32.so
./bin/mica build twice.mica --modules modules --goal native.dll64@1 --value target.os@1=windows -o twice.dll
```

### 调用外部库和传递回调

将以下内容保存为 `foreign.mica`。`abs` 由系统 C 运行库提供。`callback` 定义函数指针的签名，`&abs` 和 `&plus` 分别引用外部函数和本地函数。下面四个程序的预期退出码均为 42。

```mica
callback Unary = i32(i32);
extern "C" i32 abs(i32 value);
i32 plus(i32 value) { return value + 2; }

i32 main() {
    Unary magnitude = &abs;
    Unary add = &plus;
    return add(magnitude(-40));
}
```

```powershell
.\bin\mica.exe build foreign.mica --modules modules --goal native.pe32@1 --bind target@1=mica.target-32 --value native.imports32@1=abs=msvcrt.dll -o foreign32.exe --executable
.\bin\mica.exe build foreign.mica --modules modules --goal native.pe64@1 --value native.imports64@1=abs=msvcrt.dll -o foreign64.exe --executable
```

```sh
./bin/mica build foreign.mica --modules modules --goal native.elf32@1 --bind target@1=mica.target-32 --value native.imports32@1=abs=libc.so.6 -o foreign32 --executable
./bin/mica build foreign.mica --modules modules --goal native.elf64@1 --value native.imports64@1=abs=libc.so.6 -o foreign64 --executable
```

- 映射值用逗号分隔，例如 `abs=libc.so.6,sqrt=libm.so.6`。只写库文件名，并在源码中声明每个符号。重复映射、未知符号、路径或与目标系统不匹配的文件名会报 `E_NATIVE_IMPORT`。运行时请提供同位宽的库，参数类型、返回类型和调用约定须与库的实际 ABI 匹配。
- 默认使用 C 调用约定。Windows 可用 `extern "stdcall"` 导入，并用 `callback WinStep = "stdcall" i32(i32);` 声明回调类型。本地目标也要标注 `stdcall`。Windows x86 的 `stdcall` 由被调用方清理参数。Windows x64 使用统一的 Win64 ABI。跨系统生成 Windows 程序时指定 `--value target.os@1=windows`。Linux 目标会拒绝生效的 `stdcall` 声明。
- 函数指针仅在其所属进程及镜像有效期间使用。热重载前先停止回调，等待使用旧地址的线程退出或完成。跨位宽调度请使用第 7 节的定宽值接口。

Linux 程序没有动态导入时为静态 PIE。动态链接的 x86 程序需要 `/lib/ld-linux.so.2`，x64 程序需要 `/lib64/ld-linux-x86-64.so.2`。两者均使用 `$ORIGIN` 查找同目录下的库。

如果希望把导入映射保存在工程中，在 `foreign.mica` 同目录保存以下文件 `foreign.mica3.json`。Linux 下把 `msvcrt.dll` 换成 `libc.so.6`。程序启动时必须能找到映射的库。

```json
{
  "schema": 1,
  "entry": "foreign.mica",
  "presets": {
    "foreign64": {
      "goals": [
        "executable@1"
      ],
      "bindings": {
        "executable@1": "mica.native-executable"
      },
      "values": {
        "native.imports64@1": "abs=msvcrt.dll"
      }
    }
  }
}
```

```powershell
.\bin\mica.exe build foreign.mica3.json --preset foreign64 --modules modules -o mapped.exe --executable
```

```sh
./bin/mica build foreign.mica3.json --preset foreign64 --modules modules -o mapped --executable
```

### 链接 x64 对象和归档

也可以把`twice.mica`构建为 Mica 的 MNO1 对象，再静态链接进下列程序。调用方按区分大小写的导出名声明函数，参数和返回类型须完全匹配。

**client.mica**

```mica
extern "C" i32 Twice(i32 n);
i32 main() { return Twice(21); }
```

```powershell
.\bin\mica.exe build twice.mica --modules modules --goal native.object64@1 --value target.os@1=windows -o twice.mobj
.\bin\mica.exe build client.mica --modules modules --goal native.pe64@1 --value target.os@1=windows --input native.library64@1=twice.mobj -o client.exe --executable
```

```sh
./bin/mica build twice.mica --modules modules --goal native.object64@1 --value target.os@1=linux -o twice.mobj
./bin/mica build client.mica --modules modules --goal native.elf64@1 --value target.os@1=linux --input native.library64@1=twice.mobj -o client --executable
```

**为每个目标系统重新构建全部对象。** `.mobj` 中的平台分支和布局在生成时已确定。显式指定 `target.os@1` 会写入 `TOS1` 系统标记。链接器逐一检查带标记的对象，包括归档成员，未指定目标系统时按宿主系统检查。合并后的对象继承标记，最终生成 PE 或 ELF 时再次检查。系统不匹配会报告 `E_TARGET_OS`。

无标记的旧对象仍可读取，但无法据此判断其原始目标。请分别保存 Windows 和 Linux 对象，避免混链。MNO1 不保证跨系统、跨格式 ABI 兼容。DLL、SO、COFF 和 ELF 文件不能用作 MNO1 输入。

x86 的 M32A、M32B 和 M32C 对象格式分别覆盖独立代码、数据重定位和动态导入。下面保留原有的 x64 MNO1 对象归档示例。需要标准 .lib 或 .a 归档时，参见第 3 节。

`--input native.library64@1=FILE` 接收一个可信 MNO1 对象或一份 MLA1 归档。也可以重复使用 `--archive native.library64@1=FILE` 将 1–256 个独立对象直接合入本次构建。以下示例复用上一节的 `twice.mobj`，加入一个调用 `Twice` 的库，再由程序调用该库的 `Answer`。预期退出码为 42。

**answer.mica**

```mica
extern "C" i32 Twice(i32 n);
export "Answer" i32 value() { return Twice(21); }
```

**app.mica**

```mica
extern "C" i32 Answer();
i32 main() { return Answer(); }
```

```powershell
.\bin\mica.exe build answer.mica --modules modules --goal native.object64@1 --value target.os@1=windows -o answer.mobj
.\bin\mica.exe build app.mica --modules modules --goal native.pe64@1 --value target.os@1=windows --archive native.library64@1=answer.mobj --archive native.library64@1=twice.mobj -o math.exe --executable
```

```sh
./bin/mica build answer.mica --modules modules --goal native.object64@1 --value target.os@1=linux -o answer.mobj
./bin/mica build app.mica --modules modules --goal native.elf64@1 --value target.os@1=linux --archive native.library64@1=answer.mobj --archive native.library64@1=twice.mobj -o math --executable
```

要保存归档用于后续构建，可将已提供的 `native.library64@1` 选为输出目标。第一条命令按顺序封装文件，仍需传入入口源码。第二条命令读取归档，验证对象和符号并完成链接。

```powershell
.\bin\mica.exe build app.mica --modules modules --goal native.library64@1 --archive native.library64@1=answer.mobj --archive native.library64@1=twice.mobj -o math.mla
.\bin\mica.exe build app.mica --modules modules --goal native.pe64@1 --value target.os@1=windows --input native.library64@1=math.mla -o math.exe --executable
```

```sh
./bin/mica build app.mica --modules modules --goal native.library64@1 --archive native.library64@1=answer.mobj --archive native.library64@1=twice.mobj -o math.mla
./bin/mica build app.mica --modules modules --goal native.elf64@1 --value target.os@1=linux --input native.library64@1=math.mla -o math --executable
```

静态链接会合入全部成员。成员可相互递归且顺序不限，每个导入都必须由其他成员唯一提供，不能反向依赖主程序。静态导入的参数与返回值限数值和布尔类型，也允许返回 `void`。库中不能包含持久 `state`，最终入口、导出和持久状态由主文件决定。归档不可嵌套，归档和输出各限 64 MiB，合并后最多 8192 个函数定义。对象格式错误报告 `E_OBJECT`，重复导出、缺少定义和签名不匹配报告 `E_LINK`。

## 6. 单域宿主中的热重载

热重载程序镜像是供同位宽宿主加载的 DLL 或 SO。宿主调用 `mica3_live_main`。按相同源码、系统和位宽分别生成镜像、公开接口与状态描述。生成热重载库时，请使用带 `export` 的源码和第 3 节的 `hot.shared@1` 绑定。下面先构建 x64 镜像，再构建 x86 镜像。加载 x86 镜像需要 32 位宿主进程。

**live.mica**

```mica
state i32 total = 40;
i32 main() { total += 2; return total; }
```

```powershell
.\bin\mica.exe build live.mica --modules modules --goal hot.program@1 --bind hot.program@1=mica.native-hot-program -o live.dll
.\bin\mica.exe build live.mica --modules modules --goal interface@1 -o live.interface.json
.\bin\mica.exe build live.mica --modules modules --goal state@1 -o live.state.json
.\bin\mica.exe build live.mica --modules modules --bind target@1=mica.target-32 --goal hot.program@1 --bind hot.program@1=mica.native-hot-program32 -o live32.dll
.\bin\mica.exe build live.mica --modules modules --bind target@1=mica.target-32 --goal interface@1 -o live32.interface.json
.\bin\mica.exe build live.mica --modules modules --bind target@1=mica.target-32 --goal state@1 -o live32.state.json
```

```sh
./bin/mica build live.mica --modules modules --goal hot.program@1 --bind hot.program@1=mica.native-hot-program -o live.so
./bin/mica build live.mica --modules modules --goal interface@1 -o live.interface.json
./bin/mica build live.mica --modules modules --goal state@1 -o live.state.json
./bin/mica build live.mica --modules modules --bind target@1=mica.target-32 --goal hot.program@1 --bind hot.program@1=mica.native-hot-program32 -o live32.so
./bin/mica build live.mica --modules modules --bind target@1=mica.target-32 --goal interface@1 -o live32.interface.json
./bin/mica build live.mica --modules modules --bind target@1=mica.target-32 --goal state@1 -o live32.state.json
```

镜像提供 `mica3_state_schema`、`mica3_state_read` 和 `mica3_state_write`。兼容宿主可按字段路径、类型和位宽迁移固定宽度整数、布尔值及其定长数组和结构体。裸指针地址不进入快照。类型变化或字段删除需显式迁移。CLI 只生成文件，监听改动、检查接口、切换版本和迁移均由外部宿主管理。

x86 与 x64 热重载均支持固定布局的持久堆。下面的 `view` 和 `total` 指向本代的同一存储。新版本有独立的堆块，只恢复状态值，别名不会多占一个快照字段。普通动态数组和切片的生命期仍限于本次调用。

```mica
state heap i32 total = 40;
state ref i32 view = total;
export i32 advance() {
    view += 2;
    return total;
}
```

## 7. 32 位和 64 位双向调用

CLI 的 `native-dual` 模板提供 `native64` 与 `native32` 两个预设。二者都将清单和两个本机工作进程打包进同一个 `.m3d` 文件。`native64` 让入口按 64 → 32 → 64 调用，`native32` 则按 32 → 64 → 32 调用。`domain(auto)` 取主目标的相反位宽。未标注的函数跟随主目标。`closed` 要求整条调用链留在本域。

固定到指定位宽时使用 `domain(32)` 或 `domain(64)`。如果已经按 README 创建过 `Dual`，请跳过 `new` 步骤。

```powershell
.\bin\mica.exe new Dual --template native-dual
.\bin\mica.exe build Dual --preset native64 --modules modules -o dual64.m3d
.\bin\mica.exe build Dual --preset native32 --modules modules -o dual32.m3d
.\bin\mica.exe run dual64.m3d
.\bin\mica.exe run dual32.m3d --call Evaluate 40
```

```sh
./bin/mica new Dual --template native-dual
./bin/mica build Dual --preset native64 --modules modules -o dual64.m3d
./bin/mica build Dual --preset native32 --modules modules -o dual32.m3d
./bin/mica run dual64.m3d
./bin/mica run dual32.m3d --call Evaluate 40
```

两次运行都应在标准输出的 JSON 中得到 `"result":42` 和 `"crossings":2`。成功时 CLI 退出码为 0。默认调用 `main`，`--call` 按区分大小写的公开别名调用。模板中只有 `Evaluate` 公开，内部指针只在创建它的工作进程内使用。布尔参数写 `true` 或 `false`，浮点参数传有限十进制数。`void` 的 JSON 结果为 `null`。

**只运行可信的本地包。** `run` 使用 CLI、宿主库和包内的工作进程，无需 `--modules`、Python 或编译器。工作进程按需在临时目录启动，运行后清理。包内程序具有当前用户的权限。系统加载器不能将 `.m3d` 当作 DLL 或 SO 加载。每个操作系统需要单独构建包。

### 在一次调用中迁移状态

将 `Dual/main.mica` 替换为以下内容，按下方第一条命令生成 `before.m3d`。然后把 `home+=1` 改为 `home+=2`，把 `away+=2` 改为 `away+=3`，执行第二、三条命令。

```mica
state i32 home=40;
domain(auto) state i32 away=-1;
export i32 step(){home+=1;return increase(home);}
domain(auto) hidden i32 increase(i32 n){away+=2;return n+away;}
```

```powershell
.\bin\mica.exe build Dual --preset native64 --modules modules -o before.m3d
# 在此处修改 Dual/main.mica 中的两处增量并保存。
.\bin\mica.exe build Dual --preset native64 --modules modules -o after.m3d
.\bin\mica.exe run before.m3d --reload after.m3d --call step
```

```sh
./bin/mica build Dual --preset native64 --modules modules -o before.m3d
# 在此处修改 Dual/main.mica 中的两处增量并保存。
./bin/mica build Dual --preset native64 --modules modules -o after.m3d
./bin/mica run before.m3d --reload after.m3d --call step
```

`--reload` 放在 `--call` 前。旧版先返回 `42`，两个域中的状态变为 `41` 和 `1`。新版继承后分别得到 `43` 和 `4`，因此输出包含 `"previous":42`、`"result":47`。这次命令结束后状态也随之结束。

### 常驻双域会话

使用上面的两个包，执行 `.\bin\mica.exe live before.m3d`（Windows）或 `./bin/mica live before.m3d`（Linux）。`live` 无需 Python。启动后先读取第一行响应，确认 `ok` 为 `true`、`generation` 为 `1`。在同一个进程中逐行输入以下请求，每行等待一条响应。输入和输出均为 UTF-8 JSONL。普通请求每行最多 65,536 字节，恢复请求最多 3 MiB，响应行不受此限制。

```jsonl
{"op":"call","name":"step","args":[]}
{"op":"reload","file":"after.m3d","expected":1}
{"op":"call","name":"step","args":[]}
{"op":"rollback","expected":2}
{"op":"call","name":"step","args":[]}
{"op":"status"}
{"op":"close"}
```

| 操作 | `generation` | `result` | `home` | `away` |
|---|---:|---:|---:|---:|
| 首次调用 | 1 | 42 | 41 | 1 |
| 更新后调用 | 2 | 47 | 43 | 4 |
| 回滚后调用 | 3 | 45 | 42 | 3 |

表中最后两列用来解释结果。回滚恢复切换前的代码和快照 `(41, 1)`，原来的 `step` 再加 `(1, 2)`，得到 `42 + 3 = 45`。代号始终递增。`reload` 和 `rollback` 只切换版本，业务函数由下一条 `call` 调用。

- `call` 省略 `name` 时调用 `main`。`args` 是字符串数组，即使是整数也须加引号。对本节开头的 `dual64.m3d` 可发送 `{"op":"call","name":"Evaluate","args":["40"]}`。成功时从 `result` 读取返回值。
- `live` 不自动监听文件。先构建新包，再发送 `reload`。接口兼容且状态迁移成功后才切换。`rollback` 只保留一次回退机会，无历史时报 `E_HISTORY`。两种操作均可用正整数 `expected` 指定当前代号，过期时报 `E_STALE`。
- 每条响应包含 `ok` 和 `generation`。成功时 `stats` 给出本代的 `starts`（按 `"32"` 和 `"64"` 计数）、`calls`、`failures` 和 `crossings`。失败时读取 `error.code`。跨域执行失败后按需重启工作进程，恢复上一次成功快照。普通全局变量会重新初始化，需保留的值请声明为 `state`。

### 双域规则

| 规则 | 说明 |
|---|---|
| 运行环境 | 按需启动相应位宽。上述示例需要 WOW64 或 Linux IA32 执行支持。 |
| 跨域 | 最多 16 个定宽标量参数，支持整数、布尔和浮点。结果也可以是 `void`。 |
| 局部 | 指针、`ref`、本机宽度整数、结构体和数组留在同一域。 |
| 状态 | 快照保存定宽整数和布尔字段，含固定布局的 `state heap`。`state ref` 复用原字段。旧字段须保留路径、位宽和类型，否则报 `E_STATE`。新增字段使用初值。 |
| 接口 | 更改主位宽、入口或导出签名会报 `E_ABI`。 |
| 异常 | 支持跨域 `throw` 与 `catch`，包括嵌套跨域调用期间的传播。未捕获的用户异常报 `E_UNCAUGHT`。 |
| 限制 | 每个进程最多 256 层 Mica 调用，栈预算为 256 KiB。调度器最多处理 64 层嵌套请求。原生双域工作进程不支持外部函数导入、平台回调或间接函数调用。 |

## 8. 检查构建并排查错误

### 按现象定位问题

| 现象 | 先做什么 |
|---|---|
| 终端无法识别 `mica` | 在工具包根目录明确使用 `.\bin\mica.exe` 或 `./bin/mica`。Linux 复制后丢失执行权限时，执行 `chmod +x ./bin/mica`。 |
| CLI 能启动，但加载模块失败 | 从同一版本的同一平台目录 取用 `bin` 和 `modules`。执行第 1 节的 `catalog`，查看 `rejected`。若当前目录是工程目录，给 `--modules` 传入工具包内模块目录的实际路径。 |
| 只看到一段 JSON，找不到窗口 | 查看 `-o` 的文件路径。`build` 只生成文件。控制台程序需直接启动，DLL/SO 需同位宽调用方，`.m3d` 需 `mica run`。 |
| 修改后仍返回上次的结果 | 保存当前文件，核对清单中的 `entry`、`sources` 和预设。先确认 `build` 返回 0，再执行刚刚指定的输出文件。 |
| 控制台示例返回 42，脚本却显示失败 | 42 是示例有意返回的非零状态。先检查编译器本身是否返回 0，再按第 1 节读取示例的退出码。`mica run` 成功时自身返回 0，函数结果在 JSON 的 `result` 中。 |
| 文件存在但系统不能执行 | 核对目标系统、PE/ELF 格式和架构。Linux 还需检查执行权限及动态加载器。修改文件后缀不会改变目标或位宽。 |

### 查看模块计划、类型和导出

`catalog` 列出已加载和被拒绝的模块。`plan` 只解析模块依赖，不编译源码或验证导入映射。`build` 写入指定文件，并将计划输出到标准输出。失败时请查看标准错误中的 JSON 字段 `error.code` 和 `error.message`。

```powershell
.\bin\mica.exe plan --modules modules --goal native.pe64@1
.\bin\mica.exe build Hello/main.mica --modules modules --goal types@1 -o types.json
.\bin\mica.exe build Math64/main.mica --modules modules --goal interface@1 -o exports.json
```

```sh
./bin/mica plan --modules modules --goal native.elf64@1
./bin/mica build Hello/main.mica --modules modules --goal types@1 -o types.json
./bin/mica build Math64/main.mica --modules modules --goal interface@1 -o exports.json
```

最后一条命令使用第 5 节的 `Math64`。`--input KIND=FILE` 从文件读取二进制数据，`--value KIND=TEXT` 传入 UTF-8 文本，`--archive KIND=FILE` 将文件封装成 MLA1。三者仅用于 `build`。同一输入键只有 `--archive` 可以重复。`source@1` 保留给入口源码。

### 检查平台含义与结构体布局

下面的命令对第 1 节的控制台工程同时检查名称和布局。打开生成的两个 JSON 文件查看 `warnings`。原始示例预期均为空。用于已有工程时，选择目标预设，在原本可成功的构建命令中添加一项 `--sidecar` 即可保留工程的多文件和目标设置。每条命令最多接受一项附加输出。

```powershell
.\bin\mica.exe build Hello/main.mica --modules modules --goal layouts@1 -o layouts.json --sidecar platform.names@1=names.json
```

```sh
./bin/mica build Hello/main.mica --modules modules --goal layouts@1 -o layouts.json --sidecar platform.names@1=names.json
```

- `W_LAYOUT_WIDTH` 提示结构体或数组的大小、对齐或字段偏移随位宽变化。结合 `size32`、`size64` 和 `fields` 核对布局。默认关注实际使用的声明。需要检查未使用声明时，可对单文件命令添加 `--enable mica.strict-widths`，工程则用预设的 `extensions`。
- `W_PLATFORM_NAME` 提示同一个名字在不同系统上可能指类型或变量。例如 `T * p;` 可能是指针声明，也可能是乘法。先核对两个系统的意图。需要明确声明指针时可写 `T* p = nullptr;`。若差异是有意设计，在对应的条件变量或函数上加 `allow(platform_name)`，其余位置仍参与检查。

### 按诊断代码排查

| 诊断 | 排查方向 |
|---|---|
| `E_PROJECT_EXISTS` | 换一个新目录，或直接构建已有工程 |
| `E_PROJECT_PATH` | 检查清单与源文件是否存在。使用不重复的工程内相对路径和正斜杠，避开软链接、硬链接和目录联接点 |
| `E_OUTPUT` | 先创建可写的输出父目录，主文件、附加文件和输入各用不同路径。Windows 下关闭仍占用目标文件的进程 |
| `E_PRESET`、`E_GOAL` | 核对指定清单内的预设和目标名称 |
| `E_PROJECT_OPTION` | 工程文件、模块绑定、扩展选择写入清单。独立 CLI 只接受已登记的设置键，非空 `diagnostics` 交给 Studio 工程服务 |
| `E_SUBSYSTEM` | 检查是否误为 Linux 程序选择 Windows 子系统 |
| `E_TARGET_OS` | 核对目标系统、文件格式和链接对象所属系统 |
| `E_NATIVE_PLATFORM` | 交叉编译包含平台相关声明的源码时，显式选择匹配的 `target.os@1` |
| `E_CONST` | 保留只读限定，或改用可写数组 |
| `E_POINTER_DOMAIN` | 指针留在原工作进程中，跨域传递定宽值 |
| `E_NATIVE_DOMAIN`、`E_CLOSED` | 跨域接口使用定宽标量。检查 `closed` 函数的整个调用链是否留在同一域，能否确定每个调用目标 |
| `E_NATIVE_IMPORT` | 核对映射符号、文件名、位宽和声明的 ABI |
| `E_DEBUG` | 检查 `native.debug@1` 的字符串值。若请求 `native.symbols@1`，请移除显式的 `"0"` |
| `E_ABI`、`E_STATE` | 检查主位宽、导出及已有快照字段是否与运行版本兼容 |

如果 CLI 无法加载宿主库或模块，请重新复制对应平台的完整文件夹。x86 程序无法启动时，检查系统的 32 位执行支持以及导入库的位宽。开发机只有在能运行对应系统和 ABI 的情况下才能直接执行交叉编译产物。

## 从已确认的双域状态恢复

新建相同版本的 `mica live` 会话，在首次调用前发送一次 `restore`。请求中的 `expected` 固定为 1，`target`、`schema`、`fields` 取自上次收到的完整状态响应。字段顺序、位宽、类型和字符串值必须保持原样。客户端应自行确认源码和包的版本一致。恢复成功后新会话从第 1 代开始，没有旧调用统计和回滚历史。不要重试中断的调用，以免重复外部操作。

`bin` 中的 `mica3-live32` 和 `mica3-live64` 供 Studio 管理普通动态库会话，Windows 文件带 `.exe` 后缀。Linux 执行 32 位宿主需要 32 位加载器和 libc。只在受信任的项目上使用。
