# 工程、执行域与热重载

适用 Mica Engine 和 Studio `3.0.0-native-preview.6`。下文的 `mica` 表示工具包中的 `.\bin\mica.exe` 或 `./bin/mica`，示例工作目录为工具包根目录。Studio 内置工具包通常是 `kits/core`。请将实际输入和输出改成已授权的路径，只在允许的环境运行可信代码。保留原项目的预设和模块，先确认目标系统、位宽和产物类型。

## 从工程清单追踪到源码

一个目录可直接传给 `build` 的前提是其中只有一份 `*.mica3.json`。否则明确传入清单路径。多文件项目用 UTF-8，成员路径相对清单，使用正斜杠。入口和附加文件合计最多 256 个、4 MiB。下面三个文件组成一个完整示例。

`Pair/project.mica3.json`

```json
{
  "schema": 1,
  "entry": "main.mica",
  "sources": ["calc.mica"],
  "presets": {
    "run": {
      "goals": ["executable@1"],
      "bindings": {"executable@1": "mica.native-executable"}
    },
    "linux32": {
      "goals": ["native.elf32@1"],
      "bindings": {"target@1": "mica.target-32"},
      "values": {"target.os@1": "linux"}
    }
  }
}
```

`Pair/main.mica`

```mica
import calc;
i32 main() { return calc.twice(21); }
```

`Pair/calc.mica`

```mica
module calc;
public i32 twice(i32 n) { return n * 2; }
```

```text
mica build Pair --preset run --modules modules -o pair --executable
mica build Pair --preset linux32 --modules modules -o pair32 --executable
```

第一条生成开发机系统的 x64 控制台程序，Windows 请将输出名改为 `pair.exe`。运行示例成功时退出码为 42。第二条生成 Linux x86 ELF，只有在兼容系统上运行后才能报告实际结果。编译器自身成功退出码为 0。

- `entry` 只写一次。清单模式自动选择 `mica.units`。直接构建上述源码时使用 `mica build Pair/main.mica --member Pair/calc.mica --bind syntax@1=mica.units --goal executable@1 --modules modules -o pair --executable`。
- `goals` 指定输出，`bindings` 选择提供模块，`values` 传入字符串配置，`extensions` 启用扩展。工程模式把模块选择写入清单。原始源码模式才用 `--bind`、`--member` 和 `--enable`。独立 CLI 不接受非空的 Studio `diagnostics`。
- 新建 Studio 本机控制台工程常用 `Debug-x64`、`Release-x86`。检查清单中的真实名称。Debug 同时请求程序和符号时，执行 `mica build Demo --preset Debug-x64 --modules modules --sidecar native.symbols@1=demo.mdbg.json -o demo --executable`。单取程序可将 `--sidecar ...` 换成 `--goal executable@1`。先创建输出父目录，避免与源码、Studio 登记的文件冲突。
- Studio 解决方案中的 `references` 让独立项目按别名导入库接口。`dependsOn` 只安排顺序。引用关系由 Studio 解决，不能仅通过单个项目的 `sources` 或裸 CLI 的 `build` 推断整条工程依赖链。需要连库部署时查看根项目的 `.runtime.zip`。

## 选择系统、位宽和名称

`platform(windows)` 与 `platform(linux)` 选择目标系统上的声明，`domain(...)` 决定执行域。未生效的平台分支仍需通过语法解析。跨系统生成要同时指定文件格式、目标系统和对应位宽，例如 Linux x86 用上面的 `linux32`。仅修改扩展名不会切换 ABI。

以下是故意展示同名歧义的独立文件 `names.mica`。

```mica
struct T { i32 x; i32 y; }
platform(linux) state i32 T = 2;
i32 inspect(i32 p) {
    { T * p; }
    return sizeof(T);
}
i32 main() { return inspect(3); }
```

在 Windows，内层的 `T * p;` 声明指针，`sizeof(T)` 取结构体大小。在 Linux，变量 `T` 参与乘法，`sizeof(T)` 取整数的大小。空格不能决定语义。先核对目标上的名称绑定，通常可重命名条件变量。仅当差异符合设计时，在具体函数上写 `allow(platform_name) i32 inspect(i32 p)` 或在条件变量上写 `platform(linux) allow(platform_name) state i32 T = 2;`。该标注只确认警告，原有绑定不变。

