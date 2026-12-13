---
title: "练习 2 - 添加星级评分：快速入门"
description: "使用 Copilot CLI 对游戏卡片进行小幅修改，在转发浏览器中审查，并合并第一个拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

既然你已经安装 Copilot CLI 并尝试过一次对话，现在可以对项目进行第一次修改了。保持改动很小：游戏数据中已有星级评分，但首页的游戏卡片尚未展示。你将请智能体显示该评分、审查更改，并合并第一个拉取请求。

在本课中，你将：

- 在功能分支上发起一次专注的 Copilot 对话。
- 请智能体对项目进行小幅修改。
- 使用 `/diff` 审查更改。
- 运行应用，并在转发浏览器中确认修改。
- 打开并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以有星级评分，该评分已在游戏详情页中显示。首页的游戏卡片目前只显示标题、类别、发行商和描述。作为热身练习，你将让智能体在每张卡片上显示现有评分——这是一次微小且独立的改动，适合第一次会话。

## 对话剖析

**对话**是在使用 Copilot CLI 处理任务时与智能体交互的方式。与 Copilot app 不同，普通的 CLI 对话使用终端中当前检出的存储库和 Git 分支，而不会创建专用 worktree。保存的对话可以稍后继续讨论，而文件和分支仍是磁盘上的普通 Git 状态。

对话中会看到三项内容：你的提示和智能体的响应、智能体探索及编辑文件时的工具活动，以及可通过 `/diff` 检查的更改。

## 开始对话并请求修改

让我们开始一次新对话来实现功能。

1. 返回你的 Codespace。
2. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果尚未启动 Copilot，请运行：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 启动新会话，并按 <kbd>Enter</kbd>。
5. 使用以下提示请求修改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于显示游戏详情的文件并创建必要代码。你现在已经使用 Copilot CLI 添加了一个新功能！

## 审查差异

所有 AI 生成的更改在合并前都应审查，即使改动很小。让我们在 Copilot CLI 中检查这些更改。

1. 输入 `/diff` 并检查每个已更改的文件。
2. 确信卡片存在评分时会显示数字评分，`starRating` 为 `null` 时会显示 `No rating yet`。
3. 确信测试覆盖了上述两种状态。
4. 审查 Copilot 运行的检查结果，并请它修复任何失败。
5. 审查完成后，按 <kbd>Esc</kbd>退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 的结果具有概率性，并非确定性的。应审查行为，而不是期望完全相同的实现。

## 检查更改

当然，我们不应只阅读代码并假设它能正常工作。让我们请 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检查更新后的界面。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **在浏览器中打开**。
3. 确认游戏卡片按满分 5 分显示评分。
4. 返回 Copilot，请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 打开并合并第一个拉取请求

功能已创建！现在该创建拉取请求（PR）并合并新代码了。

1. 请默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。创建 PR 时，Copilot CLI 会推送现有提交并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux）并选择 Copilot CLI 显示的 URL，以打开 PR。
4. 审查已更改的文件和检查结果。
5. 准备就绪后，选择 **合并拉取请求**，然后确认合并。
6. 返回你的 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！你已使用 GitHub Copilot CLI 完成了第一次修改并交付！具体来说，你：

- 在功能分支上发起了一次专注的 Copilot 对话。
- 指示智能体修改游戏卡片。
- 使用 `/diff`审查更改。
- 在转发浏览器中运行并查看星级评分。
- 打开并合并了第一个拉取请求。

接下来，你将[从筛选议题出发并使用 Plan 与 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
