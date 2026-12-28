# Mica 能玩出什么花样？八个改一行就能看到差异的实验

**Native Preview 6 · Windows / Linux · x86 / x64**　战斗记录编辑器里有两行数据，分别记录红方和蓝方角色的血量。你开始修改红方的记录，保存前又选中了蓝方。哪一行应该改变？下面用独立的小程序模拟编辑器的数据操作，每节都可以单独运行。

| 想看到什么 | 先试 | 关键选择 |
|---|---|---|
| 切换选中行后保存血量修正 | 1 | 开始编辑时绑定字段，或保存时读取当前选中行 |
| 切换血量修正规则，预览计分倍率 | 2、3 | 运行时选择回调，或在局部函数里捕获倍率 |
| 给部分队员加分且不复制整个榜单 | 4 | 谁负责释放，谁只借一段数据 |
| 同一份记录在 x86、x64 占用不同，如何存盘 | 5、6 | 本地布局、固定宽度编号和字节格式 |
| 载入失败，只清理一次，顺序可见 | 7 | 用清理函数记录真实退出顺序 |
| 多个任务各取一段互不重叠的票号 | 8 | 原子领取与普通共享地址 |
| 不停掉计分会话就改规则，或让两种位宽来回调用 | [游戏计分实验](runtime.md) | `state`、回滚、`domain(auto)`、`closed` |

## 三步看见效果

1. 将一个完整的 `mica` 代码块单独保存为 UTF-8 的 `play.mica`。在含 `kit.json` 的平台目录执行命令，Studio 内置工具包在 `kits/core`。也可在 Studio 新建本机控制台项目，关闭双位宽，替换示例入口后按 F5。
2. 编译器成功时返回 0。**程序用退出码展示结果**，控制台没有文字也可以成功。注释 `// exit: 8/16` 表示 x86 得 8，x64 得 16。
3. `// try: A => B => N` 是实验说明。把正文里的 A 换成 B，再编译运行，应得到 N。每次从原版出发，不必修改注释。

**Windows x64 · PowerShell**

```powershell
.\bin\mica.exe build play.mica --modules modules --goal native.pe64@1 --value target.os@1=windows -o play.exe
if ($LASTEXITCODE -eq 0) {
    .\play.exe
    $LASTEXITCODE
}
```

**Linux x64 · Shell**

```sh
if ./bin/mica build play.mica --modules modules --goal native.elf64@1 --value target.os@1=linux -o play --executable; then
    status=0
    ./play || status=$?
    echo "$status"
fi
```

要试 x86，可在 Studio 工具栏切换。命令行将目标改为 Windows 的 `native.pe32@1` 或 Linux 的 `native.elf32@1`，保留目标系统，加上 `--bind target@1=mica.target-32`。运行时需要系统支持该位宽。

## 1. 切换选中行后，保存到哪一行？

表中红方的血量记为 90，蓝方为 60。用 `focus` 表示当前选中行。开始编辑红方时，让 `locked` 引用这一行的血量字段。随后选中蓝方，再保存减去 12 的修正。

```mica
// exit: 78
// try: locked -= 12 => focus->hp -= 12 => 90
struct Unit { i32 hp; }

i32 main() {
    Unit red = Unit{90};
    Unit blue = Unit{60};
    Unit* focus = &red;
    ref auto locked = focus->hp;
    focus = &blue;
    locked -= 12;
    if (&locked != &red.hp) { return 1; }
    return red.hp;
}
```

**原版两行分别是 78 和 60，改后是 90 和 48。** 程序返回红方的记录值。`&locked` 始终等于 `&red.hp`。改用 `focus->hp` 后，保存时会读取当前选中的蓝方行。`ref` 不延长对象寿命。若编辑期间行可能被删除或移到新地址，请保存记录编号，提交前重新查找并确认记录仍在。

## 2. 用回调切换血量修正规则

单独取一条血量为 60 的记录。编辑器允许按输入值或其两倍调减血量。`w.hp` 保存字段地址，`w.strike` 保存所选规则的回调。输入 12，比较两种规则保存的结果。

