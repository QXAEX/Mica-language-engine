# Mica Engine 示例 · Mica Engine examples

| 源码 · Source | 观察结果 · What to check |
|---|---|
| [01 · main.mica](01-hello/main.mica) | 控制台程序退出码 · Process exit code **42** |
| [02 · twice.mica](02-library/twice.mica) | x64 共享库导出 · x64 library export `Twice` |
| [03 · main.mica](03-dual/main.mica) | `Evaluate(40)` 返回 42，跨域两次 · **42** with **2** crossings |
| [04 · A.mica](04-reload/A.mica) · [B.mica](04-reload/B.mica) | 更新计分规则，再回滚 · Reload and roll back scoring rules **42 → 47 → 45** |

## 准备工作 · Setup

从完整发行包的**根目录**开始，确认能看到 `Examples` 和对应系统的 `windows-x64` 或 `linux-x64`。选择本机命令，创建全新的 `MicaDemo` 目录。若同名目录已存在，请另取一个新名字。后面的示例都在同一终端的这个目录执行，可以任选一个开始。

Start at the **release root** containing `Examples` and the kit for your OS, `windows-x64` or `linux-x64`. Choose your platform below. Use a fresh name if `MicaDemo` already exists. Keep the same terminal open in the new directory and pick any example.

**Windows x64 · PowerShell**

```powershell
$kit = (Resolve-Path '.\windows-x64').Path
$mica = Join-Path $kit 'bin\mica.exe'
New-Item -ItemType Directory -Path MicaDemo -ErrorAction Stop
Set-Location .\MicaDemo
```

**Linux x86-64 · Shell**

```sh
mkdir MicaDemo && cd MicaDemo
kit=../linux-x64
chmod +x "$kit/bin/mica"
```

逐条执行，确认每次 `new` 和 `build` 都返回 **0** 后再继续。只对新工程执行 `new`。运行示例 03 和 04 需要 Windows WOW64 或 Linux 内核的 IA32 支持。

Run one command at a time. Continue only when each `new` or `build` exits with **0**. Use `new` once per fresh project. Examples 03 and 04 require WOW64 on Windows or IA32 support in the Linux kernel.

## 01　读取程序退出码 · Read an exit code

**Windows**

```powershell
& $mica build ..\Examples\01-hello\main.mica --modules "$kit\modules" --goal executable@1 -o answer.exe
if ($LASTEXITCODE -eq 0) {
    .\answer.exe
    $LASTEXITCODE
}
```

**Linux**

```sh
if "$kit/bin/mica" build ../Examples/01-hello/main.mica --modules "$kit/modules" --goal executable@1 -o answer --executable; then
    result=0
    ./answer || result=$?
    echo "$result"
fi
```

`main` 计算 `6 * 7`，不打印文字。终端最后显示的 **42** 来自程序退出码。

`main` calculates `6 * 7` without printing anything. The shell displays the program’s exit code, **42**.

## 02　导出共享库函数 · Export a library function

**Windows**

```powershell
& $mica build ..\Examples\02-library\twice.mica --modules "$kit\modules" --goal native.dll64@1 --value target.os@1=windows -o twice.dll
& $mica build ..\Examples\02-library\twice.mica --modules "$kit\modules" --goal interface@1 -o twice.interface.json
Get-Content -LiteralPath .\twice.interface.json
```

**Linux**

```sh
"$kit/bin/mica" build ../Examples/02-library/twice.mica --modules "$kit/modules" --goal native.so64@1 --value target.os@1=linux -o libtwice.so
"$kit/bin/mica" build ../Examples/02-library/twice.mica --modules "$kit/modules" --goal interface@1 -o twice.interface.json
cat twice.interface.json
```

在 JSON 的 `exports` 中查找区分大小写的 `Twice`。`doubleValue` 只供内部调用。用同系统的 x64 客户端加载 `twice.dll` 或 `libtwice.so` 时，`Twice(21)` 应返回 **42**。

Look for the case-sensitive name `Twice` in the JSON `exports` list. `doubleValue` stays internal. An x64 client on the same OS can load `twice.dll` or `libtwice.so` and call `Twice(21)` for **42**.

## 03　让两种位宽互相调用 · Call across widths and back

保留模板生成的项目清单，用示例替换新工程中的 `main.mica`。两次构建共用这份源码。

Keep the generated manifest and replace the new project’s `main.mica` with the example. Both builds use the same source.

**Windows**

