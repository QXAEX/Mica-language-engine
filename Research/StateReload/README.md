# 热重载与状态回滚实验 · State migration and rollback

[Mica Engine](../../README.md) · `3.0.0-native-preview.6` · [A.mica](../../Examples/04-reload/A.mica) · [B.mica](../../Examples/04-reload/B.mica) · [逐次观测数据 / Observations](observations.csv)

**切回同一套规则，为什么下一次得分有时是 50，有时是 45？** 在这组实验中，重新加载 A 把当前状态带入 A，回滚则连同旧规则一起恢复上次切换时保存的状态。两者的代号都从 2 增至 3。可以在下一次计分前直接读出差异。

**Why does returning to the same scoring rules give 50 in one run and 45 in another?** In these trials, reloading A carried the current state into A. Rollback restored A together with the state saved at the preceding switch. Both advanced the generation from 2 to 3. A status request revealed the difference before the next scoring call.

## 实验设计与结果 · Design and results

`step()` 更新主域的 `home`，将新值传给另一位宽的 `increase`。后者更新 `away` 并返回两者之和。两个字段均为 `state i32`，初值为 `(40, −1)`。A 每次分别加 1 和 2，B 分别加 2 和 3。两版的导出签名、字段名、类型和执行域相同。

`step()` updates `home` in the primary domain and passes its new value to `increase` in the opposite width. That function updates `away` and returns the sum. Both fields are `state i32`, initially `(40, −1)`. A adds 1 and 2 respectively. B adds 2 and 3. Both versions use the same export signature, field names, types and domains.

| 组 / Group | 初始包 / Start | 操作顺序 / Actions | 每次调用的返回值 / Call results | 每轮观测数 / Observations per session |
|---|---|---|---|---:|
| AA | A | `step → step` | 42, 45 | 3 |
| B | B | `step` | 44 | 2 |
| ABA | A | `step → load_B → step → load_A → step` | 42, 47, 50 | 6 |
| ABR | A | `step → load_B → step → rollback → step` | 42, 47, 45 | 6 |

对照 ABA 和 ABR 在同一系统、主位宽和重复序号下的观测。两组在 `order=3` 时均为 `(43, 4)`。只改变下一条请求，读取 `order=4` 的状态，再执行最后一次 `step`。

Compare ABA and ABR for the same system, primary width and repeat. At `order=3` both show `(43, 4)`. Change just the next request, read the fields at `order=4`, then call `step` once more.

| 组 / Group | `order=4` | `(home, away)` | `generation` | `can_rollback` | `order=5` |
|---|---|---|---:|---|---|
| ABA | `reload A` | (43, 4) | 3 | True | (43 + 1) + (4 + 2) = **50** |
| ABR | `rollback` | (41, 1) | 3 | False | (41 + 1) + (1 + 2) = **45** |

## 环境与样本 · Environments and sample size

| 虚拟机 / Guest VM | 系统版本 / Build or kernel | 主域预设 / Primary presets | 会话 / Sessions |
|---|---|---|---:|
| Windows 10 x64, WOW64 | 19045 | `native32`, `native64` | 24 |
| Debian 13 x86-64, IA32 | `6.12.107+deb13-amd64` | `native32`, `native64` | 24 |

每台虚拟机独立构建并运行本系统的包。两端分别核对了 `kit.json` 所列 54 个文件的 SHA-256。测试进程的 `PATH` 为空，`CC` 指向不存在的文件。每种系统和主位宽组合重复三轮，每轮四组各启动一个全新会话。全部 12 轮均得到上表结果。

Each guest built and ran its own packages. Both kits passed SHA-256 checks against all 54 files listed in their respective `kit.json` manifests. The test processes ran with an empty `PATH` and `CC` pointing to a missing file. Each OS and primary width combination ran three rounds. Each group started a fresh session in every round. All 12 rounds produced the results above.

- **48** 个独立会话 / fresh sessions = 2 × 2 × 3 × 4
- **204** 次状态观测 / status observations = 12 × (3 + 2 + 6 + 6)
- **108** 次 `step` 调用 / calls to `step` = 12 × (2 + 1 + 3 + 3)

## 复现步骤 · Reproduction

### 1. 生成两个版本 · Build both versions

在每台虚拟机的本地空目录操作。用工具包内 `bin/mica.exe` 或 `bin/mica` 的完整路径代替 `mica`，将 `--modules modules` 中的 `modules` 换成同一工具包的模块目录路径。路径含空格时加引号。每次构建成功退出码为 0。失败时停止并保留错误输出。

