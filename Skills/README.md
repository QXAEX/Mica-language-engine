# Mica AI Skills

**Mica Engine · Mica Studio · Native Preview 6** · `3.0.0-native-preview.6`

## 中文

**想知道 Mica 能做什么？**　先试[八个改一行的实验](mica-dev-zh/references/playbook.md)，再试[局中换规则和双位宽互调](mica-dev-zh/references/runtime.md)。给 AI 一个明确的效果和验收条件，例如“战斗记录编辑器里，红方和蓝方的血量分别记为 90 和 60。编辑红方时选中了蓝方那一行，保存时仍要把红方的记录减 12。先预测两行的值，再写代码并说明引用何时有效”。

**普通聊天 AI**　直接提交 [Mica.zh-CN.md](Mica.zh-CN.md)，内含 Skill、语法速查、可编译示例、项目与执行域说明。随后附上当前需求、编译目标和相关代码，注明是 Mica Preview 6。支持调用工具的 AI 可使用本机许可范围内的编译器复核。只有文本上下文时，请让它标明未验证的内容。

**支持 Skill 目录的 AI**　复制 `mica-dev-zh` 整个目录并保留 `references/`。只复制入口会缺失示例与语法细节。

[中文 Skill](mica-dev-zh/SKILL.md) 和 [English skill](mica-dev-en/SKILL.md) 面向使用 Mica Engine 或 Mica Studio 开发应用的 AI 编程助手。两份内容覆盖同一套开发方式。日常使用时，选一种语言即可。

本版起，工具包中的编译器路径固定为 Windows 的 `bin/mica.exe` 和 Linux 的 `bin/mica`。更新已有脚本时仅修改编译器路径，保留 `.mica3.json` 清单与宿主组件原名。

### 在 Codex 中使用

1. 把整个 `mica-dev-zh` 文件夹复制到项目的 `.agents/skills/` 下，得到 `.agents/skills/mica-dev-zh/SKILL.md`。希望所有项目都可使用时，复制到用户目录下的 `.agents/skills/`。也可以只在当前对话里交给助手阅读。
2. 让助手重新发现可用 Skill。若当前客户端没有刷新，重新打开会话。确认列表中有 `mica-dev-zh`，再输入 `$mica-dev-zh` 和任务。
3. 告知助手工程根目录、目标平台和工具包位置。单独使用 Engine 时选择含 `kit.json` 的平台目录。使用 Studio 时通常选择 `kits/core`。先核对 `kit.json` 和工程清单。
4. 让助手区分生成、实际运行和未执行的步骤。构建目录、系统权限及执行环境以你的项目约定为准。Skill 是指导文件，不会安装编译器、自动运行项目或上传代码。

可以这样开始

> $mica-dev-zh 请分析这个 Mica 工程可用的配置，使用本机 Debug x64 生成到独立目录。说明生成了哪些文件以及怎样确认它们的目标位宽。暂时不要运行程序。

## English

**What can Mica do?**　Start with [eight one-line experiments](mica-dev-en/references/playbook.md), then [change a live scoring rule and cross widths](mica-dev-en/references/runtime.md). Give the assistant a concrete result to check. Try asking “A battle log editor records 90 health for Red and 60 for Blue. I start editing Red, then select Blue’s row. Saving should still subtract 12 from Red’s record. Predict both values, write the code and explain how long the reference stays valid.”

**Chat assistants**　Attach [Mica.en.md](Mica.en.md). It combines the skill, syntax, working examples and project and domain rules. Include the task, target and relevant code and identify Mica Preview 6. Tool-enabled assistants can check results with a permitted compiler. Ask text-only assistants to label anything unverified.

**Skill-aware assistants**　Copy the complete `mica-dev-en` folder, including `references/`. The entry file alone omits detailed syntax and examples.

The [English skill](mica-dev-en/SKILL.md) and [Chinese skill](mica-dev-zh/SKILL.md) cover the same workflow for AI assistants developing applications with Mica Engine or Mica Studio. Pick one language to avoid duplicate suggestions.

From this release onward, the stable compiler paths inside a kit are `bin/mica.exe` on Windows and `bin/mica` on Linux. For older scripts, update only the compiler path. Keep existing `.mica3.json` manifests and host component names.

### Using the skill in Codex

1. Copy the complete `mica-dev-en` folder to the project's `.agents/skills/` directory. The result should be `.agents/skills/mica-dev-en/SKILL.md`. For all projects, use `.agents/skills/` under your home directory. Alternatively, share the file in one conversation.
2. Refresh skill discovery or reopen the session if necessary. Check that `mica-dev-en` appears in the list. Invoke it with `$mica-dev-en` followed by the task.
3. Identify the project root, target system and kit location. Use the Engine platform folder containing `kit.json` or Studio's `kits/core` by default. Check `kit.json` and the project manifest first.
4. Ask for a distinction between built, executed and skipped targets. Follow your project's rules for output paths, permissions and execution environments. The guide itself installs no compiler, launches no program and uploads no code.

An example request

> $mica-dev-en Inspect the available presets, build a local Debug x64 target in a separate folder and explain how to confirm its machine width. Leave execution for later.
