---
name: mica-dev-en
description: Show practical Mica feature combinations and develop .mica programs and .mica3.json projects in the Mica programming language with English guidance. Use Mica Engine or Studio to build projects, investigate type and width diagnostics, verify exports or test hot reload. Excludes Windows Mica backdrop effects.
---

# Develop applications in Mica

These commands target Mica Engine `3.0.0-native-preview.6`. Preserve an existing project's kit, presets and targets. If the version differs, consult the installed `USAGE.en.md` and the project's manifest.

## Start with the effect the developer wants

- For project ideas and feature combinations, use [eight one-line experiments](references/playbook.md). Pick one observable result, name the data owner and predict the outcome before and after the edit. Include a change the developer can try.
- For live updates or round trips between widths, use [the scoring labs](references/runtime.md). Distinguish direct in-process callbacks, fixed-width messages between processes and persistent state. Show a call trace or a state table. Label combinations that have yet to run together.
- For a plugin, distinguish a module within a project, a same-width shared library and a Mica dual-width package. Explain how that choice affects deployment. When the request is open, start with a concrete question. A battle log editor shows two characters’ recorded health values. If the user selects another row during an edit, which row should change on save?

## Choose a reference before writing code

- For `.mica` changes or reviews, consult the relevant section of the [language reference and complete examples](references/language.md). Check the exact Mica syntax even when it resembles C++. Avoid assuming standard libraries, preprocessing, generic constraints or platform APIs.
- For manifests, modules, platform declarations, widths, exports, external calls or state migration, use [projects and execution domains](references/targets.md). Keep multi-file examples in separate files. Treat independent examples as separate programs.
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