Use an empty local directory in each guest. Replace `mica` with the full path to `bin/mica.exe` or `bin/mica` and the directory argument after `--modules` with the path to that kit’s `modules` directory. Quote paths containing spaces. Check for exit code 0 after each build. Stop and retain the error output on failure.

1. 执行 `mica new Probe --template native-dual`，保留生成的工程清单。Run `mica new Probe --template native-dual` once and keep the generated manifest.
2. 把 [A.mica](../../Examples/04-reload/A.mica) 复制为 `Probe/main.mica`，执行以下两条命令。Copy A over `Probe/main.mica` and run both commands.

```text
mica build Probe --preset native32 --modules modules -o A32.m3d
mica build Probe --preset native64 --modules modules -o A64.m3d
```

3. 用 [B.mica](../../Examples/04-reload/B.mica) 替换 `Probe/main.mica`，另存两个 B 包。Replace `Probe/main.mica` with B and build two separate B packages.

```text
mica build Probe --preset native32 --modules modules -o B32.m3d
mica build Probe --preset native64 --modules modules -o B64.m3d
```

### 2. 逐组启动会话 · Start each group separately

以下命令使用 64 位主域。复现 32 位主域时将所有包名中的 `64` 改为 `32`。每组新启动一次 `mica live`，先读取启动响应，再通过同一进程的标准输入逐行发送 UTF-8 JSON。核对每次响应的 `ok` 为真、`target` 与主位宽一致。若失败，记录诊断并停止该轮。

These commands use a 64-bit primary domain. For the 32-bit primary domain replace `64` with `32` in every package filename. Start a new `mica live` process for each group. Read its opening response first, then send one UTF-8 JSON line at a time to that process’s standard input. Check that each response has `ok` set to true and the expected `target` width. Record diagnostics and stop the round on failure.

**AA / B**　AA 执行 `mica live A64.m3d` 后发以下五行。B 执行 `mica live B64.m3d` 后仅发前三行。各自最后发 `{"op":"close"}`。

For AA, start `mica live A64.m3d` and send all five lines. For B, start `mica live B64.m3d` and send only the first three. End each session with `{"op":"close"}`.

```jsonl
{"op":"status"}
{"op":"call","name":"step","args":[]}
{"op":"status"}
{"op":"call","name":"step","args":[]}
{"op":"status"}
```

**ABA / ABR**　两组分别执行 `mica live A64.m3d`，各发下列七行。Start `mica live A64.m3d` separately for each group and send the same seven lines.

```jsonl
{"op":"status"}
{"op":"call","name":"step","args":[]}
{"op":"status"}
{"op":"reload","file":"B64.m3d","expected":1}
{"op":"status"}
{"op":"call","name":"step","args":[]}
{"op":"status"}
```

只发送所属组的一条请求。Send only the request for the current group.

- **ABA**　`{"op":"reload","file":"A64.m3d","expected":2}`
- **ABR**　`{"op":"rollback","expected":2}`

两组各自用以下四行结束。Finish each session with these four lines.

```jsonl
{"op":"status"}
{"op":"call","name":"step","args":[]}
{"op":"status"}
{"op":"close"}
```

### 3. 对照数据 · Compare the observations

[观测表 / CSV](observations.csv) 每行对应一条 `status` 响应。以 `system`、`main_bits`、`group`、`repeat` 区分会话，按 `order` 从 0 排序。`action` 是此前的操作，`open` 对应启动后的第一次观测。`generation` 和 `can_rollback` 分别取自 `generation`、`canRollback`。按 `fields` 中的 `key` 读取 `home` 和 `away`。`result` 只填刚完成的 `step` 返回值，其他行留空。

Each row records one `status` response. Group by `system`, `main_bits`, `group` and `repeat`, then sort by `order` starting at 0. `action` identifies the preceding operation. `open` marks the initial observation. Read `generation` and `can_rollback` from `generation` and `canRollback` respectively. Look up `home` and `away` by `key` in `fields`. Fill `result` from the preceding `step` response only. Leave it blank for all other actions.

## 适用范围 · Limits

同一会话内的连续读数相互关联。结论限于此版本、两个定宽整数字段、兼容更新和给定的串行调用顺序。实验未测量延迟、吞吐量、并发切换、进程崩溃恢复或外部副作用的撤销能力。

Successive observations within a session are related. These results cover this kit version, two fixed-width integer fields, compatible updates and the stated sequential calls. The study did not measure latency, throughput, concurrent switching, crash recovery or reversal of external side effects.
