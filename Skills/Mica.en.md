# Develop applications in Mica

These commands target Mica Engine `3.0.0-native-preview.6`. Preserve an existing project's kit, presets and targets. If the version differs, consult the installed `USAGE.en.md` and the project's manifest.

## Start with the effect the developer wants

- For project ideas and feature combinations, use eight one-line experiments. Pick one observable result, name the data owner and predict the outcome before and after the edit. Include a change the developer can try.
- For live updates or round trips between widths, use the scoring labs. Distinguish direct in-process callbacks, fixed-width messages between processes and persistent state. Show a call trace or a state table. Label combinations that have yet to run together.
- For a plugin, distinguish a module within a project, a same-width shared library and a Mica dual-width package. Explain how that choice affects deployment. When the request is open, start with a concrete question. A battle log editor shows two characters’ recorded health values. If the user selects another row during an edit, which row should change on save?

## Choose a reference before writing code

- For `.mica` changes or reviews, consult the relevant section of the language reference and complete examples. Check the exact Mica syntax even when it resembles C++. Avoid assuming standard libraries, preprocessing, generic constraints or platform APIs.
- For manifests, modules, platform declarations, widths, exports, external calls or state migration, use projects and execution domains. Keep multi-file examples in separate files. Treat independent examples as separate programs.
- Identify raw source, a manifest project or a Studio solution first. Rely on diagnostics from the actual compiler version. If it is unavailable, identify unverified constructs and give the commands to check them. In the single-file edition look for the corresponding sections below.

## Identify the project and kit

- Find `*.mica3.json` and read `entry`, `sources` and the relevant `presets`. Paths are relative to the manifest. Use forward slashes and list only additional UTF-8 files in `sources`. Pass the manifest explicitly if its directory contains several.
- Locate `kit.json` and `modules` in the Engine root or the kit selected by Studio. Match the kit platform to the development machine. The native distribution compiles Mica projects without separate Clang, linker or JDK installations.
- Starting with Native Preview 6 the stable compiler paths are `bin/mica.exe` on Windows and `bin/mica` on Linux. When migrating older scripts, update only the CLI path. Preserve `.mica3.json`, `mica3_host`, live hosts, debugging components and protocol names. Read `version` from `kit.json` to identify the release.
- Below, `mica` denotes the located CLI and paths assume the kit root as the working directory. Adjust the CLI, `--modules`, project and output paths together when working elsewhere. Check `catalog --modules modules` for loaded modules and `rejected` entries. Modules execute native code, so use a trusted kit.

## Choose the build by input

Run `new` only for a new project. These commands respectively create a console project, build a manifest preset and build an individual source file. Choose the form appropriate to the task. On Windows, name the output `answer.exe`.

```text
mica new Hello --template console64
mica build Hello --preset run --modules modules -o answer --executable
mica build Hello/main.mica --modules modules --goal executable@1 -o answer --executable
```

- Keep project `goals`, `bindings`, `values` and `extensions` in the preset. Use `--bind`, `--enable` and `--member` for raw source builds. For cross-file calls declare `module calc;` and `public` members in the additional file, write `import calc;` at the entry and call a member such as `calc.twice(21)`.
- Pair CLI templates with the correct preset. Use `run` for `console32` or `console64`, `window` for `window32` or `window64`, `library` for `library32` or `library64`, `static` for `static32` or `static64`, `firmware` for `uefi64` and `native32` or `native64` for `native-dual`.
- Studio presets typically include `Debug-x64` and `Release-x86`, with a `-dual` suffix for dual width. Check actual names in the manifest. If Debug lists a primary goal and `native.symbols@1`, add `--sidecar native.symbols@1=answer.mdbg.json` to save symbols or select the preset's primary goal with `--goal`. The CLI publishes to `-o`. Create output parents first and avoid replacing Studio-managed files.
- When cross-compiling, check OS, format and width together. For a raw Linux x86 application use `--goal native.elf32@1 --value target.os@1=linux --bind target@1=mica.target-32`. For Windows x86 use `--goal native.pe32@1 --value target.os@1=windows --bind target@1=mica.target-32`. For Windows x64 use `--goal native.pe64@1 --value target.os@1=windows`. Changing a filename extension leaves the target unchanged.

## Apply Mica language rules

- A console entry can be `i32 main() { return 6 * 7; }`. Conditions require `bool`. Convert explicitly when mixing precisions, for example `f64(sample) * 4.0`. Local `auto` infers from the initializer. Use `void` for no result. A `void*` needs a matching typed view before dereference.
- `const char* A = "hello";` protects the pointed-to bytes. `const char* const` also fixes the pointer. Use `char buf[8] = "hello";` for mutable text. `ref auto view = value;` aliases the original storage and depends on its lifetime. Synchronize concurrent access separately.
- An ordinary DLL or SO must match the caller's OS, width and calling convention. `export "Evaluate" i32 evaluate(i32 x) { return x + 2; }` gives the external API a case-sensitive name. Keep helpers `hidden`. Use `public` for visibility across Mica source modules and `export` for the external ABI.
- Dual-width builds produce `.m3d` packages. Unmarked functions and ordinary global pointers follow the primary width. Local pointers follow their function. `domain(32)` and `domain(64)` specify a fixed width, `domain(auto)` selects the opposite of the primary width, and `closed` keeps the entire call chain in its own domain. Pass only fixed-width integers, Booleans or floats between processes. Results can also be `void`. Keep pointers, `ref`, `usize`, `isize`, arrays and records local.

## Diagnose and verify

- `plan` resolves module dependencies only. On an actual `build` failure inspect `error.code`, `error.message` and available locations on stderr. Address the first failure before running anything. A previous product can survive a failed build.
- For raw source, use `--goal layouts@1 -o layouts.json --sidecar platform.names@1=names.json` and inspect both `warnings` arrays. For `W_LAYOUT_WIDTH` compare layouts and offsets. For `W_PLATFORM_NAME` check whether a shared name denotes a type on one system and a value elsewhere. Mark the specific function or conditional variable with `allow(platform_name)` only when the difference is intentional. Width checks normally focus on use sites. Enable `mica.strict-widths` for unused declarations when needed.
- A successful compiler invocation exits with 0. Read the console starter's exit code of 42 using PowerShell's `$LASTEXITCODE` or the shell's `$?`. For the dual-width starter use `mica run dual.m3d --call Evaluate 40` and verify JSON `result` equals 42 with `stats.crossings` equal to 2. Run trusted programs on compatible targets. Distinguish actual execution, cross-compilation alone and unverified targets in your report.
- Use the `mica live FILE` JSON Lines protocol for dual-width reloads. Read `generation` first. Preserve the primary width, exported signatures and existing `state` field paths, types and widths. Build a separate candidate, send `reload` with the current generation and check the reply before calling again. One rollback is available and advances the generation. Check state after an interruption to avoid repeating side effects. See section 7 of the installed guide for the messages.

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
| Change scoring rules in a live session or call across widths and back | Game scoring lab | `state`, rollback, `domain(auto)` and `closed` |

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

See Projects, execution domains and hot reload for the first two approaches. Continue with the Game scoring lab, then the Mica language reference. Combining the labs is a design exercise. Keep only one `main` per application.

