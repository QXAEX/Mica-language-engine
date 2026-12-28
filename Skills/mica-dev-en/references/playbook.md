# Eight Mica experiments you can change in one line

**Native Preview 6 · Windows / Linux · x86 / x64**　A battle log editor has two rows showing the recorded health of two characters, Red and Blue. You start editing Red’s record, then select Blue before saving. Which row should change? Each section models an operation on the editor’s data in a separate program you can run on its own.

| What you want to see | Experiment | Decision |
|---|---|---|
| Save a health correction after selecting another row | 1 | Bind the field when editing starts or read the selected row on save |
| Switch correction rules and preview a score multiplier | 2, 3 | Select a callback at runtime or capture a local multiplier |
| Add a bonus to part of a scoreboard without copying the board | 4 | Own the storage or borrow a range |
| Save a record whose in-memory size changes with the target | 5, 6 | Choose a local layout, fixed-width IDs or a byte format |
| Release a resource exactly once after an error | 7 | Observe cleanup order with a trace |
| Reserve distinct ticket ranges for tasks | 8 | Use an atomic operation on a shared address |
| Change scoring rules in a live session or call across widths and back | [Game scoring lab](runtime.md) | `state`, rollback, `domain(auto)` and `closed` |

## See a result in three steps

1. Save one complete `mica` block as UTF-8 `play.mica` in a writable platform folder containing `kit.json`. Studio's kit lives in `kits/core`. Alternatively, create a local console project in Studio, leave dual width off, replace the sample entry and press F5.
2. The compiler exits with 0 on success. **The program returns its result as the exit code**, with no console text. A comment such as `// exit: 8/16` means 8 on x86 and 16 on x64.
3. Read `// try: A => B => N` as a lab instruction. Replace A with B in the program body, rebuild and run. Expect N. Begin each change from the original program and leave the comments alone.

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

For x86, switch architectures in the Studio toolbar. On the CLI, choose `native.pe32@1` for Windows or `native.elf32@1` for Linux. Keep the OS setting and add `--bind target@1=mica.target-32`. The system must support 32-bit execution.

## 1. Which row changes when you save?

The table records 90 health for Red and 60 for Blue. Use `focus` for the selected row. When you start editing Red, bind `locked` to that row’s health field. Then select Blue and save a correction that subtracts 12.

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

**The two rows hold 78 and 60 originally, then 90 and 48 after the code change.** The program returns Red’s recorded value. `&locked` stays equal to `&red.hp`. Using `focus->hp` reads the selected row, Blue, at save time. A `ref` does not extend object lifetime. If a row might be deleted or moved to a new address during editing, keep its ID and look it up again before saving.

## 2. Switch health correction rules with a callback

Take one record with 60 health. The editor can subtract the input value or twice that amount. `w.hp` holds the field address and `w.strike` holds the callback for the selected rule. Enter 12 and compare the two saved values.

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

**Remaining health changes from 36 to 48.** The same call reads whichever callback is currently stored in `w.strike`. A fixed rule can use a direct call. A replaceable callback requires both function and context to stay alive. Native dual-width workers and `closed` call chains do not support this indirect call. Across domains send a fixed-width rule ID and select a direct function in the receiving domain.

## 3. Should a score preview use the latest multiplier?

The record has 10 base points and 5 combo points. Define the scoring function with the multiplier set to 2, then change it to 3 before previewing the score.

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

**The score changes from 30 to 45.** `total` infers `i32` from both arguments. The local lambda captures the multiplier by value at definition time, useful for checking the original score. Explicit `[&factor]` reads the current multiplier at the call, useful for a live preview. A local lambda cannot be stored in the previous callback field.

## 4. Give only the middle three players a bonus

Start with `[0, 0, 6, 0, 0]`. Transfer ownership to `board` and give every player in the selected range 7 extra points.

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