```mica
// exit: 36
// try: &doubleHit => &normalHit => 48
callback Hit = i32(i32*, i32);
struct Weapon { i32* hp; Hit strike; }

i32 normalHit(i32* p, i32 n) { *p -= n; return *p; }
i32 doubleHit(i32* p, i32 n) { *p -= 2 * n; return *p; }

i32 main() {
    i32 hp = 60;
    Weapon w = Weapon{&hp, &normalHit};
    w.strike = &doubleHit;
    return w.strike(w.hp, 12);
}
```

**剩余血量从 36 变为 48。** `w.strike` 可以在运行时替换，同一行调用读取当下的回调。直接调用适合固定规则。回调适合需要存储或替换的行为，代价是必须管理函数和数据的寿命。原生双域工作进程和 `closed` 调用链不支持这样的间接调用。想跨域切换规则，可以发送定宽的规则编号，让对端直接调用本地函数。

## 3. 计分预览要跟随最新倍率吗？

记录里有基础分 10 和连击分 5。定义计分函数时倍率是 2，预览前把倍率改成 3。

```mica
// exit: 30
// try: award(i32 n) => award[&factor](i32 n) => 45
generic<T> T total(T a, T b) { return a + b; }

i32 main() {
    i32 factor = 2;
    lambda i32 award(i32 n) = n * factor;
    factor = 3;
    return award(total(10, 5));
}
```

**原版 30，改后 45。** `total` 推导两个参数都是 `i32`。局部 Lambda 默认保存定义时的倍率，适合复核原始计分。显式 `[&factor]` 在调用时读取新倍率，适合实时预览。局部 Lambda 不能存进上节的回调字段。

## 4. 只改榜单中间三个人

榜单起始为 `[0, 0, 6, 0, 0]`。把释放责任交给 `board`，再给选中的一段每人加 7 分。

```mica
// exit: 27
// try: slice(1, 3) => slice(2, 2) => 20
array Scores = i32[];

void bonus(Scores team) {
    for (i32 i = 0; i < team.length; i++) { team[i] += 7; }
}

i32 main() {
    heap Scores initial = Scores{5};
    initial[2] = 6;
    heap Scores board = move initial;
    Scores selected = board.slice(1, 3);
    bonus(selected);
    return board[1] + board[2] + board[3];
}
```

**三人合计从 27 变为 20。** 第一段覆盖下标 1、2、3，原榜单变成 `[0, 7, 13, 7, 0]`。换成 `slice(2, 2)` 后只改下标 2、3。第二个参数是数量。`move` 移交所有权后停止使用 `initial`。切片共享底层元素，需要独立历史快照时应另行复制。

## 5. 为什么同一条记录换一台机器就变长？

试着把角色编号和持有者地址一起存进一条记录。分别在 x86 与 x64 构建。

```mica
// exit: 8/16
// try: void* owner => u32 owner => 8
struct Entry { u32 id; void* owner; }

i32 main() {
    return sizeof(Entry);
}
```

**原版 8 / 16 字节，改后都为 8。** x64 上的地址占 8 字节，前面的 `id` 后还需要 4 字节填充。把 `owner` 换成 `u32` 表示由应用维护的编号，需要自己查表。编号必须从业务数据中分配，不能截断地址得到。要存档或发给其他进程，还需约定字节序和版本。

## 6. 用五个字节保存一个事件

一个字节表示事件种类，接着四个字节表示分数。现在分数从偏移 1 开始，直接按字节写入，再读回。

```mica
// exit: 51
// try: 1usize, 50u32 => 1usize, 70u32 => 71
extern "mica" u32 memory_read_u32(const void* p, usize bytes, usize offset);
extern "mica" void memory_write_u32(void* p, usize bytes, usize offset, u32 value);
array Packet = u8[5];

i32 main() {
    Packet data = Packet{};
    data[0] = 1u8;
    memory_write_u32(&data, 5usize, 1usize, 50u32);
    u32 points = memory_read_u32(&data, 5usize, 1usize);
    return i32(data[0]) + i32(points);
}
```