## A challenge for an AI assistant

> Combine 1 and 2 to model a battle log editor in one domain. The records show 90 health for Red and 60 for Blue. Start editing Red’s row, select Blue’s row, then use a callback to subtract twice the input value of 12 from the original record. Predict both health values before writing a runnable program that checks them. Explain which addresses must stay valid. Separately, identify the arguments to pass by value if scoring runs in another width. Distinguish actual test results from predictions.

# Game scoring lab · Change the rules in the middle of a round

For Mica Native Preview 6. Imagine tuning a combo bonus. Every successful move calls `step` once and returns the current score. Try a more generous bonus during a round, then return to the old rules and see exactly where play resumes. In the second experiment, follow a single scoring operation as 32-bit and 64-bit functions call each other.

**Before you start**　Use an approved environment with Windows x64 and WOW64 or Linux x86-64 and IA32 support. Commands assume the kit root as the working directory. Replace `mica` with `.\bin\mica.exe` on Windows or `./bin/mica` on Linux. The kit bundled with Studio normally lives in `kits/core`. If you prefer a separate practice directory, adjust both the CLI path and the directory in `--modules modules`.

Choose unused project names and output paths. Run `new` only when creating a project. Check for compiler exit code 0 before using each product. An older file can survive a failed build.

## Experiment 1 · Switch rules twice in one round

### 1. Separate progress from the scoring rules

Run `mica new Counter --template native-dual`. Keep the generated manifest and replace the entire contents of `Counter/main.mica` with the following code.

```mica
state i32 home = 40;
domain(auto) state i32 away = -1;
export i32 step() { home += 1; return increase(home); }
domain(auto) hidden i32 increase(i32 n) { away += 2; return n + away; }
```

`home` holds the base score. `away` holds the combo bonus, initially −1 so the first move has a net bonus of 1. Under `native64`, the 64-bit `step` updates the base score and passes its new value to the 32-bit `increase`. That function updates its own bonus and returns the sum. The two `state` fields live in separate domains. Their starting values add up to 39. This package exports only `step`, which you call by name.

1. Build the original rules with `mica build Counter --preset native64 --modules modules -o before.m3d`.
2. In the same file change `home += 1` to `home += 2` and `away += 2` to `away += 3`. Keep the field names, initial values, domains and export signature intact.
3. Save and run `mica build Counter --preset native64 --modules modules -o after.m3d`. This leaves the original package available for another trial. The CLI needs an explicit build and reload request. Saving the source alone leaves the running game unchanged.

### 2. Score three moves in one session

Run `mica live before.m3d`. Wait for the first response to report `ok` as true and `generation` as 1. **Keep this process open.** Send the following lines to its standard input one at a time, waiting for a successful reply to each. Use the last reply’s current generation for `expected`. If you see a discrepancy, pause and request `status`.

```jsonl
{"op":"call","name":"step","args":[]}
{"op":"reload","file":"after.m3d","expected":1}
{"op":"call","name":"step","args":[]}
{"op":"rollback","expected":2}
{"op":"call","name":"step","args":[]}
{"op":"status"}
{"op":"close"}
```

| Action | Generation | `(home, away)` | Key response field |
|---|---:|---|---|
| Start the original rules | 1 | (40, −1) | `canRollback=false` |
| First move | 1 | (41, 1) | `result=42` |
| Load the new rules | 2 | (41, 1) | `canRollback=true` |
| Second move | 2 | (43, 4) | `result=47` |
| Roll back | 3 | (41, 1) | `canRollback=false` |
| Third move | 3 | (42, 3) | `result=45` |

**Why 45 after rollback?** At the switch the session retained the old rules and the state after the first move. Rollback restores both, undoing the points earned under the new rules. The third move starts from 41 and 1 and applies the old increments, giving `(41 + 1) + (1 + 2) = 45`. Rollback also advances the generation. In the final `status` response, look up each `key` in `fields` to check the string values `"42"` and `"3"`. The `close` request ends the round.

### 3. Try a failed update

Start the original package again and make the first move. Try one change at a time. For source edits, build a separate candidate from a copy. When `ok=false`, read `error.code` and use the `status` request above to confirm the active generation and fields.

| Change | Expected response | Recovery |
|---|---|---|
| At generation 1 send a reload with `expected` set to 2 | `E_STALE` | Read the current generation and check whether the action is still needed |
| Give `step` a different export name in the candidate | `E_ABI` | Restore the public name, parameters, result type and domain |
| Rename `away` and all its uses in the candidate only | `E_STATE` | Restore the previous field path, type and width |
| Immediately after rollback, request another rollback with the current generation | `E_HISTORY` | Only one rollback is available. Start the original package again to repeat the experiment |

Snapshots cover supported persistent state. Manage ordinary global pointers, threads and OS resources separately. A rollback cannot undo an external leaderboard entry or an award already issued. If a call loses its connection, check external records before deciding whether to retry.

## Experiment 2 · Follow 40 points on the way to 42

Split one move into three steps. Accept the score, add 1 and add 1 again. Start with the generated template. Both builds use the same source. Producing one sample per primary width makes it easy to compare the routes.

```text
mica new Dual --template native-dual
mica build Dual --preset native64 --modules modules -o dual64.m3d
mica build Dual --preset native32 --modules modules -o dual32.m3d
mica run dual64.m3d --call Evaluate 40
mica run dual32.m3d --call Evaluate 40
```

Inspect `target`, `result` and `stats.crossings` in each `run` response. Each package contains native x86 and x64 workers. For deployment choose one primary width and produce a package for each target OS. The Mica runner dispatches calls in a `.m3d` package. An ordinary DLL or SO still requires a matching process width.

| Preset | `evaluate(40)` | `increment(40)` | `finish(41)` | Result | Crossings |
|---|---|---|---|---:|---:|
| `native64` | 64-bit | 32-bit | 64-bit | 42 | 2 |
| `native32` | 32-bit | 64-bit | 32-bit | 42 | 2 |

Here is a shorter version of the same call chain. Save it as `Dual/main.mica` and repeat both `build` and both `run` commands. Skip `new` this time.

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

- `--call Evaluate 40` calls `evaluate` directly by its case-sensitive export name. Omitting `--call` starts this example at `main`. A `hidden` helper remains callable internally. Calling `increment` from the outside produces `E_EXPORT`.
- `domain(auto)` always selects the opposite of the primary width. Unmarked `finish` follows the primary width, so `increment` calls back into the primary domain. The two crossings count function calls. Returning the results along that path adds no further crossings.
- `closed` keeps the entire call chain starting at `finish` in its own domain. Another domain can call it. Try adding `closed` before the original `evaluate` declaration. The build should report `E_CLOSED` because it calls `increment` across the boundary. Revert this edit before continuing.
- `local` points to this worker’s local copy of parameter `n`. The statement `*local += 1` updates that copy. The call `finish(*local)` sends only 41. Local pointers, including `void*`, follow their function’s width. Ordinary global pointers follow the primary width. In one domain a `ref` can alias the original storage. Manage lifetime and concurrent access explicitly.

### Change one condition and predict the result

