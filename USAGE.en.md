# Mica Engine user guide

**3.0.0-native-preview.6** · Windows x64 · Linux x86-64

[Overview](README.md) · [Runnable examples](Examples/README.md) · [State rollback study](Research/StateReload/README.md) · [中文使用手册](USAGE.zh-CN.md)

To see what Mica can do, try [eight one-line experiments](Skills/mica-dev-en/references/playbook.md) or [live scoring and cross-width calls](Skills/mica-dev-en/references/runtime.md). Each lab includes expected results and limitations.

For a first session, run the starter in section 1 and try a language example in section 2. If you already have a project, use this table.

| Task | Where to start |
|---|---|
| Produce a Windows GUI, Linux program, static library or firmware application | Section 3 covers the target OS and architecture. |
| Build an existing Studio project or add a source file | Section 4 explains `presets` in `project.mica3.json`. |
| Provide a DLL or shared object to a different language | Section 5 covers export names and calling conventions. |
| Replace live code while keeping state | Section 6 covers single-width hosts and section 7 covers `.m3d` packages. |
| Find an output, investigate a failed build or check warnings | Section 8 separates project creation, compilation and launch. |

## 1. Install the engine and run a program

Copy the `windows-x64` or `linux-x64` directory matching your development host. Both versions can build for Windows, Linux and UEFI. Open a terminal where you see `bin`, `modules` and `kit.json` together. The examples use PowerShell on Windows and a POSIX shell on Linux. Except for “Keep projects outside the engine directory”, they assume a writable engine root as the current directory.

| Path | Contents |
|---|---|
| `bin/` | `mica.exe` and `mica3_host.dll` on Windows, `mica` and `mica3_host.so` on Linux |
| `bin/mica3-live32`, `bin/mica3-live64` | Studio live hosts, with `.exe` on Windows |
| `bin/mica3dbg32`, `bin/mica3dbg64` | Studio instrumentation libraries, `.dll` on Windows and `.so` on Linux |
| `modules/` | 47 compiler and analysis modules for this host |
| `kit.json` | Version, host, ABI and SHA-256 digests for the engine files |
| `templates/studio.json` | Template metadata for Studio |

**Migrating older scripts**　Starting with Native Preview 6 the stable CLI paths are `bin/mica.exe` on Windows and `bin/mica` on Linux. In CI, editor tasks and local scripts, remove the trailing `3` from the compiler basename and keep its arguments. Read `version` in `kit.json` to identify the release. Leave `project.mica3.json`, the host library, live hosts and debugging components unchanged. Avoid a project-wide replacement.

Keep all 55 kit files together. This package builds Mica code directly without a C compiler, external linker, Python or JDK. It includes no C11 compatibility backend. Use the OS runtime libraries for your system. On Linux the engine uses glibc and the C++ runtime. Use trusted modules and packages because they execute native code.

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

Check the following results in order. Skip `new` if you already created `Hello` from the README.

1. `catalog` should list 47 entries in `modules` and an empty `rejected` array.
2. `new` creates a new `Hello` directory. `Hello/main.mica` is the entry source. `Hello/project.mica3.json` lists the project's files, presets and compiler modules.
3. A successful `build` prints JSON and exits with **0**. `--preset run` selects a host x64 console program. `-o` places `answer.exe` or `answer` in the current directory. On Linux `--executable` grants execute permission.
4. Launch the program. It has no print statement. The shell displays **42** by reading its exit code. If you changed the expression to `6 * 8` in the README, expect **48**. Restore the code below, save it and repeat the build and launch steps to get **42** again.

```mica
i32 main() {
    return 6 * 7;
}
```

Keep `Hello/main.mica` unchanged for the target examples in section 3. For a new source file, save UTF-8 text in the engine root and pass that file to `build`. A successful build prints a JSON plan. Check the exit status before running a previously built filename because a failed build can leave the earlier file intact.

### Keep projects outside the engine directory

For daily use, keep the kit and your code in separate folders. Suppose `Engine` contains both platform folders and `Projects` is a writable sibling directory. For a default GitHub clone, replace `Engine` with `Mica-language-engine` in the paths below. If you copied a single platform, set `kit` directly to the folder containing `kit.json`. Open a terminal in **Projects** and choose the commands for your OS. Use `Calculator` for a new project. When you upgrade the engine, adjust the kit path.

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