```powershell
& $mica new Dual --template native-dual
Copy-Item -LiteralPath ..\Examples\03-dual\main.mica -Destination .\Dual\main.mica
& $mica build Dual --preset native64 --modules "$kit\modules" -o dual64.m3d
& $mica build Dual --preset native32 --modules "$kit\modules" -o dual32.m3d
& $mica run dual64.m3d --call Evaluate 40
& $mica run dual32.m3d --call Evaluate 40
```

**Linux**

```sh
"$kit/bin/mica" new Dual --template native-dual
cp ../Examples/03-dual/main.mica Dual/main.mica
"$kit/bin/mica" build Dual --preset native64 --modules "$kit/modules" -o dual64.m3d
"$kit/bin/mica" build Dual --preset native32 --modules "$kit/modules" -o dual32.m3d
"$kit/bin/mica" run dual64.m3d --call Evaluate 40
"$kit/bin/mica" run dual32.m3d --call Evaluate 40
```

对照两次 `run` 返回的 JSON。`increment` 在与主位宽相反的进程中执行，再调回主域的 `finish`。两次调用都只传整数值。

Compare the two JSON replies. `increment` runs in the worker of the opposite width and calls `finish` back in the primary worker. Only integer values cross the process boundary.

| 预设 · Preset | 调用顺序 · Call path | `target` | `result` | `stats.crossings` |
|---|---|---:|---:|---:|
| `native64` | 64 → 32 → 64 | 64 | 42 | 2 |
| `native32` | 32 → 64 → 32 | 32 | 42 | 2 |

## 04　保留计分进度并回滚 · Reload and roll back a score

用 `A.mica` 生成 `before.m3d`，再用 `B.mica` 生成 `after.m3d`。B 只把 `home` 和 `away` 的增量从 `(1, 2)` 改为 `(2, 3)`。

Build `before.m3d` from `A.mica` and `after.m3d` from `B.mica`. B changes only the increments for `home` and `away`, from `(1, 2)` to `(2, 3)`.

**Windows**

```powershell
& $mica new Counter --template native-dual
Copy-Item -LiteralPath ..\Examples\04-reload\A.mica -Destination .\Counter\main.mica
& $mica build Counter --preset native64 --modules "$kit\modules" -o before.m3d
Copy-Item -LiteralPath ..\Examples\04-reload\B.mica -Destination .\Counter\main.mica
& $mica build Counter --preset native64 --modules "$kit\modules" -o after.m3d
& $mica live before.m3d
```

**Linux**

```sh
"$kit/bin/mica" new Counter --template native-dual
cp ../Examples/04-reload/A.mica Counter/main.mica
"$kit/bin/mica" build Counter --preset native64 --modules "$kit/modules" -o before.m3d
cp ../Examples/04-reload/B.mica Counter/main.mica
"$kit/bin/mica" build Counter --preset native64 --modules "$kit/modules" -o after.m3d
"$kit/bin/mica" live before.m3d
```

等待 `live` 返回 `ok=true` 和 `generation=1`。在**同一个进程**中逐行输入以下请求。每次等待成功响应，再核对下一条请求里的 `expected` 与当前代号一致。若有出入，先发送 `{"op":"status"}` 查看状态。

Wait for `live` to report `ok=true` and `generation=1`. Enter these requests in the **same process**, one line at a time. Wait for each successful reply and check that the next `expected` matches the current generation. If it differs, send `{"op":"status"}` first.

```jsonl
{"op":"call","name":"step","args":[]}
{"op":"reload","file":"after.m3d","expected":1}
{"op":"call","name":"step","args":[]}
{"op":"rollback","expected":2}
{"op":"call","name":"step","args":[]}
{"op":"status"}
{"op":"close"}
```

| 调用 · Call | `generation` | `home` | `away` | `result` |
|---|---:|---:|---:|---:|
| A · 首次计分 · First score | 1 | 41 | 1 | 42 |
| B · 更新后 · After reload | 2 | 43 | 4 | 47 |
| A · 回滚后 · After rollback | 3 | 42 | 3 | 45 |

回滚恢复 A 和更新前的快照 `(41, 1)`。第三次调用按 A 的规则得到 `(41 + 1) + (1 + 2) = 45`。最后的 `status` 可核对字段值，`close` 结束会话。

Rollback restores A and its snapshot `(41, 1)` from before the reload. The third call follows A’s rules and gives `(41 + 1) + (1 + 2) = 45`. Inspect the final fields with `status` and end the session with `close`.

[状态热重载实验 · State reload study](../Research/StateReload/README.md) · [中文使用手册](../USAGE.zh-CN.md) · [English guide](../USAGE.en.md)