1. Change only `increment` from `domain(auto)` to `domain(32)`. Repeat both builds and calls. Predict two crossings for `native64` and an entirely 32-bit call chain for `native32`. Switching to `domain(64)` should reverse the counts. Both scores should stay at 42. Compare with `stats.crossings`, then restore `domain(auto)`.
2. If you change `finish` to take a pointer, pass the pointer and update the body to read through it, expect `E_POINTER_DOMAIN` at the cross-domain call. Sending the numerical address cannot give another process access to the original object. Use the pointer locally and pass the computed value.
3. Cross-domain calls accept at most 16 fixed-width scalar arguments. Use fixed-width integers, Booleans and floats. A result may also be `void`. Keep pointers, `ref`, `usize`, `isize`, arrays, records and callbacks local. For frequent scoring events, consider adding points locally and sending the total to reduce round trips.

## A task for an AI assistant

> Reproduce both experiments in a separate practice directory. Predict fields, generations, results and crossings for each call, then compare them with the actual replies. Try an incompatible field rename, keep the rejection response and confirm that the previous version remains callable. Keep the original project intact. Report the OS, kit version, presets actually run, cross-compiled products and any checks left unverified.

# Mica language reference

For Mica Engine **3.0.0-native-preview.6**. The examples target ordinary single-width console applications and assume built-in operators and type names. Check existing aliases or extensions before changing a project. Each `mica` block is a complete, separate source file with expected exit code **42**. Compile them individually to avoid duplicate entry points.

| Task | Sections |
|---|---|
| Start from an empty file, work with decimals and text | 1–3 |
| Initialize variables, resolve names, order operations and control execution | 4–5 |
| Define functions, pass arguments, find an original address and distinguish pointers from multiplication | 6–8 |
| Represent records, fixed storage, dynamic memory and shared views | 9–11 |
| Handle exceptions, clean up resources and transfer ownership | 12 |
| Reuse code, capture local values, call functions indirectly and update shared integers | 13–15 |
| Interpret diagnostics and check sources | 16–17 |

## 1. Write a program

Save this as UTF-8 `sample.mica`. A console application starts at `i32 main()` with no parameters. `return` supplies the process exit code. The example uses `ref` to change the caller's variable and prints nothing.

```mica
void add(ref i32 total, i32 delta) {
    total += delta;
}

i32 main() {
    i32 n = 40;
    add(n, 2);
    return n;
}
```

In a target environment where builds and execution are permitted, run the appropriate command from the Engine root. Choose a writable output location without a conflicting file. Verify that the compiler exited with 0 before launching the program. The nonzero value 42 is the expected application result in this guide.

```powershell
.\bin\mica.exe build sample.mica --modules modules --goal executable@1 -o sample.exe
if ($LASTEXITCODE -eq 0) {
    .\sample.exe
    $LASTEXITCODE
}
```

```sh
if ./bin/mica build sample.mica --modules modules --goal executable@1 -o sample --executable; then
    result=0
    ./sample || result=$?
    echo "$result"
fi
```

- Names are case-sensitive. Use an ASCII letter or `_` first, followed by letters, underscores or digits, up to 128 bytes. Use `//` and `/* ... */` for comments. Terminate declarations, assignments, returns and call statements with semicolons. Enclose conditional and loop bodies in braces.
- Organize code as functions. Common top-level declarations include functions, named aggregates, `using`, `constexpr`, `enum`, callback types, global pointers and `state`. Place ordinary local variables inside functions. Avoid assuming C++ headers, preprocessor macros, classes, `T&` reference syntax or standard library functions are available.
- All source files undergo syntax checks. `plan` resolves module dependencies only. For semantic inspection, change the goal and output in the build command to `--goal types@1 -o types.json` and omit `--executable`. Build the intended product to check all backend constraints.

## 2. Types, literals and conversions

| Canonical type | Bytes | Aliases and usage |
|---|---:|---|
| `i8`, `u8` | 1 | `sbyte` and `int8_t` map to `i8`. `char`, `char8`, `char8_t`, `byte` and `uint8_t` map to `u8` |
| `i16`, `u16` | 2 | `short` and `int16_t` map to `i16`. `ushort`, `uint16_t`, `char16` and `char16_t` map to `u16` |
| `i32`, `u32` | 4 | `int` and `int32_t` map to `i32`. `uint`, `uint32_t`, `char32` and `char32_t` map to `u32` |
| `i64`, `u64` | 8 | `int64_t`, `uint64_t` |
| `f32`, `f64` | 4, 8 | `float` and `double`, IEEE 754 single and double precision |
| `bool` | 4 | `true` and `false`, represented by 1 and 0 |
| `isize`, `usize` | 4 or 8 | `intptr_t` and `ptrdiff_t` map to `isize`. `uintptr_t` and `size_t` map to `usize` |
| `T*`, `void*` | 4 or 8 | Addresses in the active execution domain. `ptr` means `void*`. `ptr32` and `ptr64` are opaque 4-byte and 8-byte pointers respectively |
| `void` | None | Function without a result. Declaring a `void` object or querying `sizeof(void)` is invalid |

On Windows, `long` and `ulong` are 32-bit integers. On Linux they correspond to `isize` and `usize`. `wchar` and `wchar_t` correspond to `u16` on Windows and `i32` on Linux. Use explicit fixed-width types and byte order for portable file formats. `usize` and `u64` remain distinct even when both occupy eight bytes.

- Integers default to `i32`. Examples include `42`, `-128i8`, `0x2Au16`, `0b101010u32`, `42i64` and `42usize`. Leading zeros still indicate decimal. Attach the suffix directly to the number. Literals must fit their type. `i8(0xffu8)` explicitly interprets the byte as −1.
- Floating-point literals default to `f64`. Write `10.5`, `1.05e1f32` or `42f64`. A decimal point requires digits on both sides. `f32` has 24 bits of precision, `f64` has 53. Widen before arithmetic to reduce intermediate rounding. Floating-point division by zero follows IEEE 754.
- Assignments, arithmetic, comparisons, arguments and results generally require matching types. Convert explicitly by wrapping the expression in its target type, such as `i32(n)`, `f64(x)` or `bool(n)`. Narrowing integers keeps low bits. Floating-point to integer conversion truncates toward zero, clamps out-of-range values and maps NaN to 0. Only numeric zero converts to false.

```mica
i32 main() {
    auto sample = 1.05e1f32;
    const f64 gain = 4.0;
    if (sample < 0.0f32) { return 1; }
    return i32(f64(sample) * gain);
}
```

`sample` is an `f32` holding 10.5. Expand it to `f64` before multiplying by 4, then convert 42.0 to `i32`.

## 3. Characters, strings and writable copies

```mica
const char* A = "hello";

void mark(char* p) {
    *p = u8'*';
}

i32 main() {
    char buffer[8] = "hello";
    mark(&buffer[0]);
    if (*A != u8'h' || buffer[5] != 0u8) { return 1; }
    return i32(buffer[0]);
}
```

`A` points to read-only bytes in the loaded image. `buffer` owns eight bytes containing five letters, a terminator and two additional zero bytes. `mark` changes the copy. The ASCII value of `*` is 42. To also prevent rebinding `A`, write `const char* const A = "hello";`.