The source, manifest and program now live in `Projects/Calculator`. Open that folder in your editor, keep UTF-8 encoding and the `.mica` extension, then repeat the build and launch steps after edits. Quote paths containing spaces. Relative paths for `--modules` and `-o` start at your shell's current directory. Paths in `entry` and `sources` start at the manifest's directory. Return to the engine root for the remaining examples.

## 2. First steps in Mica

Save the following as `text.mica`. The helper receives a pointer to a writable byte. The literal under `A` remains read-only. Writing to the local array changes its first byte to the ASCII value of `*`, so the program returns 42.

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

| Purpose | Types and syntax |
|---|---|
| Fixed-width integers | `i8`, `i16`, `i32`, `i64` and `u8`, `u16`, `u32`, `u64` |
| Other scalar values | `bool`, `f32` and `f64`. Use `void` for a function with no result. |
| Native width | `isize`, `usize` and pointers follow the active width. OS aliases such as `long` and `wchar_t` also depend on the target system. |
| Text | `"hello"` and `u8"hello"` use bytes, `u"字"` uses UTF-16, `U"字"` uses UTF-32 and `L"字"` uses the target wide type. |
| Indirection | `&value` takes an address, `*p` reads or writes the pointed-to value, `nullptr` is null. A `void*` needs a matching typed view before dereference. |

`const char*` protects the pointed-to bytes. Add the second qualifier in `const char* const` to prevent rebinding the pointer. An unqualified global pointer follows the primary target. A local pointer follows the function's domain. These rules also apply to `void*`. A pointer into a worker's address space stays there.

### Decimal numbers, type inference and conditions

Save this program as `scale.mica`. Repeat the `text.mica` build above with `scale` in place of `text` in both filenames. Expect exit code **42**. Then change `10.5f32` to `-1.0f32`, rebuild and observe that the conditional branch returns **1**.

```mica
i32 main() {
    auto sample = 10.5f32;
    const f64 gain = 4.0;
    if (sample < 0.0f32) { return 1; }
    return i32(f64(sample) * gain);
}
```

`auto` infers a local variable's type from its initializer. Here `sample` is `f32` and the unsuffixed `4.0` is `f64`. Convert explicitly before mixing precisions. The final `i32(...)` produces the integer required by the entry point. An `if` condition takes a `bool`. `const` prevents reassigning the initialized `gain`.

### References and concurrent access

`ref` aliases an existing variable. In this example `&view` and `&counter` point to the same storage. The alias supplies no synchronization. Both widths support atomic operations in single-width programs. The fetch returns the old value 40 and the load reads 42. The relaxed update is atomic but does not publish unrelated writes to another thread.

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

Align atomic integers to their size. In particular, an `i64` field in a Linux x86 record can have four-byte alignment, but atomic access requires eight. For byte buffers, `memory_read_T` and `memory_write_T` support unaligned access, `memory_move` allows overlap and `memory_fill` repeats one byte. Supply a valid buffer and its real length. Invalid spans cause `E_BOUNDS` and nonempty accesses through null cause `E_NULL`.

### Dynamic arrays and slices

A slice shares the allocation and must stay within its lifetime. Here `view[1]` is `data[2]`. One dynamic array may allocate up to 256 KiB of element data.

```mica
array Values = i32[];

i32 main() {
    heap Values data = Values{3};
    Values view = data.slice(1, 2);
    view[1] = 42;
    return data[2];
}
```

### Reading command-line arguments

Save as `args.mica` and build as in the `text.mica` example, naming the output `args.exe` or `args`. Run `.\args.exe "*"` or `./args "*"` for exit code 42. Index 0 contains the program name. Windows converts UTF-16 to UTF-8 and Linux preserves original bytes. Size and offsets count bytes, excluding the trailing zero. Invalid indices or offsets cause `E_BOUNDS`. Use these functions only in executable programs. Libraries and reloadable images report `E_ARGUMENTS`.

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

## 3. Targets and cross-compilation

`--goal` chooses an output format. `-o` supplies a filename. `--bind target@1=mica.target-32` selects 32-bit layout and code generation. For desktop targets, `--value target.os@1=windows` or `--value target.os@1=linux` selects platform declarations and ABI rules. Specify all three choices when cross-compiling for x86.

| Output | x64 goal | x86 goal, also bind `target@1` |
|---|---|---|
| UEFI application | `native.uefi64@1` | Unsupported |
| Windows EXE | `native.pe64@1` | `native.pe32@1` |
| Windows DLL | `native.dll64@1` | `native.dll32@1` |
| Linux ELF | `native.elf64@1` | `native.elf32@1` |
| Linux SO | `native.so64@1` | `native.so32@1` |
| Mica object | `native.object64@1` | `native.x86@1` |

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

