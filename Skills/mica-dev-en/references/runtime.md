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