```text
mica build names.mica --modules modules --goal layouts@1 -o layouts.json --sidecar platform.names@1=names.json
```

读取两个 JSON 的 `warnings` 数组。`W_PLATFORM_NAME` 查类型与值的同名使用，`W_LAYOUT_WIDTH` 比较 `size32`、`size64`、对齐和字段偏移。位宽检查通常关注使用点。需要检查未用声明时，给原始源码命令加 `--enable mica.strict-widths` 或在预设中加 `"extensions": ["mica.strict-widths"]`。`E_TARGET_OS` 或 `E_NATIVE_PLATFORM` 首先核对 `target.os@1`、格式和 `target@1`。

## 区分同域调用和双域包

普通程序、DLL 和 SO 按单一目标位宽生成。普通共享库必须由同系统、同位宽且调用约定匹配的进程加载。双域交付物 `.m3d` 在一个文件中包含两个原生工作进程。Mica 运行器在两个进程间分派调用。每个目标系统单独生成包，实际运行示例需要 Windows WOW64 或 Linux IA32 支持。系统加载器不能把包当作普通 DLL 或 SO 打开。

```text
mica new Dual --template native-dual
mica build Dual --preset native64 --modules modules -o dual64.m3d
mica build Dual --preset native32 --modules modules -o dual32.m3d
mica run dual64.m3d --call Evaluate 40
mica run dual32.m3d --call Evaluate 40
```

仅在新目录运行 `new`。未改动的模板示例预期 `result` 为 42，`stats.crossings` 为 2。`native64` 从 64 → 32 → 64 调用，`native32` 从 32 → 64 → 32 调用。Studio 的本机控制台和动态库通过“双位宽”开关选择 `-dual` 预设。切换不会改写现有源码。下面的精简代码展示相同的调用关系。

```mica
i32 main() { return evaluate(40); }
export "Evaluate" i32 evaluate(i32 n) { return increment(n); }
domain(auto) hidden i32 increment(i32 n) {
    i32* local = &n;
    *local += 1;
    return finish(*local);
}
closed hidden i32 finish(i32 n) { return n + 1; }
```

- 未标注函数跟随主位宽。`domain(32)` 和 `domain(64)` 固定执行域。`domain(auto)` 始终取主位宽的另一侧，不能根据每次调用者来推算。上例的 `finish` 在主域运行。
- `closed` 要求从这个函数出发的整条调用链都留在同一域。其他域可以调用 `finish`。把 `evaluate` 标成 `closed` 会违反这个约束。排查 `E_CLOSED` 时逐层追踪内部、外部和间接调用，检查每个可达目标。`closed` 不负责隐藏、加锁或终止递归。
- 跨域最多传 16 个定宽标量参数，使用定宽整数、布尔或浮点数，结果还可以为 `void`。指针、`ref`、`usize`、`isize`、回调、数组、结构体都留在所属域。双域工作进程不支持外部导入、平台回调和间接函数调用。
- 普通全局指针跟随主位宽，函数内指针跟随函数，`void*` 同样适用。上例只传入值，再在对端取得局部地址。`ref auto view = n;` 在原域内共享存储，`&view` 指向原变量，生命周期及并发同步仍由程序负责。遇到 `E_POINTER_DOMAIN` 或 `E_POINTER_WIDTH`，把取址、解引用和资源释放放到拥有该资源的域，跨域传定宽值。把地址转换成整数不会让另一个进程获得有效地址。

## 导出、隐藏和外部函数

源文件里的 `public` 用于其他 Mica 模块。二进制接口使用 `export`，外部名称区分大小写。`hidden` 辅助函数只供内部使用。共享库至少有一个导出，无需 `main`。单域 x86 导出默认使用 cdecl，x64 按 Windows Win64 或 Linux System V AMD64 ABI。边界可用标量和同进程指针，避免 `ref` 参数和按值结构体。

```mica
hidden i32 doubleValue(i32 n) { return n * 2; }
export "Twice" i32 work(i32 n) { return doubleValue(n); }
```

保存为 `twice.mica`。按所需系统选择其一，另用 `interface@1` 查看声明的导出。交付时分别确认平台导出表中有 `Twice` 且没有 `doubleValue`。Debug 私有符号和公开导出表是两个独立检查项。

