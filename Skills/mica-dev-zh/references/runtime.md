# 游戏计分实验 · 局中改规则，保留进度

适用于 Mica Native Preview 6。假设你在调一款游戏的连击奖励。每个有效动作调用一次 `step`，返回当前总分。你想在同一局里试一版更高的奖励，再退回原规则，看看分数从哪一步继续。第二个实验用一次加分追踪 32 位和 64 位函数怎样互相调用。

**准备环境**　使用支持 WOW64 的 Windows x64 或支持 IA32 的 Linux x86-64，在允许运行示例的环境中操作。以下命令以工具包根目录为工作目录，用 `mica` 代指 Windows 的 `.\bin\mica.exe` 或 Linux 的 `./bin/mica`。Studio 内置工具包通常在 `kits/core`。若在独立练习目录操作，请把 CLI 和 `--modules modules` 中的模块目录都改为实际路径。

请使用空闲的项目名与输出路径。只对新项目运行 `new`。每次构建先核对退出码为 0，再使用这次的产物。失败时可能仍能看到上次生成的同名文件。

## 实验一　给一局游戏换两次规则

### 1. 把进度和规则分开

运行 `mica new Counter --template native-dual`。保留生成的清单，把 `Counter/main.mica` 的完整内容替换为下列代码。

```mica
state i32 home = 40;
domain(auto) state i32 away = -1;
export i32 step() { home += 1; return increase(home); }
domain(auto) hidden i32 increase(i32 n) { away += 2; return n + away; }
```

`home` 是基础分，`away` 是连击加成，初值 −1 让第一次动作的净加成为 1。`native64` 下，64 位的 `step` 更新基础分，把新分数按值传给 32 位的 `increase`。对端更新自己的加成，返回两者之和。两个 `state` 字段分别保存，启动时总分相当于 39。此包只导出 `step`，调用时要带名字。

1. 生成原规则包，执行 `mica build Counter --preset native64 --modules modules -o before.m3d`。
2. 在原文件里把 `home += 1` 改成 `home += 2`，把 `away += 2` 改成 `away += 3`。保留字段名、初值、执行域和导出签名。
3. 保存后执行 `mica build Counter --preset native64 --modules modules -o after.m3d`。这样可以随时从原包复现实验。CLI 需要显式构建并请求更新，单独保存文件不会更新本局。

### 2. 在同一个会话里走完三次计分

执行 `mica live before.m3d`，等待第一行响应，确认 `ok` 为真且 `generation` 为 1。**保持这个进程打开**。在它的标准输入中逐行发送以下请求，每次等到成功响应再发下一行。`expected` 填上一条响应中的当前代号。若结果不同，先停下来查看 `status`。

```jsonl
{"op":"call","name":"step","args":[]}
{"op":"reload","file":"after.m3d","expected":1}
{"op":"call","name":"step","args":[]}
{"op":"rollback","expected":2}
{"op":"call","name":"step","args":[]}
{"op":"status"}
{"op":"close"}
```

| 操作 | 代号 | `(home, away)` | 响应中的关键值 |
|---|---:|---|---|
| 启动原规则 | 1 | (40, −1) | `canRollback=false` |
| 第一次动作 | 1 | (41, 1) | `result=42` |
| 切换到新规则 | 2 | (41, 1) | `canRollback=true` |
| 第二次动作 | 2 | (43, 4) | `result=47` |
| 回滚 | 3 | (41, 1) | `canRollback=false` |
| 第三次动作 | 3 | (42, 3) | `result=45` |

**为什么回滚后是 45？** 切换时保存了原规则和第一次动作后的状态。回滚一起恢复它们，第二次动作在新规则下增加的分数也随之撤销。第三次动作从 41 和 1 出发，按旧规则计算 `(41 + 1) + (1 + 2) = 45`。回滚也会产生新代号。最后一次 `status` 可按 `fields` 里的 `key` 核对字符串值 `"42"` 与 `"3"`。`close` 结束本局。

### 3. 试一次失败的更新

重新启动原包，先做第一次动作。每次只试一项，在副本上改代码并重新构建候选包。出现 `ok=false` 时先看 `error.code`，用上面的 `status` 请求确认代号和字段仍与预期相符。

