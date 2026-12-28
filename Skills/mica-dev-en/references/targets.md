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