```text
mica build twice.mica --modules modules --goal native.dll64@1 --value target.os@1=windows -o twice.dll
mica build twice.mica --modules modules --goal native.so64@1 --value target.os@1=linux -o libtwice.so
mica build twice.mica --modules modules --goal interface@1 -o twice.interface.json
```

同域外部调用示例 `foreign.mica` 如下。源码声明与导入映射要一致。选择与系统匹配的一条 x64 命令。

```mica
callback Unary = i32(i32);
extern "C" i32 abs(i32 value);
i32 main() {
    Unary magnitude = &abs;
    return magnitude(-42);
}
```

```text
mica build foreign.mica --modules modules --goal native.pe64@1 --value target.os@1=windows --value native.imports64@1=abs=msvcrt.dll -o foreign.exe
mica build foreign.mica --modules modules --goal native.elf64@1 --value target.os@1=linux --value native.imports64@1=abs=libc.so.6 -o foreign --executable
```

x86 改用对应的 32 位格式、`--bind target@1=mica.target-32` 和 `native.imports32@1`。`E_NATIVE_IMPORT` 需核对符号大小写和库文件名，多个映射用逗号分隔，不传目录。Windows x86 的 stdcall 声明如 `extern "stdcall" i32 MessageBoxA(void* owner, const char* text, const char* title, i32 flags);`。匹配回调的签名和调用约定。卸载或热重载前停止旧回调，等待使用旧地址的工作完成。

## 热重载与快照

同位宽应用或动态库可在 Studio 中保存后按 **Ctrl+Shift+L** 启动会话。使用“保存时更新”或手动更新。对应引擎目标为 `hot.program@1` 或 `hot.shared@1`，需同位宽宿主。单域程序热重载镜像不支持进程参数原语，出现 `E_ARGUMENTS` 时改用普通运行。用 `mica live` 测试双域包时，在同一个进程里逐行收发 UTF-8 JSON。

下面另建 `Counter` 工程，使用 `native-dual` 模板，替换其 `main.mica`。

```mica
state i32 home = 40;
domain(auto) state i32 away = -1;
export i32 step() { home += 1; return increase(home); }
domain(auto) hidden i32 increase(i32 n) { away += 2; return n + away; }
```

先运行 `mica build Counter --preset native64 --modules modules -o before.m3d`。将两个增量分别从 1 和 2 改为 2 和 3，保存后运行 `mica build Counter --preset native64 --modules modules -o after.m3d`。先确认两次构建成功。执行 `mica live before.m3d`，读取启动响应，确认 `ok` 为真且 `generation` 为 1。每发一行都等响应，并根据实际返回的代号填写 `expected`。

```jsonl
{"op":"call","name":"step","args":[]}
{"op":"reload","file":"after.m3d","expected":1}
{"op":"call","name":"step","args":[]}
{"op":"rollback","expected":2}
{"op":"call","name":"step","args":[]}
{"op":"status"}
{"op":"close"}
```

预期三次 `call` 分别得到 42、47、45。回滚恢复切换前的代码和状态 `(41, 1)`，下一次调用得到 `42 + 3`。代号递增到 3。CLI 不监听编辑器保存事件，需先构建候选包。传参使用字符串数组，如 `"args":["40"]`。

- 保持主域、入口和导出签名稳定，遇到 `E_ABI` 先核对这些字段。`state` 快照保存定宽整数和布尔字段，已有路径、位宽和类型需兼容，否则会出现 `E_STATE`。新字段使用初值。固定布局的 `state heap` 可保存值，`state ref` 复用原字段。普通全局变量、裸地址、线程和系统资源不随快照迁移。
- 仅可回滚一次。`E_HISTORY` 表示没有可回退版本，`E_STALE` 表示代号过期。重新请求 `status` 后再决定下一步。更新失败先确认当前版本和状态。中断的调用可能已经写入外部系统，避免自动重放。
- 构建错误看标准错误中的 `error.code` 和位置。报告时分别写明实际执行的系统、目标、退出码或返回值，交叉生成但未运行的产物，以及跳过项。不要用现存文件代替本次生成成功的证据。