| 试法 | 预期现象 | 恢复方法 |
|---|---|---|
| 当前代号为 1，更新请求却填 `expected` 为 2 | `E_STALE` | 读取当前代号，核对操作是否仍有必要 |
| 在候选包里给 `step` 换导出名 | `E_ABI` | 恢复外部名称、参数、结果类型和执行域 |
| 只在候选包中把 `away` 及其所有引用改名 | `E_STATE` | 恢复旧字段路径、类型和位宽 |
| 成功回滚后立即再回滚，使用当前代号 | `E_HISTORY` | 只有一次可用的回滚，重新启动原包可重做实验 |

快照只覆盖受支持的持久状态。普通全局指针、线程和系统资源都需要各自管理。写入排行榜或发放奖励等外部操作不会随快照撤销。若调用中途断线，先核实外部记录，再决定是否重试。

## 实验二　追踪 40 分怎样变成 42 分

这次把一次动作拆成三步，依次是接收分数、加 1、再加 1。先用新工程的默认模板做实验。以下两次构建共用一份源码，分开生成两种主位宽的样本，便于对照。

```text
mica new Dual --template native-dual
mica build Dual --preset native64 --modules modules -o dual64.m3d
mica build Dual --preset native32 --modules modules -o dual32.m3d
mica run dual64.m3d --call Evaluate 40
mica run dual32.m3d --call Evaluate 40
```

看每条 `run` 响应的 `target`、`result` 和 `stats.crossings`。两个包各自都含 x86 与 x64 原生工作进程。实际部署时按主位宽选其中一个，Windows 和 Linux 各自生成对应系统的包。`.m3d` 由 Mica 运行器调度。普通 DLL 或 SO 仍须由同位宽进程加载。

| 预设 | `evaluate(40)` | `increment(40)` | `finish(41)` | 结果 | 跨域次数 |
|---|---|---|---|---:|---:|
| `native64` | 64 位 | 32 位 | 64 位 | 42 | 2 |
| `native32` | 32 位 | 64 位 | 32 位 | 42 | 2 |

下面是同一条调用链的精简写法。可将它存为 `Dual/main.mica` 后重复上面的两条 `build` 和两条 `run`。不要重复 `new`。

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

- `--call Evaluate 40` 按区分大小写的导出名直接调用 `evaluate`。不指定 `--call` 时，本例从 `main` 开始。`hidden` 允许内部调用，尝试从外部调用 `increment` 会得到 `E_EXPORT`。
- `domain(auto)` 始终取主位宽的另一侧。无标注的 `finish` 跟随主位宽，所以 `increment` 又调回主域。两次跨域都来自函数调用，沿原路返回的结果不会再加两次。
- `closed` 约束从 `finish` 出发的整条调用链都留在本域。外域可以调用它。试着在原例的 `evaluate` 声明前加 `closed`，构建应报告 `E_CLOSED`，因为它调用了另一域的 `increment`。恢复原声明再继续。
- `local` 指向当前工作进程中的形参副本 `n`。`*local += 1` 写本地副本，`finish(*local)` 只传 41。局部指针和 `void*` 跟随所在函数，普通全局指针跟随主位宽。同域 `ref` 可共享原变量地址，仍需管理生命周期和并发访问。

### 换一个条件，预测结果

1. 只将 `increment` 的 `domain(auto)` 改成 `domain(32)`，重复两组构建和调用。按调用关系预测，`native64` 跨域两次，`native32` 全部留在 32 位。换成 `domain(64)` 时预测相反。总分仍应为 42。对照 `stats.crossings`，再恢复 `domain(auto)`。
2. 如果把 `finish` 改为接收指针，并同步修改实参和函数体让它读取该指针，跨域会触发 `E_POINTER_DOMAIN`。传地址数值也无法让另一个进程取得原对象。保持指针在本域使用，跨域传计算结果。
3. 跨域接口最多传 16 个定宽标量参数，可用定宽整数、布尔值和浮点数，结果还可为 `void`。指针、`ref`、`usize`、`isize`、数组、结构体与回调保留在本域。频繁加分时可先在本域合计，再跨域传总分，减少进程间往返。

## 交给 AI 的练习

> 在独立练习目录复现两组实验。先预测每次调用后的字段、代号、返回值和跨域次数，再与实际响应逐项对照。另做一次不兼容字段改名，保留失败响应并确认旧版本仍可调用。不要改原项目。写明操作系统、工具包版本、实际运行的预设、仅生成的产物及未验证项。