Run cross-compiled files on the target OS. After copying to Linux, use `chmod +x ./linux64` if needed. Running x86 code on x64 requires WOW64 on Windows or IA32 execution support in the Linux kernel. x86 floating point and atomic 64-bit loads use SSE2. Atomic 64-bit updates use CMPXCHG8B.

A source can contain `platform(windows)` and `platform(linux)` declarations. The OS also affects `wchar_t`, `long` and record layout. For example, `alignof(i64)` is 8 on Windows x86 and 4 on Linux x86. An omitted cross-OS setting can produce `E_NATIVE_PLATFORM` for platform-sensitive source. A mismatched target, such as ELF with `windows`, produces `E_TARGET_OS`.

### Host products

Use the host OS for the following shortcuts. For example, to build a local 32-bit program, pass `--goal executable@1 --bind executable@1=mica.native-executable32 --bind target@1=mica.target-32`. The x64 providers are the defaults in a clean environment.

| `--goal` | x64 provider | x86 provider, also bind `target@1` |
|---|---|---|
| `executable@1` | `mica.native-executable` | `mica.native-executable32` |
| `shared@1` | `mica.native-shared` | `mica.native-shared32` |
| `hot.program@1` | `mica.native-hot-program` | `mica.native-hot-program32` |
| `hot.shared@1` | `mica.native-hot-shared` | `mica.native-hot-shared32` |

### Create a project for a target

Select a template with `new DIRECTORY --template NAME`. Choose `console` or `console64` for host x64 and `console32` for x86. All three use the `run` preset. The `library32` and `library64` projects use `library`. The `static32` and `static64` projects use `static`. See section 7 for `native-dual`.

The `window32` and `window64` templates use the `window` preset for Windows GUI programs. Run this x64 example on Windows to display a dialog.

~~~powershell
.\bin\mica.exe new Welcome --template window64
.\bin\mica.exe build Welcome --preset window --modules modules -o Welcome.exe
.\Welcome.exe
~~~

The starter calls `MessageBoxA` in `user32.dll` from `i32 main()`. Selecting the Windows subsystem controls application startup. Your code creates the window. On Linux the template cross-compiles a Windows EXE. Check the OS, image goal and architecture when moving a preset between systems. ELF builds reject the Windows subsystem with `E_SUBSYSTEM`.

### Build a UEFI x64 application on Windows or Linux

The engine runs on Windows x64 or Linux x86-64 and produces artifacts for Windows, Linux and UEFI. The `uefi64` template sets up the `firmware` preset with goal `native.uefi64@1` and value `target.os@1=uefi`. Choose the command pair for your host.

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

`BOOTX64.EFI` is an unsigned x64 application for compatible UEFI firmware. Windows and Linux cannot launch it directly. Secure Boot policies may reject unsigned applications. The template covers the firmware application only. It includes no OS kernel or complete operating system image. See the [UEFI application guide](native-uefi.md) for environment requirements and usage.

### Link a static library into an application

The `static@1` goal uses `mica.native-static32` or `mica.native-static64`. The target OS selects a Windows COFF or Linux ELF archive. Save the following entry point as `use_numbers.mica`. Match the case-sensitive public name, argument types and return type.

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

Expect exit code 42 in both examples. The resulting client runs without the `Numbers` library file. For x86 use `static32` and `native.library32@1`. Bind both `target@1=mica.target-32` and `executable@1=mica.native-executable32` in the client build.

Use an archive produced by this Mica release for the same OS and width. Keep the object's `.mica` section intact. Static libraries support self-contained functions with fixed-width scalar interfaces. Writable global storage, external dynamic imports and library code requiring the runtime allocator are outside the supported subset. The linker requires Mica-compatible archives. To supply multiple libraries, repeat `--archive`. Use only one of `--input` and `--archive` per input kind. See [Native projects and static libraries](native-products.md).

## 4. Multi-file projects and preset values

Create `Pair` with `.\bin\mica.exe new Pair` or `./bin/mica new Pair`. Replace the starter files and add `calc.mica` as shown below. Here `public` makes a function available to other source modules, while `export` in section 5 creates an external ABI.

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