| Literal | Code units and result |
|---|---|
| `'A'`, `'字'`, `'\u{1F642}'` | One Unicode scalar, `u32` by default |
| `u8'A'`, `'A'u8` | Both equal `65u8`. The prefix requires one UTF-8 code unit. The suffix accepts scalar values from 0 to 255 |
| `"字"`, `u8"字"` | UTF-8, `const char*`, `sizeof("字")` is 4 |
| `u"🙂"` | UTF-16, `const char16*`, 6 bytes including a surrogate pair and terminator |
| `U"🙂"` | UTF-32, `const char32*`, 8 bytes including the terminator |
| `L"🙂"` | Native wide text, `const wchar_t*`, 6 bytes on Windows and 8 on Linux |

`sizeof("hello")` is 6. `sizeof(A)` gives the pointer size. `""` points to a zero code unit. `nullptr` is a null address. `"A\0B"` occupies four bytes while C string readers stop at the first zero byte. Escapes include `\\`, `\"`, `\'`, `\n`, `\r`, `\t`, `\0`, `\xHH`, `\uHHHH`, `\UHHHHHHHH` and `\u{1F642}`. Identical literals can share an address. Compare text by length and contents. Literal addresses remain valid only while their image is loaded.

## 4. Declarations, constants and scope

- `i32 n;` introduces a variable. Numeric and Boolean locals must be assigned on every path reaching a read. `n++;`, `n += 2;`, `&n` and passing an argument require initialization. `sizeof(n)` does not read the value. Mutable pointers default to null. Records and fixed arrays default to zeroed fields or elements.
- `const i32 result;` permits one initial assignment in each of two alternative branches. Assigning twice on one path is invalid. A declaration inside a loop body creates a binding for each iteration. A `const` aggregate protects its fields and elements. Pointer access depends on the qualifier at the corresponding pointer level.
- `auto copy = value;` infers a local type and copies the value. `const auto x = 42;` fixes the local value. `auto x;`, bare `nullptr` and calls returning no result cannot supply an inferred type. Write `auto p = &n;` or `i32* p = nullptr;`. Avoid `auto* p`. `ref auto` denotes an alias.
- Parameters and outermost function locals share a scope. In a nested `{ i32 x = x + 1; }` the initializer reads the outer `x`. The new binding then becomes visible until block exit. Locals may shadow functions, imports or types. A variable introduced by a `for` initializer stays within that loop.
- `using Byte = u8;` gives an existing type another name. `constexpr i32 Count = 1 << 2;` defines a top-level fixed-width integer constant for array lengths and later integer constant expressions. Runtime calls, native widths and layout queries cannot participate. `enum Mode : Byte { Stop, Load = 2, Run, }` makes `Mode.Run` equal to `3u8`. The default underlying type is `i32`.
- For shared top-level data use declarations such as `state i32 calls;`, initialized to zero by default. Pair `state heap i32 total = 40;` with `state ref i32 view = total;` to share persistent storage through two names. `state ref` must resolve to `state heap` of the same type in the same domain. Ordinary addresses cannot be persisted.

## 5. Operators and control flow

With the built-in operators, member access, subscripting and calls bind most tightly. Next come prefix `! ~ + - & *`, followed by `* / %`, `+ -`, `<< >>`, `< <= > >=`, `== !=`, `&`, `^`, `|`, `&&`, `||` and `?:` in descending order. The conditional operator associates to the right. Write `(flags & mask) != 0u32` to make the grouping explicit. `^` denotes bitwise XOR.

- Integer addition, subtraction, multiplication, negation, increment and decrement wrap at the operand width. `255u8 + 1u8` produces `0u8`, while `u16(255u8) + 1u16` produces `256u16`. Integer division truncates toward zero. `-7 % 3` is −1. Shift counts may be any integer and are reduced modulo the left operand's bit width. Signed right shifts replicate the sign bit.
- Assignments, `+= -= *= /= %= &= |= ^= <<= >>=` and postfix `n++` or `n--` are statements. They can also appear in loop updates. Avoid `++n;`, `return n++;` and chained assignment. A standalone expression can discard its result.
- `if`, loop conditions, `!`, `&&`, `||` and conditional tests require `bool`. `&&`, `||` and `?:` evaluate only the required operands. The two alternative values need compatible types. Skipped code still undergoes static checks.
- `if (ok) { ... } else if (retry) { ... } else { ... }` tests conditions in order. `while (ok) { ... }` can run zero times. `do { ... } while (ok);` runs at least once. Each part of `for (i32 i = 0; i < n; i++) { ... }` can be omitted. A missing condition means true.
- `switch` evaluates its integer selector once. Use a colon and a braced block for each branch. A `case` takes one matching constant value, such as `case 2:`, `case 65u8:` or `case Mode.Run:`. Values must be unique. Supply at least one `case` and place the optional `default` last. The block end automatically exits the switch.

```mica
i32 main() {
    i32 n = 0;
    outer: for (i32 i = 0; i < 5; i++) {
        switch (i) {
            case 0: { continue; }
            case 1: { n += 40; break; }
            case 3: { break outer; }
        }
        n++;
    }
    return n;
}
```

At 0, `continue` reaches the `for` update. At 1, `break` leaves the nearest `switch` and `n++` brings the result to 41. At 2, no case matches and the increment brings it to 42. At 3, `break outer` exits the loop. Loop labels are unique in a function. `continue outer;` enters the specified `for` update, or the condition if targeting `while` or `do`.

## 6. Functions, visibility and arguments

Write `resultType name(type parameter, ...)`. Forward calls, recursion and mutual calls are supported. A by-value parameter is a local copy that can be modified inside the function. Every normal exit of a function returning a value must provide a matching result. `void reset() {}` and `void reset(void) {}` both have no parameters. A `void` function may finish naturally, use `return;` or forward another no-result call with `return reset();`.

| Purpose | Syntax and behavior |
|---|---|
| File-local helper | `hidden i32 inc(i32 x) { return x + 1; }`. Unqualified functions and `internal` also remain within the module |
| Calls between project files | Start a member file with `module calc;` and add `public i32 twice(i32 n) { return n * 2; }`. In the caller write `import calc;` before functions and use `calc.twice(21)`. Include the member in `sources` |
| External API | `export "Evaluate" i32 evaluate(i32 x) { return x + 2; }`. Mica code calls `evaluate`, external consumers look up the case-sensitive `Evaluate`. Omitting the quoted name exports the declared name |
| Borrow the caller's variable | Call `void add(ref i32 total, i32 delta)` with `add(n, 2)`. Pass a writable `i32` field directly as in `add(pair.left, 2)` to update the original field of `pair`. Use `ref const i32 n` for read-only access. Reference parameters are limited to internal calls in the same project and domain |
| Pass a nullable address | Call `void mark(char* p)` with `mark(&buffer[0])`. The caller and callee hold copies of an address. Writing through `*p` changes the original object |
| Constrain the call graph | `closed i32 f(i32 x) { return x; }` allows local recursion. All transitive targets must remain provably local. An indirect call cannot satisfy this constraint |

