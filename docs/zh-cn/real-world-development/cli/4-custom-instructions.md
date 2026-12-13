---
title: "练习 4 - 使用自定义指令引导 Copilot"
description: "探索存储库指令，添加文档规范，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，就应让 Copilot 可以获取该指导。[指令文件][instruction-files]不仅描述需要什么代码，还描述代码应如何组织。既然已经构建筛选功能，接下来将探索 Copilot 使用的指令、添加文档标准，并将其应用于代码。

在本课中，你将：

- 了解存储库指令和路径限定指令文件如何传递给智能体。
- 更新指令文件以确保遵循编码标准。
- 查看指令文件对代码的影响。

## 场景

作为一家优秀的开发团队，Tailspin Toys 制定了一套开发实践指南和要求，包括：

- 注释应说明意图和不明显的决策，而不是重复代码。
- `db/` 和 `src/lib/` 中的导出函数应通过 TSDoc/JSDoc 说明用途、参数和返回值；存在可注入的 `db` 参数时也应包含。
- 可复用的 Astro 组件应说明 `Props` 契约，相关代码变更时注释应保持最新。
- 保留现有的格式化和 lint 指导。

通过指令文件，可确保 Copilot 获得符合上述实践所需的信息。

## 指令文件

自定义指令允许你向 Copilot 提供上下文和偏好，帮助它理解编码风格和需求。这是一个强大功能，可帮助你获得更相关的建议和代码片段。你可以指定首选编码约定、库，甚至希望包含的注释类型。指令可以用于整个存储库，也可以用于特定文件以提供任务级上下文。

指令文件有两种：

- `.github/copilot-instructions.md`：单个指令文件，每次为存储库向 Copilot 发出请求时都会发送。
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务提供指南。

> [!NOTE]
> 不同环境支持的指令格式和功能可能有所不同。依赖特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 在项目中探索自定义指令文件

为帮助开始，starter 项目中已包含一组指令文件。先探索现有文件，再进行修改并观察影响。

1. 返回你的 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览该文件，了解项目简介及编码指导。这些指令适用于此存储库中与 Copilot 的所有交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意其中有针对 Astro 文件、Drizzle 数据层、测试等的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段；它指定的 glob 决定指令适用于哪些文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，注意其中指向其他指令文件和现有项目文件的链接。这让你可以将较大的指令集拆分为较小的可复用文件，并让 Copilot 参考示例。

## 更新指令文件以符合团队要求

现有文件是良好的起点，但仍有遗漏。让我们修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到标题为 **Code formatting guidance** 的部分，通常位于第 35 行左右。
2. 将以下内容作为最后一个项目符号添加：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指导

Copilot CLI 会在对话开始时加载存储库指令。保存更新后的指令后，退出并恢复筛选对话，让 Copilot 在保留功能上下文的情况下应用新指导。

1. 如果筛选对话仍处于打开状态，输入 `/exit`关闭对话。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的存储库根目录中恢复保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话，并确认已检出 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并阅读已更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认它们准确解释了代码。

## 总结和后续步骤

你了解了 Copilot CLI 如何从指令文件获取上下文，并将新的标准应用于功能。具体来说，你：

- 了解了存储库指令和路径限定指令文件如何传递给智能体。
- 更新了指令文件以确保遵循编码标准。
- 查看了指令文件对代码的影响。

接下来，你将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot：指令文件集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