- Pass a manifest path or a directory containing one `*.mica3.json`. For several presets choose `--preset NAME`. Use `-o FILE` for the main output. In a preset with multiple goals, `--goal KIND` selects the main goal and `--sidecar KIND=FILE` saves one additional output.
- List only additional sources in `sources`. Use relative paths with `/` separators. The limit is 256 source files including the entry, totaling 4 MiB. The CLI selects `mica.units` for multiple files.
- Keep members, bindings and extensions in the manifest. For raw source builds, use `--member Pair/calc.mica --bind syntax@1=mica.units` with `Pair/main.mica`. Width checks normally apply at use sites. Add `--enable mica.strict-widths` to check unused declarations too.

### Build a Studio project with source symbols from the CLI

The CLI's `new` command keeps the template and preset names in section 3. Studio generates a set of presets for the selected OS. For this example, create a local console project named `StudioDemo` in Studio and place its entire folder in the Engine root. Choose the command pair for your development OS. The first builds an x86 application with source symbols. The second builds an x64 release application.

```powershell
.\bin\mica.exe build StudioDemo --preset Debug-x86 --modules modules --sidecar native.symbols@1=StudioDemo.exe.mdbg.json -o StudioDemo.exe
.\bin\mica.exe build StudioDemo --preset Release-x64 --modules modules -o StudioDemo64.exe
```

```sh
./bin/mica build StudioDemo --preset Debug-x86 --modules modules --sidecar native.symbols@1=StudioDemo.mdbg.json -o StudioDemo --executable
./bin/mica build StudioDemo --preset Release-x64 --modules modules -o StudioDemo64 --executable
```

Studio combines the configuration and architecture in each preset name. Local console and shared-library projects also offer a `-dual` suffix. For example, `Debug-x86-dual` builds a `.m3d` package with x86 as the primary domain. UEFI supports only x64. Studio uses `kind` and `configuration` in `profile` to present the options. The build uses `goals`, `bindings` and `values` to select outputs, providers and inputs.

- `--sidecar native.symbols@1=FILE` requests source symbols. Choose distinct paths for the main output, the symbols and all source files. If a preset lists only a primary goal and the symbol goal, specifying the sidecar identifies the primary goal. To save just the local console application in the Debug example, replace `--sidecar ...` with `--goal executable@1`. This keeps any `native.debug@1` setting in the preset.
- For the CLI project in section 1, add `--sidecar native.symbols@1=answer.mdbg.json` to the `build Hello --preset run` command. This also works when the preset lists just one goal. Explicitly setting `native.debug@1=0` while requesting source symbols produces `E_DEBUG`.
- Studio appends `.mdbg.json` to the full product name, for example `Hello.exe.mdbg.json`, `Demo.m3d.mdbg.json` or `BOOTX64.EFI.mdbg.json`. The `MDBG1` JSON includes the target OS and width, semantic data, types and control flow. The `units` array lists each source's index, first line, line count, byte count and CRC32, starting with the entry and continuing in `sources` order.
- Studio's Debug configuration requests source symbols. Ordinary x64 applications and shared libraries also embed private symbols. Release omits both by default. These configurations leave optimization levels unchanged. Keep symbols private when distributing a program if they contain internal names.

### Find the generated files

Studio groups products under the project directory by platform, configuration and architecture. The default for Windows `Debug-x86` is `bin/windows/Debug/x86`. Linux `Release-x64` uses `bin/linux/Release/x64`. Dual-width configurations append `dual`. The corresponding `obj` tree contains intermediate files, caches and output records. Older presets without `profile.configuration` use the preset name for that segment. If you changed project properties, use the resolved directories Studio shows.

The standalone CLI uses the locations supplied to `-o` and `--sidecar`. Keep CLI outputs separate from those managed by Studio. Studio checks ownership before replacing a file, and manually replacing it can lead to `E_OUTPUT`. Preserve anything you need, then move the conflicting file or choose another directory. When distributing an application, include its required dynamic libraries. Leave the `obj` cache out of the distribution.

### Settings accepted by this kit

The installed modules register five preset `values` keys. Each value is a nonblank UTF-8 string of at most 8,192 bytes with no control characters. Preserve the quotes around `"1"` and `"0"`. For raw source builds use `--value KIND=TEXT`. Duplicating a preset key on the command line yields `E_INPUT`.

| Key | Values |
|---|---|
| `target.os@1` | `"windows"`, `"linux"` or `"uefi"` for target semantics. Choose the matching goal separately. |
| `native.imports32@1` | x86 C imports, e.g. `"abs=msvcrt.dll"` |
| `native.imports64@1` | x64 C imports, e.g. `"abs=libc.so.6"` |
| `native.subsystem@1` | `"console"` by default. Use `"windows"` for a Windows GUI executable. |
| `native.debug@1` | `"1"` emits local symbols in ordinary x64 programs and libraries. `"0"` is the default. |