Arguments are evaluated once from left to right. Earlier value arguments retain their copies. Earlier references observe mutations that occur before function entry. `row[next()] += change();` computes the left address and index, checks bounds and reads the old value before the right side runs. If addressing fails, the right side is skipped. If the right side throws, this write is skipped while previous side effects remain.

## 7. Multiple pointer levels, aliases and lifetime

```mica
hidden i32** identity(i32** pair) {
    return pair;
}

i32 main() {
    i32 first = 7;
    i32 second = 40;
    i32* p = &first;
    i32* copy = p;
    ref i32* q = p;
    i32** pp = identity(&q);
    q = &second;
    **pp += 2;
    if (&q != &p || p != &second || copy != &first) { return 1; }
    return second;
}
```

Both the argument and result of `identity` are `i32**`. The parameter `pair` holds the address of the caller's pointer variable. Returning `pair` passes that same address back. `q` aliases `p`, so `&q == &p`. Assigning `q = &second;` changes the contents of `p`. The earlier `copy` still points to `first`. `*pp` accesses `p` and `**pp` accesses `second`.

- In `T* p` the star belongs to the type. Prefix `*p` dereferences, while infix `a * b` multiplies. A standalone `T * p;` is parsed as multiplication if `T` is a visible value. To declare a pointer unambiguously write `T* p = nullptr;`. Whitespace does not decide the meaning. Write `a * (*p)` to make multiplication by a dereferenced value clear even with extensions.
- `ref auto x = value;` gives one variable a second name. `ref auto x = row[i];`, `ref auto x = *p;` and `ref auto x = p->field;` select an address when bound. Later changes to `i` or `p` do not retarget `x`. Aliases retain the original type's support for `&`, `*`, `.`, `->` and subscripts.
- A simple local alias may precede the original's first assignment. `i32 n; ref auto v = n; v = 42;` is valid. Reference arguments must be initialized, bindable objects. Avoid binding literals, temporaries, globals, persistent state, `guard` or an array's `.length` directly.
- `const i32* p` protects `*p`, `i32* const p` fixes `p`, and `const i32* const p` protects both. Copying a pointer retains indirect read-only qualifiers. Typed pointers allow up to eight levels. Use `nullptr` for initialization and comparisons. Pointer arithmetic and integer–address conversions are invalid.
- `&obj.field`, `&row[i]`, `&p->field` and `&*p` require valid targets. Null access raises `E_NULL`. Do not return the address of a local, a by-value parameter or a local heap object. `return p;` and `return &p;` have different lifetimes. Storing a new pointer indirectly or via a reference parameter is subject to conservative escape checks. Clearing with `nullptr` is supported.

## 8. Opaque addresses and byte access

`void*` holds a writable data address in its domain. Use `const void*` for read-only data. One dereference of `void**` yields `void*`. `ptr*` is invalid syntax for a multilevel pointer. Ordinary global pointers follow the primary target. Locals and function signatures follow the function's execution width. Addresses and `ref` cannot serve as cross-process data.

```mica
extern "mica" i32* ptr_cast_i32(void* p);
extern "mica" const i32* ptr_view_i32(const void* p);

i32 main() {
    i32 value = 40;
    void* opaque = &value;
    *ptr_cast_i32(opaque) += 2;
    const i32* view = ptr_view_i32(opaque);
    return *view;
}
```

The `extern "mica"` declarations select compiler intrinsics by exact name and signature. Recover typed access only when the address belongs to a live and suitably aligned `i32` object. `ptr_view_i32` offers a read-only view. Ordinary assignment cannot recover a specific typed pointer from `void*`.

For unaligned byte spans declare `extern "mica" u32 memory_read_u32(const void* p, usize bytes, usize offset);` and `extern "mica" void memory_write_u32(void* p, usize bytes, usize offset, u32 value);`. Supply the true capacity and offset in bytes. Values follow target byte order. Out-of-range spans raise `E_BOUNDS` and nonempty null access raises `E_NULL`. `memory_move` supports overlapping regions. `memory_fill` repeats a byte.

## 9. Structures, inheritance, unions and layout

```mica
struct Base { i32 value; u8 tag; }
struct Child : Base { u8 extra; }

i32 main() {
    Child child = Child{Base{40, 1u8}, 2u8};
    Child* p = &child;
    Base* parent = &child.base;
    if (offsetof(Child, tag) != 4 || offsetof(Child, extra) != sizeof(Base)) {
        return 1;
    }
    p->value += i32(child.extra);
    return parent->value;
}
```

- `Base a;` and `Base a = Base{};` zero fields recursively. A nonempty constructor supplies all fields in declaration order with matching types. By-value calls, returns and whole-value assignments copy the fields. Pointer fields copy addresses. Different nominal types remain distinct even with identical layouts. Compare structures field by field.
- `child.value` and `child.base.value` refer to the same field. `p->value` means `(*p).value`. Structures support multiple levels of single inheritance, with the parent in the `base` field at offset 0. Pass `child.base` or `&child.base` explicitly to a base interface. Inheritance defines layout and field lookup. Section 14 shows dynamic dispatch with a callback table.
- `struct Node { Node* next; i32 value; }` can refer to itself. Direct or indirect containment by value is invalid. `sizeof(T)`, `alignof(T)` and `offsetof(T, inner.field)` return byte counts as `i32`. A visible variable name may replace the first type argument. Offset paths follow nested by-value fields only. Here `sizeof(Base)` is 8, `extra` begins at offset 8 and `sizeof(Child)` is 12.
- `array Bytes = u8[4]; union Word { u32 value; Bytes bytes; }` defines shared storage. `Word w = Word{40u32};` initializes the first member. `w.bytes[0] += 2u8;` makes `w.value` equal `42u32` on little-endian x86/x64. Members start at offset 0. Round the largest member size up to the largest alignment. Unions cannot contain pointers, callbacks, dynamic arrays or `bool`, including within other members. They cannot serve as persistent state.

## 10. Local arrays, named arrays and matrices

```mica
array Row = i32[3];
array Grid = Row[2];

i32 sum(Grid grid) {
    i32 total = 0;
    for (i32 i = 0; i < grid.length; i++) {
        for (i32 j = 0; j < grid[i].length; j++) {
            total += grid[i][j];
        }
    }
    return total;
}

i32 main() {
    Grid grid = Grid{Row{2, 4, 6}, Row{8, 10, 10}};
    grid[1][2] += 2;
    return sum(grid);
}
```

| Form | Behavior |
|---|---|
| `int nums[3] = {40, 1};` | Local arrays zero-fill omitted trailing elements, yielding 40, 1, 0 |
| `int nums[] = {40, 2};` | Infers length 2. Omitting the length requires an initializer establishing a positive length |
| `char s[] = "hello";` | Includes the terminator. Both `s.length` and `sizeof(s)` equal 6 |
| `char16 s[] = u"你好🙂";` | Five UTF-16 code units including a surrogate pair and terminator, totaling ten bytes |
| `Row a = Row{};` | Zeroes the named fixed array. A nonempty constructor requires all elements |
| `Row b = a;` | Copies all elements. A named array remains distinct from a local anonymous array of the same shape |
| `Row* p = &a;` | Use `(*p)[i]` to access element `i`. Use `&a[0]` for the first element's address |

