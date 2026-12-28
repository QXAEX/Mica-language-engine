# Mica 原生系统 · UEFI x64

**Mica Studio · Mica Engine 3.0.0-native-preview.6**

[English](#english)

**Windows 和 Linux 是开发机可选的两个操作系统。原生系统是第三类运行目标。** 选择原生系统后，Mica 会生成可由 x64 UEFI 固件直接加载的独立应用。应用运行时不需要 Windows、Linux、Studio 或 Mica 运行器。示例把计算结果写到固件控制台，然后返回固件。

| 运行目标 | 入口 | 由谁启动 |
|---|---|---|
| Windows | `main` | Windows 加载 EXE，窗口和控制台使用不同的子系统 |
| Linux | `main` | Linux 加载 ELF |
| 原生系统 · UEFI x64 | `efi_main` | 固件加载 `EFI/BOOT/BOOTX64.EFI` |

## 在 Studio 中创建和导出

1. 按 **Ctrl+N**，先选目标平台 **原生系统 UEFI**，再选 **固件应用**。该平台只支持 x64，不提供双位宽调用。
2. 输入工程名，例如 `HelloFirmware`。在“项目位置”选择父目录，确认项目根目录。预览中的文件名始终为 `BOOTX64.EFI`，与工程名无关。多个固件项目应使用不同的输出目录，以免同名文件冲突。
3. 创建后工具栏默认为 **Debug、x64**。按 **Ctrl+Shift+B**，选择“项目 → 打开输出目录”。默认生成 `bin/uefi/Debug/x64/BOOTX64.EFI` 和 `BOOTX64.EFI.mdbg.json`。选择 Release 后，默认生成 `bin/uefi/Release/x64/BOOTX64.EFI`。自定义路径见“项目 → 项目属性…”中的“实际目录”。F5 无法直接启动该应用，Studio 不会修改引导设置。
4. 在独立测试虚拟机中，选择兼容的 x64 UEFI 固件，将含有 `EFI/BOOT/BOOTX64.EFI` 的 FAT 介质挂为只读启动介质，无需系统盘。示例显示 `Mica UEFI 42` 后退出。部分固件会很快返回启动菜单。

## 使用独立引擎

在所选平台的 Engine 根目录运行以下一组命令。命令行模板 `uefi64` 使用 `firmware` 预设。已有此预设的工程可继续使用。目标路径为当前目录中的文件。

**Windows PowerShell**

~~~powershell
.\bin\mica.exe new HelloFirmware --template uefi64
.\bin\mica.exe build HelloFirmware --preset firmware --modules modules -o BOOTX64.EFI
~~~

**Linux**

~~~sh
./bin/mica new HelloFirmware --template uefi64
./bin/mica build HelloFirmware --preset firmware --modules modules -o BOOTX64.EFI
~~~

对于 **Studio 新建** 的固件项目，使用 `Debug-x64` 或 `Release-x64` 预设。例如 Linux 上项目目录为 `StudioFirmware` 时，按需选择以下命令。启动介质只需放入 EFI 文件，符号文件留在开发机。

~~~sh
./bin/mica build StudioFirmware --modules modules --preset Debug-x64 -o BOOTX64.EFI --sidecar native.symbols@1=BOOTX64.EFI.mdbg.json
./bin/mica build StudioFirmware --modules modules --preset Release-x64 -o BOOTX64.EFI
~~~

## 编程接口

`platform(uefi)`、`platform(windows)` 和 `platform(linux)` 可用在同一份源码中。没有限定平台的函数可复用。下面的例子分别选择宿主程序入口或固件入口。

~~~mica
u64 answer() { return 6u64 * 7u64; }

platform(windows,linux) i32 main() { return i32(answer()); }

platform(uefi) extern "C" u64 EfiOutputString(void* table, const u16* text);
platform(uefi) extern "C" u64 EfiOutputUnsigned(void* table, u64 number);

platform(uefi) u64 efi_main(void* image, void* table) {
    EfiOutputString(table, u"Mica UEFI ");
    EfiOutputUnsigned(table, answer());
    return EfiOutputString(table, u"\r\n");
}
~~~

- 工具包通过 `native.uefi64@1` 选择映像生成器，通过 `target.os@1=uefi` 选择系统语义。两者要一致。生成的映像为 PE32+、机器类型 AMD64、子系统 EFI_APPLICATION（10），无宿主动态导入。
- 固件向入口传入映像句柄和系统表，返回值为 64 位 EFI_STATUS。输出函数通过系统表的 ConOut 写入 UTF-16 文字和十进制无符号整数。这里的 `extern "C"` 是编译器支持的固件接口，不加载动态库。
- 仅支持 x64 UEFI 应用。它依赖固件提供的服务，返回后由固件继续执行。当前没有提供完整操作系统、接管引导服务后的内核环境、传统 BIOS 入口、UEFI 驱动或任意固件 API 封装。宿主堆、进程参数、DLL/SO 导入、双域工作进程、普通调试和热重载不可用。
- 默认产物未签名，固件信任策略可能拒绝启动。建议在隔离的测试虚拟机中验证。不要替换已有系统盘上的启动文件。

## English

Choose **原生系统 UEFI** as the target platform in the new project wizard, then **固件应用** (firmware application). Studio and Engine run on Windows or Linux. The resulting x64 UEFI application runs under firmware without either host operating system, Studio, or a Mica runner.

Select the parent folder under **项目位置** and confirm the project root. Each firmware project uses the filename `BOOTX64.EFI`, so choose separate output folders. Press **Ctrl+Shift+B** and choose **项目 → 打开输出目录** (Project → Open output folder). The default `Debug-x64` build writes `bin/uefi/Debug/x64/BOOTX64.EFI` and a sibling `BOOTX64.EFI.mdbg.json`. The default `Release-x64` build writes `bin/uefi/Release/x64/BOOTX64.EFI`. Check any custom paths in **项目 → 项目属性…** (Project → Project properties). The CLI template and existing projects using `firmware` keep that preset. The commands above show both CLI workflows from your installed Engine root.

F5 cannot launch this target. For a virtual test, present a read-only FAT volume containing only `EFI/BOOT/BOOTX64.EFI` to an isolated x64 UEFI guest with no OS disk. Leave the symbol file on the development machine. The sample prints `Mica UEFI 42` and returns to firmware.

The `uefi64` template pairs the `native.uefi64@1` image writer with `target.os@1=uefi`. Use `platform(uefi)` to select firmware declarations alongside `platform(windows,linux)` and common code. The entry receives an image handle and a system table and returns an EFI_STATUS. The two supported output functions use the firmware console for UTF-16 strings and unsigned decimal integers. The PE32+ image uses subsystem 10 and has no OS imports.

This preview targets UEFI applications only. It provides no legacy BIOS boot path, operating system kernel, post-boot-services runtime, UEFI drivers, general-purpose firmware bindings, hosted heap, process arguments, dynamic libraries, dual-width workers, desktop debugging or live reload for this target. Firmware trust policy may reject unsigned binaries. Use an isolated test VM and leave existing system boot files intact.