For supported x64 images, stack-unwind data is available with symbols off. Enabling symbols exposes private function names in PE COFF or ELF symbol tables. Disable this setting for distribution if internal names should remain private. This preview does not emit PDB files or mappings from machine instruction addresses to source lines.

## 5. Shared libraries and the C ABI

The CLI templates `library32` and `library64` both use the `library` preset for the host OS. Each exports `Evaluate`, which returns `42` for `40`. The helper `increment` stays private. The loading process must match the library's width. Use the `.m3d` package in section 7 to dispatch both widths from one deliverable.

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

### Export an API

Save the following files in the engine directory. `export` sets the public name. A `hidden` function stays internal. Shared libraries require at least one export and need no `main`. Exports use `cdecl` on x86 and the Win64 or System V AMD64 ABI on x64. They support scalars and same-process pointers. Public signatures exclude `ref` parameters and structures passed or returned by value.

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

### External libraries and callbacks

Save the following source as `foreign.mica`. The system C runtime supplies `abs`. The `callback` declaration describes a function pointer. The expressions `&abs` and `&plus` refer to an imported function and a local function respectively. All four builds should return exit code 42.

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

- Separate mappings with commas, for example `abs=libc.so.6,sqrt=libm.so.6`. Supply filenames only and declare each symbol in the source. A repeated mapping, unknown symbol, path or mismatched library extension produces `E_NATIVE_IMPORT`. Supply libraries of the correct width at runtime and match the actual parameter types, result type and calling convention.
- C is the default calling convention. On Windows, use `extern "stdcall"` for imports and `callback WinStep = "stdcall" i32(i32);` for a callback type. Mark its local target `stdcall` too. On Windows x86, the `stdcall` callee removes the arguments. Windows x64 uses the unified Win64 ABI. When cross-compiling for Windows, set `--value target.os@1=windows`. Linux targets reject active `stdcall` declarations.
- A function pointer is valid only in its process while its image remains loaded. Before unloading an old generation, stop callbacks and wait for threads using its addresses to finish. Use the fixed-width interfaces in section 7 for calls between widths.

Linux programs without dynamic imports are static PIEs. Dynamically linked x86 programs require `/lib/ld-linux.so.2`. Dynamically linked x64 programs require `/lib64/ld-linux-x86-64.so.2`. Both use `$ORIGIN` to search beside the image.

To keep the import map in a project, save this as `foreign.mica3.json` beside `foreign.mica`. On Linux, replace `msvcrt.dll` with `libc.so.6`. The mapped library is required when the resulting program starts.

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

### Link x64 objects and archives

Alternatively, build `twice.mica` as a Mica MNO1 object and link it into this program. Declare the exact case-sensitive export name and match all parameter and result types.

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

**Rebuild every object for each target OS.** A `.mobj` already contains the platform choices and layout decisions made at compile time. Explicit `target.os@1` selection writes a `TOS1` tag. The linker checks each tagged object, including archive members, against the requested OS or the host OS if omitted. Merged objects inherit the tag. The final PE or ELF writer checks it again. A mismatch produces `E_TARGET_OS`.

Legacy untagged objects are accepted, but their original target OS cannot be inferred. Keep Windows and Linux objects separate. MNO1 provides no cross-OS or cross-format ABI guarantee. DLL, SO, COFF and ELF files cannot serve as MNO1 input.

The x86 object formats M32A, M32B and M32C cover plain code, relocatable data and dynamic imports. The following example retains the original x64 MNO1 archive workflow. See section 3 for standard .lib and .a archives.

Use `--input native.library64@1=FILE` for one trusted MNO1 object or one MLA1 archive. Alternatively, repeat `--archive native.library64@1=FILE` to include 1–256 separate objects in the current build. This example reuses `twice.mobj` from the previous step, adds a library that calls `Twice`, then builds a program that calls the second library's `Answer`. Expect exit code 42.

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

To reuse the archive, request the supplied `native.library64@1` as the output. The first command packages the files in order and still requires a source argument. The second reads the archive, validates objects and symbols, and links the program.