Fixed lengths range from 1 to 65,536. A constructor takes at most 255 explicit values, including the terminator of local text initializers. Zero large arrays first and populate them in a loop. `.length` is read-only. Indices and lengths use `i32`. Indices start at 0. Constant out-of-bounds indices fail at compile time. Use `catch (E_BOUNDS index)` for dynamic bounds failures. `Grid` has two rows of three `i32` values, totaling 24 bytes. Here `sum` receives a copy. Use `ref const Grid grid` to avoid the copy.

## 11. Local heap storage, dynamic arrays, slices and moves

```mica
array Buffer = i32[];

hidden void add(Buffer values, i32 delta) {
    for (i32 i = 0; i < values.length; i++) {
        values[i] += delta;
    }
}

i32 main() {
    heap Buffer data = Buffer{4};
    heap Buffer work = move data;
    Buffer middle = work.slice(1, 2);
    add(middle, 21);
    return work[0] + work[1] + work[2];
}
```

`Buffer{4}` allocates four zeroed integers. `slice(1, 2)` takes **two elements** starting at index 1. `middle` and `work` share element storage. After the call the values are 0, 21, 21, 0. `move` transfers responsibility for releasing storage without copying the integers.

- `heap i32 x = 40;` and `heap Pair p = Pair{40, 2};` still support ordinary value and field operations. `&x` and `&p` borrow addresses. Local `heap` requires an initializer and is automatically released at block exit. Never return its address.
- Create a named dynamic array with a `heap` owner. A `Buffer values` parameter already borrows elements. Use `const Buffer values` for read-only access. Create local views with `slice(start, count)`. Copying, replacing, returning or directly taking the address of a dynamic array descriptor is invalid. Individual elements can be passed by reference locally.
- Length, start, count and index use `i32`. Element storage is limited to 256 KiB. Zero length and `work.slice(work.length, 0)` are valid. `sizeof(Buffer)` measures the descriptor alone, 8 bytes at 32 bits and 16 at 64 bits. Dynamic arrays cannot be embedded in aggregates or persistent state. Avoid elements containing addresses.
- Move ownership only to a fresh declaration in the same block. Retire the previous name. Finish same-block slice, element-reference or pending-cleanup borrows first. Taking an element's address explicitly also blocks a move. Borrowed slices and parameters cannot be moved.

## 12. Exceptions, deferred cleanup and resource ownership

```mica
state i32 trace;

void mark(i32 n) {
    trace = trace * 10 + n;
}

i32 fail() {
    defer mark(4);
    throw 7, 42;
}

i32 main() {
    try {
        guard i32 first = 2 with mark;
        guard i32 active = move first;
        return fail();
    } catch (7 payload) {
        return trace == 42 ? i32(payload) : 1;
    }
}
```

`fail` throws tag 7 with integer payload 42. `defer mark(4)` runs first. Releasing `active` then calls `mark(2)`. By the time `catch` starts, `trace` is 42. The earlier `first` no longer owns cleanup after the move.

- `throw 7;` uses payload 0. `throw 7, expr;` accepts an integer. The handler receives `i64`. Use nonnegative decimal tags up to `9223372036854775807`. `catch (7)` ignores the payload. Include at least one handler, matched in order. Place `catch (*)` last. Handle explicit throws before leaving `main`, an export or a cleanup boundary.
- Runtime faults include `E_DIVZERO`, `E_OVERFLOW`, `E_BOUNDS`, `E_NULL` and `E_ALLOC`. Integer division or remainder by zero, and the signed minimum divided by or reduced modulo −1, carry the dividend as payload. `catch (*)` cannot recover a system failure such as process termination.
- `defer f(x);` binds names when registered and reads their values on block exit. Cleanup runs last-in first-out after the return value has been evaluated and saved. Registered actions run on normal exit, early return, loop jumps and exceptions leaving the block. `defer { ... }` accepts calls, assignments, nested blocks and conditions. Declarations, loops, further registrations and jumps are invalid there.
- `guard T a = expr with release;` registers one release after successful initialization. The release function takes one `T` by value in the same domain and returns `void` or `i32`. Read scalars with `a.value` or select accessible fields of an aggregate. `guard T b = move a;` transfers responsibility to the new position. Retire `a`. Same-block `guard` and `defer` actions execute in reverse registration order before local heap release.

## 13. Generics and local lambdas

```mica
generic<T> struct Pair {
    T x;
    T y;
}
specialize Pair<i32> as Point;

generic<T> T sum(T a, T b) { return a + b; }

i32 main() {
    Point p = Point{19, 21};
    i32 offset = 2;
    lambda i32 adjust(i32 n) = n + offset;
    offset = 100;
    return adjust(sum(p.x, p.y));
}
```

`sum` infers its parameter type from two `i32` values and returns 40. `adjust` captured 2 at declaration time, so the program returns 42. Changing it to `lambda i32 adjust[&offset](i32 n) = n + offset;` reads 100 at call time and changes the result to 140.

- Define a generic before specializing it in the same file. `specialize sum<i32> as sum32;` produces a concrete function name. Generic structures require explicit specialization. Reuse one specialization's type identity with `using Other = Point;`.
- Inference applies to direct same-file function calls. Every argument matched to one type parameter must agree. Specialize explicitly for parameters appearing only in the result, missing pointee information with bare `nullptr`, cross-module use or taking a function address. Avoid assuming C++ style `sum<int>(a, b)` call syntax.
- `lambda resultType name[&variable](parameters) = expression;` declares a named local function. It automatically captures referenced locals by value and can explicitly capture by reference. Copying a pointer copies the address. Use one expression and direct invocation. Do not take the lambda's address, pass it as a callback, return it, recurse or capture another local function. Prefer explicitly typed captures to avoid unresolved `auto` types.

## 14. Function pointers and explicit context

```mica
callback Step = i32(i32*, i32);
struct Counter { i32* value; Step apply; }

i32 add(i32* p, i32 n) {
    *p += n;
    return *p;
}

i32 main() {
    i32 n = 40;
    Counter c = Counter{&n, &add};
    return c.apply(c.value, 2);
}
```

`Step` describes a callback signature, `&add` supplies the code address and `c.value` carries explicit context. Another function with the same signature can replace `c.apply`. The default convention is C, also written `callback Step = "C" i32(i32*, i32);`. Keep the address, context and image valid during calls.

Callback parameter types, result and convention must match. Typical parameters include built-in scalars, local pointers to built-in scalars and `void*`. Reference parameters, nested callbacks, aggregates and pointers to aggregates are invalid. Invoking a null callback raises `E_NULL`. Indirect calls are unavailable in `closed` call chains and in current native dual-width workers. If a native API saves a callback, arrange unregistration, wait for active calls and then release the context.

## 15. Shared addresses and atomic synchronization

```mica
extern "mica" i32 atomic_fetch_add_i32_relaxed(i32* cell, i32 delta);
extern "mica" i32 atomic_load_i32_acquire(const i32* cell);

i32 main() {
    i32 count = 40;
    ref auto alias = count;
    i32 before = atomic_fetch_add_i32_relaxed(&alias, 2);
    if (before != 40) { return 1; }
    return atomic_load_i32_acquire(&count);
}
```