**种类加分数，从 51 变为 71。** `5usize` 是实际容量，`1usize` 是字节偏移。`memory_read_u32` 与 `memory_write_u32` 处理未对齐字节。给错容量会越过编译器能判断的范围。此例采用 x86/x64 的小端顺序，正式协议要约定字节序。

## 7. 载入失败后，谁先清理？

`record` 将每个清理编号追加到十进制轨迹。用数字代替实际资源，只观察释放的顺序和次数。

```mica
// exit: 23
// try: defer record(2) => defer record(5) => 53
state i32 trace;
void record(i32 id) { trace = 10 * trace + id; }

i32 load() {
    defer record(2);
    throw 7, 9;
}

i32 main() {
    try {
        guard i32 token = 3 with record;
        guard i32 active = move token;
        return load();
    } catch (7 reason) {
        if (reason != 9i64) { return 1; }
        return trace;
    }
}
```

**轨迹 23，改后 53。** 内层函数抛出异常前已登记 `defer`。离开内层时先记录 2，随后 `active` 释放并记录 3，最后外层捕获异常。移交后的 `token` 不会重复清理。这里演示异常路径，进程被系统强制终止时不能依赖这套清理机制。

## 8. 同一地址上，一次领走一批票号

下一张票是 100。一次申请 3 张要拿到起始编号，也要让下一批从 103 开始。

```mica
// exit: 103
// try: &alias, 3 => &alias, 5 => 105
extern "mica" i32 atomic_fetch_add_i32_relaxed(i32* cell, i32 delta);
extern "mica" i32 atomic_load_i32_acquire(const i32* cell);

i32 main() {
    i32 next = 100;
    ref auto alias = next;
    i32 start = atomic_fetch_add_i32_relaxed(&alias, 3);
    if (start != 100) { return 1; }
    return atomic_load_i32_acquire(&next);
}
```

**下一批起点从 103 变为 105。** 每次 `fetch_add` 返回修改前的值。原版领取 100 到 102，改后领取 100 到 104。`&alias` 和 `&next` 是同一地址。这个单线程例子只验证读改写语义。实际并发时，所有冲突访问都要参与同步。`relaxed` 适合独立计数，不保证其他字段可见，也不处理计数回绕。多字段要一起变化时，另用锁或相应协议。

## 拼成一个项目，哪些地方要分开？

用第 1 节的方法选定记录行，用第 2 节的回调修正血量。按第 3 节预览分数，确认后写入第 4 节的榜单。按第 5、6 节保存编号和分数。第 7 节处理失败后的释放。只是本地单线程时，用普通计数即可。要并发领取编号时再考虑第 8 节。

在这个基础上做插件时，先决定边界。

| 需求 | 可用路线 | 容易踩的坑 |
|---|---|---|
| 同一个程序分多个源文件 | `module`、`public`、`import`，清单列出 `sources` | `public` 只让其他模块可见 |
| 让第三方程序调用计分函数 | `export "Score"` 公开一个固定签名，内部计算用 `hidden`，查 `interface@1` | DLL/SO 要匹配调用方系统、位宽和调用约定 |
| 既要双位宽又要热更新 | 给每域保留各自的 `state`，用定宽值传递分数，在 `.m3d` 中双向调用 | 不传回调、地址或引用，不按普通 DLL 加载 |
| 想同时面向桌面与 UEFI | 共用纯计算函数，按 `platform` 分开 `main` 和 `efi_main` | UEFI x64 需要兼容固件，桌面窗口和系统库不能直接搬过去 |

前两条的完整示例见[工程、执行域与热重载](targets.md)。接下来可读[游戏计分实验](runtime.md)和[Mica 语言速查](language.md)。上述项目组合是设计练习，各节有独立入口，合并时只留一个 `main`。

## 给 AI 的练习

> 结合第 1、2 节，用单域程序模拟战斗记录编辑器。红方血量记为 90，蓝方为 60。在红方行开始编辑，改选蓝方行，再用回调从原记录减去输入值 12 的两倍。先预测两行的血量，再写一个核对结果的完整程序。解释哪些地址必须保持有效。另说明把计分放到另一位宽时，哪些参数需要改成按值传递。区分实际验证结果和待验证的推断。