```powershell
.\bin\mica.exe build app.mica --modules modules --goal native.library64@1 --archive native.library64@1=answer.mobj --archive native.library64@1=twice.mobj -o math.mla
.\bin\mica.exe build app.mica --modules modules --goal native.pe64@1 --value target.os@1=windows --input native.library64@1=math.mla -o math.exe --executable
```

```sh
./bin/mica build app.mica --modules modules --goal native.library64@1 --archive native.library64@1=answer.mobj --archive native.library64@1=twice.mobj -o math.mla
./bin/mica build app.mica --modules modules --goal native.elf64@1 --value target.os@1=linux --input native.library64@1=math.mla -o math --executable
```

Static linking includes every member. Members can call each other recursively in any archive order. Imports must resolve to a unique export in another member. Libraries cannot depend on the main program. Static imports accept numeric and Boolean scalars and may return `void`. Libraries cannot contain persistent `state`. The primary source owns the entry, exports and persistent state. Archives cannot nest. The archive and output are each limited to 64 MiB, with at most 8192 merged function definitions. Invalid object data produces `E_OBJECT`. Duplicate exports, missing definitions and mismatched signatures produce `E_LINK`.

## 6. Hot reload in a single-width host

A reloadable program is a DLL or SO for a host process of the same width. The host calls `mica3_live_main`. Generate the image, interface and state description from the same source, target OS and width. For a reloadable library, use source with an `export` and the `hot.shared@1` binding from section 3. The examples build x64 first and x86 second. An x86 image requires a 32-bit host process.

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

The image exposes `mica3_state_schema`, `mica3_state_read` and `mica3_state_write`. A compatible host can match fixed-width integers, Booleans and their fixed arrays and structures by field path, type and width. Raw addresses stay out of snapshots. Type changes and deleted fields require explicit migration. The CLI emits files. An external host watches for changes, checks compatibility, switches versions and migrates state.

On x86 and x64, each generation owns a separate block of fixed-layout persistent storage. In this example `view` aliases `total` within the same generation. A reload transfers the value once, with no extra snapshot field for the alias. Dynamic arrays and slices remain local to a call.

```mica
state heap i32 total = 40;
state ref i32 view = total;
export i32 advance() {
    view += 2;
    return total;
}
```

## 7. Bidirectional 32-bit and 64-bit calls

The CLI's `native-dual` template offers `native64` and `native32`. Both package a manifest and two native workers in a single `.m3d` file. The entry follows 64 → 32 → 64 under `native64` and 32 → 64 → 32 under `native32`. A `domain(auto)` function uses the opposite width from the primary target. Unmarked functions use the primary width. A `closed` call chain must stay in its domain.

Use `domain(32)` or `domain(64)` for a fixed width. If you already created `Dual` from the README, skip the `new` step.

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

Both runs should print JSON with `"result":42` and `"crossings":2`. The CLI exits with status 0 on success. It invokes `main` by default. Use `--call` with a case-sensitive export alias. The template exports only `Evaluate` and uses its pointer inside the originating worker. Pass Booleans as `true` or `false` and floats as finite decimal values. A `void` result appears as JSON `null`.

**Run only trusted local packages.** The CLI, host library and packaged workers suffice for `run`. It needs no `--modules`, Python or compiler. Workers start on demand in a temporary directory and are cleaned up at exit. They run with the current user's permissions. The system loader cannot load a `.m3d` as a DLL or SO. Build a separate package on each OS.

### Transfer state in a single invocation

Replace `Dual/main.mica` with this source and use the first command below to build `before.m3d`. Change `home+=1` to `home+=2` and `away+=2` to `away+=3` before running the last two commands.

```mica
state i32 home=40;
domain(auto) state i32 away=-1;
export i32 step(){home+=1;return increase(home);}
domain(auto) hidden i32 increase(i32 n){away+=2;return n+away;}
```

```powershell
.\bin\mica.exe build Dual --preset native64 --modules modules -o before.m3d
# Edit Dual/main.mica and save the two changes now.
.\bin\mica.exe build Dual --preset native64 --modules modules -o after.m3d
.\bin\mica.exe run before.m3d --reload after.m3d --call step
```

```sh
./bin/mica build Dual --preset native64 --modules modules -o before.m3d
# Edit Dual/main.mica and save the two changes now.
./bin/mica build Dual --preset native64 --modules modules -o after.m3d
./bin/mica run before.m3d --reload after.m3d --call step
```

Place `--reload` before `--call`. The first version returns `42` and leaves `41` and `1` in the two domains. The updated code restores both values, then increments them to `43` and `4`. The JSON includes `"previous":42` and `"result":47`. State lasts until this command exits.