`&alias` and `&count` give the same address. `fetch_add` returns the old value and `load` reads the new value. This example exercises a read-modify-write on one object. `ref`, ordinary pointers and `counter++` provide no thread synchronization by themselves. Coordinate conflicting accesses to shared data with suitable atomics or the same synchronization mechanism.

Integer atomic operations require alignment to the type's size. `relaxed` suits an independent counter. Publish other writes with a `release` store and a corresponding `acquire` load observing that publication. `acq_rel` combines the two semantics for a read-modify-write. `seq_cst` supplies a consistent total order for those operations. One atomic operation cannot maintain an invariant across several fields or extend storage lifetime.

## 16. Common mistakes and corrections

These are fragments showing where a mistake occurs. Distinguish build diagnostics from runtime faults. Address the first diagnostic and check again before interpreting later errors.

| Invalid form or condition | Typical diagnostic | Correction |
|---|---|---|
| `u8 n = 42;` or `i32 n = 1.0;` | `E_TYPE` | Use `42u8` or `i32(1.0)` to express the desired type |
| `256u8`, `u8'字'` or `u'🙂'` | `E_LITERAL` | Choose a wider integer or a suitable character encoding |
| `if (1) { ... }` | `E_TYPE` | Use a Boolean condition such as `if (n != 0)` |
| `i32 n; n++;` or taking `&n` before initialization | `E_UNINITIALIZED` | Assign once on each path before reading |
| `auto p = nullptr;` | `E_AUTO` | Write `i32* p = nullptr;` |
| `const char* a = "hi"; *a = 0u8;` | `E_CONST` | Copy into `char a[] = "hi";` and write to `a[0]` |
| `char a[5] = "hello";` | `E_ARITY` | Allow room for the terminator with `char a[6]` or infer with `[]` |
| `i32 f(bool b) { if (b) { return 1; } }` | `E_RETURN` | Supply a result on the false path |
| `return 1; return 2;` | `E_UNREACHABLE` | Remove the unreachable statement or add a conditional branch |
| `++n;` or `case 1: return 1;` | `E_SYNTAX` | Write `n++;` or `case 1: { return 1; }` |
| `i32 x = 1; i32 x = 2;` at the same level | `E_BINDING` | Reassign the existing variable or introduce a nested block |
| `ref i32 v = 42;` or passing a literal to a `ref` parameter | `E_REF` | Initialize a bindable variable first or pass by value |
| `void* p = nullptr; return *p;` | `E_TYPE` | Retain the correct pointer type and check for null before dereferencing |
| `i32* f(i32 n) { return &n; }` | `E_POINTER_ESCAPE` | Return a value or let the caller own and pass the object |
| `struct Node { Node next; }` | `E_LAYOUT_CYCLE` | Use `Node* next;` and manage the target's lifetime |
| `Row{1, 2}` after `array Row = i32[3];` | `E_ARITY` | Supply the third item or zero-initialize the whole named array |
| `i32 a[2]; return a[2];` | `E_BOUNDS` | Check `0 <= i && i < a.length` before indexing |
| `heap i32 x;` | `E_HEAP` | Provide an initializer such as `heap i32 x = 0;` |
| Using `a` after `heap Buffer b = move a;` | `E_MOVE` | Use the new owner only. End outstanding borrows before moving |
| `defer { return; }` | `E_DEFER` | Return outside the cleanup block and retain only permitted actions |
| `sum(1, 2u8)` for a shared generic parameter | `E_GENERIC` | Convert explicitly to one type |
| Returning a local lambda's address | `E_LAMBDA` | Use an ordinary named function and separate context as in section 14 |

Investigate `W_LAYOUT_WIDTH` by comparing layouts and offsets. For `W_PLATFORM_NAME` check whether a shared name denotes a type on one target and a value on another. Apply `allow(platform_name)` to a conditional variable or function only when that difference is intentional. `allow(unused)` covers unused declarations only. Width checks normally focus on use sites. `mica.strict-widths` includes unused declarations. Type, initialization, escape and API checks still apply.

## 17. Sources

In the distribution, `USAGE.en.md` covers language basics in section 2, multi-file projects in section 4, exports and callbacks in section 5, and diagnostics in section 8. `native-products.md` explains how different products use the same source.

# Projects, execution domains and hot reload

This guide targets Mica Engine and Studio `3.0.0-native-preview.6`. Commands use `mica` to stand for `.\bin\mica.exe` or `./bin/mica` from the kit root. Studio normally includes the kit under `kits/core`. Adjust paths to the authorized workspace. Only run trusted code in approved environments. Preserve the existing project's presets and modules. Identify the target OS, architecture and product type first.

## Trace the manifest to the source

Pass a directory to `build` when it contains exactly one `*.mica3.json`, or specify the manifest itself. Use UTF-8 source files, paths relative to the manifest and forward slashes. The entry and additional files together are limited to 256 files and 4 MiB. These three files form one example.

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

The first command builds an x64 console application for the development OS. On Windows name the output `pair.exe`. Running the sample should produce exit code 42. The second command produces a Linux x86 ELF. Only claim an execution result after running it on a compatible system. The compiler itself returns 0 for success.

- List the entry once. Manifest builds select `mica.units` automatically. To build these raw sources, use `mica build Pair/main.mica --member Pair/calc.mica --bind syntax@1=mica.units --goal executable@1 --modules modules -o pair --executable`.
- `goals` requests products, `bindings` selects providers, `values` supplies string settings and `extensions` enables additional modules. Store provider choices in the manifest. Use `--bind`, `--member` and `--enable` with raw sources. The standalone CLI rejects nonempty Studio `diagnostics`.
- New Studio console projects often use `Debug-x64` or `Release-x86`. Check the actual names. For a local Debug preset requesting the program and symbols, use `mica build Demo --preset Debug-x64 --modules modules --sidecar native.symbols@1=demo.mdbg.json -o demo --executable`. To save only the application, replace `--sidecar ...` with `--goal executable@1`. Create output parent folders first. Keep outputs separate from sources and Studio-managed files.
- In a Studio solution, `references` imports another project's library through an alias. `dependsOn` controls order only. Studio resolves these links. An individual project's `sources` or a standalone CLI `build` cannot describe the entire solution graph. Check the root project's `.runtime.zip` to deploy the application with its dependencies.

## Resolve system, width and names

`platform(windows)` and `platform(linux)` select declarations for the target OS. `domain(...)` chooses the execution domain. Inactive branches still need valid syntax. Match the file format, target OS and width when cross-compiling, as in the `linux32` preset above. Renaming an output cannot change the ABI.

This standalone `names.mica` deliberately illustrates a name that changes meaning.

```mica
struct T { i32 x; i32 y; }
platform(linux) state i32 T = 2;
i32 inspect(i32 p) {
    { T * p; }
    return sizeof(T);
}
i32 main() { return inspect(3); }
```

On Windows the nested `T * p;` declares a pointer and `sizeof(T)` measures the record. On Linux the variable `T` participates in multiplication and `sizeof(T)` measures the integer. Whitespace cannot settle this. Inspect name binding on each target, then consider renaming the conditional variable. If the distinction is intentional, use `allow(platform_name) i32 inspect(i32 p)` on the function or `platform(linux) allow(platform_name) state i32 T = 2;` on the conditional variable. The annotation acknowledges the warning and preserves binding.