**The sum of the middle three changes from 27 to 20.** The first slice selects indexes 1, 2 and 3. The board becomes `[0, 7, 13, 7, 0]`. With `slice(2, 2)` only indexes 2 and 3 change. The second argument is a count. After `move`, stop using `initial`. A slice shares elements with its owner. Copy the values separately if you need an independent snapshot.

## 5. Why does a record grow when the target changes?

Keep an ID and the owner's address in one record. Build for both x86 and x64.

```mica
// exit: 8/16
// try: void* owner => u32 owner => 8
struct Entry { u32 id; void* owner; }

i32 main() {
    return sizeof(Entry);
}
```

**Originally 8 / 16 bytes, then 8 on both targets.** The x64 address needs eight bytes and four bytes of padding after `id`. Switching `owner` to `u32` means the application must allocate and look up IDs. Never truncate an address to manufacture an ID. For storage or process boundaries also agree on byte order and versioning.

## 6. Store an event in five bytes

One byte holds the event kind and the next four hold its score. Write the score at offset 1 and read it back.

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

**Kind plus score changes from 51 to 71.** `5usize` is the true capacity and `1usize` is a byte offset. `memory_read_u32` and `memory_write_u32` handle unaligned data. They rely on the caller to provide a valid region. Here x86 and x64 use little-endian order. Specify the byte order in a real protocol.

## 7. Who cleans up first when loading fails?

Each call to `record` appends a digit to a trace. The digits stand in for real resources so cleanup order and count are observable.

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

**The trace changes from 23 to 53.** The inner function registers `defer` before throwing. It records 2 on exit. Then `active` releases and records 3 before the handler runs. The moved-from `token` releases nothing. This demonstrates exception handling. Forced process termination offers no such cleanup guarantee.

## 8. Reserve a block of ticket numbers

The next ticket is 100. A batch of three needs the starting index and must leave the next batch at 103.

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

**The next starting number changes from 103 to 105.** `fetch_add` returns the old value. The original reservation spans 100 through 102 and the edit spans 100 through 104. `&alias` and `&next` name the same address. This single-thread example checks read-modify-write semantics. Concurrent callers must synchronize all conflicting accesses. `relaxed` suits an independent counter. It does not publish unrelated fields or handle wraparound. Use a lock or a suitable protocol for coordinated changes to several fields.

## What fits together, and what stays separate?

Select a record as in experiment 1 and use the callback in 2 to correct its health. Preview the score with 3, then confirm it and update the board from 4. Save IDs and scores using a format designed with 5 and 6. Handle failures with 7. A local single thread can use an ordinary counter. Consider 8 when callers need to share a sequence.

Choose the boundary before turning a calculation into a plugin.

| Goal | Approach | Common trap |
|---|---|---|
| Split one project across source files | Use `module`, `public` and `import`. List additional files in `sources` | `public` enables module visibility only |
| Expose scoring to third-party programs | Give `export "Score"` a stable signature, keep helpers `hidden`, inspect `interface@1` | A DLL or SO must match the caller's OS, width and calling convention |
| Mix two widths and update rules live | Keep `state` local to each domain and pass fixed-width scores between workers in a `.m3d` | Keep callbacks, pointers and references local. Use the Mica runner to load the package |
| Target desktops and UEFI | Share a pure calculation and select `main` or `efi_main` with `platform` | x64 UEFI requires compatible firmware. Desktop windows and OS libraries cannot be carried over directly |

See [Projects, execution domains and hot reload](targets.md) for the first two approaches. Continue with the [Game scoring lab](runtime.md), then the [Mica language reference](language.md). Combining the labs is a design exercise. Keep only one `main` per application.

## A challenge for an AI assistant

> Combine 1 and 2 to model a battle log editor in one domain. The records show 90 health for Red and 60 for Blue. Start editing Red’s row, select Blue’s row, then use a callback to subtract twice the input value of 12 from the original record. Predict both health values before writing a runnable program that checks them. Explain which addresses must stay valid. Separately, identify the arguments to pass by value if scoring runs in another width. Distinguish actual test results from predictions.