### Persistent dual-width session

With both packages from the previous example, start `.\bin\mica.exe live before.m3d` on Windows or `./bin/mica live before.m3d` on Linux. No Python is required. Read the initial response and check for `ok` set to `true` and `generation` set to `1`. Send the following requests in order to the same process, reading one response after each line. Standard input and output use UTF-8 JSON Lines. Ordinary request lines are limited to 65,536 bytes. A restore request may use up to 3 MiB. Response lines can be longer.

```jsonl
{"op":"call","name":"step","args":[]}
{"op":"reload","file":"after.m3d","expected":1}
{"op":"call","name":"step","args":[]}
{"op":"rollback","expected":2}
{"op":"call","name":"step","args":[]}
{"op":"status"}
{"op":"close"}
```

| Operation | `generation` | `result` | `home` | `away` |
|---|---:|---:|---:|---:|
| First call | 1 | 42 | 41 | 1 |
| Call after reload | 2 | 47 | 43 | 4 |
| Call after rollback | 3 | 45 | 42 | 3 |

The last two columns illustrate the state behind the result. Rollback restores the old code and the pre-update snapshot `(41, 1)`. The original `step` adds `(1, 2)`, yielding `42 + 3 = 45`. The generation number always increases. Both `reload` and `rollback` switch versions. A subsequent `call` invokes the application code.

- Omit `name` in a `call` to invoke `main`. Supply `args` as an array of strings, including quotes around integers. For `dual64.m3d` from the start of this section, send `{"op":"call","name":"Evaluate","args":["40"]}`. A successful call returns `result`.
- The CLI does not watch files. Build the next package and request `reload`. Switching requires a compatible interface and successful state migration. One rollback is available. Without a previous generation, `rollback` returns `E_HISTORY`. Both operations accept an optional positive integer `expected` for the current generation. A stale value returns `E_STALE`.
- Every response contains `ok` and `generation`. Successful responses include cumulative `stats` for the current generation with `starts` by width (`"32"` and `"64"`), `calls`, `failures` and `crossings`. Read `error.code` on failure. After a failed cross-domain execution, workers restart as needed and restore the last successful snapshot. Ordinary globals are reinitialized. Declare durable values as `state`.

### Dual-width rules

| Rule | Description |
|---|---|
| OS | Workers start as needed. These examples require WOW64 or Linux IA32 execution support. |
| Transport | Up to 16 fixed-width integer, Boolean or floating-point arguments. The result can also be `void`. |
| Local | Pointers, `ref`, native-width integers, records and arrays stay in one domain. |
| State | Snapshots hold fixed-width integer and Boolean fields, including fixed-layout `state heap`. A `state ref` shares its original field. Changing an existing field's path, width or type produces `E_STATE`. New fields use their defaults. |
| ABI | Changing the primary width, entry or exported signatures produces `E_ABI`. |
| Exceptions | `throw` and `catch` work across domains, including nested calls. An unhandled user exception produces `E_UNCAUGHT`. |
| Limits | Up to 256 Mica calls per worker, subject to a 256 KiB stack budget. The dispatcher allows 64 nested requests. Native dual-width workers exclude external function imports, platform callbacks and indirect calls. |

## 8. Inspecting a build and fixing errors

### Start with the symptom

| Symptom | First check |
|---|---|
| The shell cannot find `mica` | From the kit root use `.\bin\mica.exe` or `./bin/mica`. On Linux, restore execute permission with `chmod +x ./bin/mica` if necessary. |
| The CLI starts but cannot load modules | Use `bin` and `modules` from the same release and platform. Run `catalog` from section 1 and inspect `rejected`. If working in your project directory, point `--modules` to the kit's actual modules directory. |
| JSON appears but no window opens | Check the file specified by `-o`. `build` writes files. Launch a console program directly, load a DLL or SO from a matching process, or invoke a `.m3d` with `mica run`. |
| Changes have no effect | Save the file, check `entry`, `sources` and the preset, then verify that `build` exited with 0 before launching the exact file you just named. |
| The example returns 42 and my script reports a failure | The sample intentionally returns a nonzero exit status. Check the compiler's own status first, then read the application's exit code as shown in section 1. A successful `mica run` exits with 0 and gives the function's answer in JSON `result`. |
| The file exists but the OS cannot start it | Check the OS, PE or ELF format and architecture. On Linux check execute permission and the dynamic loader. Renaming a file leaves its target and width unchanged. |