```text
mica build names.mica --modules modules --goal layouts@1 -o layouts.json --sidecar platform.names@1=names.json
```

Read the `warnings` arrays in both JSON files. For `W_PLATFORM_NAME` inspect ambiguous type and value names. For `W_LAYOUT_WIDTH` compare `size32`, `size64`, alignments and field offsets. Width checks normally focus on uses. To include unused declarations, add `--enable mica.strict-widths` for raw sources or `"extensions": ["mica.strict-widths"]` in a preset. For `E_TARGET_OS` or `E_NATIVE_PLATFORM` check `target.os@1`, file format and `target@1` together.

## Choose single-width code or a dual-domain package

An ordinary application, DLL or SO targets one width. Match the OS, process width and calling convention when loading a shared library. A single `.m3d` package contains two native workers. The Mica runner dispatches calls between their processes. Build separately for each target OS. Running the sample requires WOW64 on Windows or IA32 support on Linux. The OS cannot load this package as a DLL or SO.

```text
mica new Dual --template native-dual
mica build Dual --preset native64 --modules modules -o dual64.m3d
mica build Dual --preset native32 --modules modules -o dual32.m3d
mica run dual64.m3d --call Evaluate 40
mica run dual32.m3d --call Evaluate 40
```

Only run `new` for an unused directory. With the unmodified starter, expect `result` 42 and `stats.crossings` 2. The route for `native64` is 64 → 32 → 64 and for `native32` it is 32 → 64 → 32. In Studio the dual-width switch on local console and shared-library projects selects a `-dual` preset. Switching preserves the existing source. This shorter example shows the same call pattern.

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

- Unmarked functions follow the primary width. `domain(32)` and `domain(64)` fix a width. `domain(auto)` always selects the opposite of the primary width, independent of the immediate caller. Here `finish` runs in the primary domain.
- `closed` keeps every call reachable from that function in its own domain. A different domain may call `finish`. Marking `evaluate` as `closed` would break the rule. For `E_CLOSED` trace internal, external and indirect calls and check every reachable target. A closed function can still be public or recursive and provides no synchronization.
- Across domains, pass at most 16 fixed-width scalar arguments. Use fixed-width integers, Booleans or floats. Results can also be `void`. Keep pointers, `ref`, `usize`, `isize`, callbacks, arrays and records local. Native dual-domain workers do not support foreign imports, platform callbacks or indirect calls.
- Ordinary global pointers follow the primary target. Local pointers follow their function. This includes `void*`. The example passes a value and takes the address of its local copy on the receiving side. In one domain, `ref auto view = n;` aliases the original storage, so `&view` addresses the original variable. Manage lifetime and concurrent access explicitly. For `E_POINTER_DOMAIN` or `E_POINTER_WIDTH` keep address-taking, dereference and resource release with the owner and exchange fixed-width values. Converting a pointer to an integer cannot make its address usable in a separate process.

## Export visibility and foreign calls

Use `public` for other Mica source modules. Use `export` for an external ABI with a case-sensitive public name. A `hidden` helper stays internal. Shared libraries require at least one export and do not need `main`. Single-width x86 exports default to cdecl. x64 follows Win64 on Windows and System V AMD64 on Linux. The boundary supports scalars and same-process pointers. Avoid `ref` parameters and records passed by value.

```mica
hidden i32 doubleValue(i32 n) { return n * 2; }
export "Twice" i32 work(i32 n) { return doubleValue(n); }
```

Save this as `twice.mica`. Choose one build command for the intended OS. Inspect declared exports separately with `interface@1`. Check the actual export table for `Twice` and confirm that `doubleValue` is absent. Private Debug symbols and public exports are separate checks.

```text
mica build twice.mica --modules modules --goal native.dll64@1 --value target.os@1=windows -o twice.dll
mica build twice.mica --modules modules --goal native.so64@1 --value target.os@1=linux -o libtwice.so
mica build twice.mica --modules modules --goal interface@1 -o twice.interface.json
```

For a local foreign call, save this example as `foreign.mica`. Match the source declaration to the import mapping and choose the x64 command for the selected system.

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

For x86 select the matching 32-bit format, `--bind target@1=mica.target-32` and `native.imports32@1`. For `E_NATIVE_IMPORT` verify symbol spelling and the library filename. Separate mappings with commas and omit directory paths. A Windows x86 stdcall declaration can use `extern "stdcall" i32 MessageBoxA(void* owner, const char* text, const char* title, i32 flags);`. Match callback signatures and calling conventions. Stop callbacks and wait for all users of old addresses before unloading or reloading an image.

## Hot reload and state

For an ordinary local application or shared library, save the project in Studio and use **Ctrl+Shift+L** to start a live session. Choose update on save or manual updates. The corresponding Engine goals are `hot.program@1` or `hot.shared@1` and require a matching-width host. A reloadable single-domain program image cannot use process argument primitives. For `E_ARGUMENTS` use normal execution. For dual-width packages, `mica live` accepts one UTF-8 JSON request per line in the same process.

Create a separate `Counter` project with the `native-dual` template and replace `main.mica`.

```mica
state i32 home = 40;
domain(auto) state i32 away = -1;
export i32 step() { home += 1; return increase(home); }
domain(auto) hidden i32 increase(i32 n) { away += 2; return n + away; }
```

Build the initial state with `mica build Counter --preset native64 --modules modules -o before.m3d`. Change the two increments from 1 and 2 to 2 and 3, save, then build `mica build Counter --preset native64 --modules modules -o after.m3d`. Confirm both builds succeeded. Start `mica live before.m3d`. Read the initial response and check `ok` and `generation` 1. Send one request at a time, wait for its response and use the actual current generation for `expected`.

```jsonl
{"op":"call","name":"step","args":[]}
{"op":"reload","file":"after.m3d","expected":1}
{"op":"call","name":"step","args":[]}
{"op":"rollback","expected":2}
{"op":"call","name":"step","args":[]}
{"op":"status"}
{"op":"close"}
```

Expect the three `call` results to be 42, 47 and 45. Rollback restores the previous code and state `(41, 1)`. The next call returns `42 + 3`. The generation increases to 3. The CLI does not monitor editor saves. Build a new candidate before requesting reload. Pass arguments as strings, for example `"args":["40"]`.

- Keep the primary domain, entry point and export signatures stable. Check these first for `E_ABI`. A `state` snapshot stores fixed-width integer and Boolean fields. Preserve existing paths, widths and types to avoid `E_STATE`. Added fields use their initial values. Fixed-layout `state heap` can persist values. A `state ref` reuses an existing field. Ordinary globals, bare addresses, threads and OS resources do not migrate.
- One rollback is available. `E_HISTORY` means there is no previous version and `E_STALE` means the expected generation is out of date. Request `status` before deciding how to proceed. After a failed update, confirm the active generation and state. An interrupted call may have produced external side effects. Avoid automatic replay.
- For build failures read `error.code` and source locations from stderr. Report the OS and target actually executed, return values or exit codes, cross-compiled outputs and skipped checks separately. Existing files alone cannot establish success of the latest build.