### Inspect a plan, types and exports

`catalog` lists installed modules and rejected entries. `plan` resolves provider dependencies without compiling source or validating import mappings. `build` writes the requested file and reports a plan on stdout. On failure inspect `error.code` and `error.message` in the JSON on stderr.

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

The final command uses `Math64` from section 5. `--input KIND=FILE` reads binary data from a file, `--value KIND=TEXT` sends UTF-8 text and `--archive KIND=FILE` groups files in MLA1 format. Use these flags only with `build`. Only `--archive` may repeat a kind. `source@1` is reserved for the entry source.

### Inspect layout and platform-specific names

These commands inspect the starter from section 1. Open the two JSON outputs and look at `warnings`. Expect both arrays to be empty for the original example. To inspect an existing project while keeping its sources and target settings, add a single `--sidecar` to a working build command for the chosen preset. Each invocation supports one additional output.

```powershell
.\bin\mica.exe build Hello/main.mica --modules modules --goal layouts@1 -o layouts.json --sidecar platform.names@1=names.json
```

```sh
./bin/mica build Hello/main.mica --modules modules --goal layouts@1 -o layouts.json --sidecar platform.names@1=names.json
```

- `W_LAYOUT_WIDTH` identifies changes to size, alignment or offsets in a record or array. Compare `size32`, `size64` and `fields`. By default, warnings focus on declarations in use. Include unused declarations with `--enable mica.strict-widths` for raw sources or add that extension to the project's preset.
- `W_PLATFORM_NAME` means a name can denote a type on one OS and a value on another. For example, `T * p;` could declare a pointer or multiply two values. Check the intent on both targets. Write `T* p = nullptr;` for an explicit pointer declaration. When you intend a difference, mark the relevant conditional variable or function with `allow(platform_name)` to keep the warning active elsewhere.

### Look up a diagnostic

| Diagnostic | What to check |
|---|---|
| `E_PROJECT_EXISTS` | Choose a new directory or build the existing project. |
| `E_PROJECT_PATH` | Check the manifest and source files. Use distinct relative paths with forward slashes inside the project. Avoid symlinks, hard links and junctions. |
| `E_OUTPUT` | Create the writable parent directory first. Keep primary, sidecar and input paths distinct. On Windows close programs holding the output open. |
| `E_PRESET`, `E_GOAL` | Check the requested names in the selected manifest. |
| `E_PROJECT_OPTION` | Put member files, bindings and extensions in the manifest. The CLI accepts registered values. A nonempty `diagnostics` array needs Studio's project service. |
| `E_SUBSYSTEM` | Use the Windows subsystem only for Windows GUI targets |
| `E_TARGET_OS` | Match target, file format and every linked object's OS. |
| `E_NATIVE_PLATFORM` | Set the matching `target.os@1` explicitly for cross-compilation of platform-sensitive source. |
| `E_CONST` | Preserve read-only qualifiers or use a writable array. |
| `E_POINTER_DOMAIN` | Keep the pointer in its original worker. Pass the fixed-width value across domains. |
| `E_NATIVE_DOMAIN`, `E_CLOSED` | Use fixed-width scalars for cross-domain calls. Check that every call reachable from a `closed` function stays in its domain and has a known target. |
| `E_NATIVE_IMPORT` | Match every mapped symbol, filename, width and ABI to its declaration. |
| `E_DEBUG` | Check the string value of `native.debug@1`. Remove an explicit `"0"` when requesting `native.symbols@1`. |
| `E_ABI`, `E_STATE` | Keep the primary width, exports and existing snapshot fields compatible with the active version. |

If the CLI cannot load its host library or modules, copy the complete platform folder again. If an x86 program fails to start, check OS support for 32-bit execution and the runtime libraries required by its imports. Running a cross-compiled file on the development machine only works when the target OS and ABI are supported there.

## Restore confirmed dual-width state

Start a fresh `mica live` session with the same package version and send a single `restore` before the first call. Set `expected` to 1 and copy `target`, `schema` and `fields` from the last complete status response. Preserve the order, width, type and string value of every field. The client must check source and package identity. A successful restore starts at generation 1 with fresh statistics and no rollback history. Never replay an interrupted call that might already have produced side effects.

The `mica3-live32` and `mica3-live64` binaries in `bin` serve Studio’s shared-library sessions. On Windows they have the `.exe` suffix. The 32-bit Linux helper needs the 32-bit loader and libc. Use trusted projects only.
