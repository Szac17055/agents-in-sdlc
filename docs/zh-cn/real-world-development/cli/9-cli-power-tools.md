---
title: "练习 9 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与其他优秀的 CLI 工具一样，GitHub Copilot CLI 提供了许多斜杠命令来进行交互。这些命令公开高级功能、后台信息和更多配置选项。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令。下面再了解几个实用命令。

在本课中，你将：

- 使用 `/context` 和 `/compact`了解 Copilot 如何管理对话上下文。
- 使用 `/model`探索可用模型。
- 了解 `/share`如何导出或共享会话。
- 探索用于并行工作、worktree 和委派给云智能体的可选命令。

## 场景

核心 CLI 工作流已经完成。现在来看几个附加能力：管理上下文、切换模型、共享会话，以及选择性地委派工作给 [Copilot 云智能体][about-cloud-agent]。

## 探索 Copilot CLI 上下文

处理更大或更复杂的任务时，你可能会接近模型的最大上下文窗口。Copilot CLI 会在需要时自动压缩对话，也可以通过斜杠命令自行检查或压缩。

1. 返回 Codespace，并在存储库根目录启动 Copilot CLI（如果尚未打开）。
2. 输入：

   ```plaintext
   /context
   ```

3. 留意模型、当前令牌用量，以及上下文在系统指令、工具、消息和可用空间之间的划分。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context`并比较结果。如果对话本来就很小，变化可能不明显。

> [!NOTE]
> 上下文窗口填满时，Copilot CLI 会自动压缩。想主动选择压缩时机可使用 `/compact`。切换到无关任务并希望重新开始时，可使用 `/clear` 或 `/new`。

## 选择模型

不同模型各有优势，不同开发者也有不同偏好。Copilot CLI 可以列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型及用量信息。
3. 保持当前模型、选择另一个模型，或按 <kbd>Esc</kbd>关闭列表。

## 共享会话

团队合作并共享学习成果，能帮助每个人改进 AI 工具的使用方法。`/share`可以将会话导出为 Markdown 或 HTML 文件、创建可共享链接，或发布 GitHub gist。

1. 输入 `/help`并查看已安装版本中的 `/share`选项。
2. 如果希望共享此会话，请选择符合需求的目标，例如使用 `/share file`导出本地 Markdown 文件。
3. 在发送给他人或发布前，审查导出的内容。会话导出可能包含提示、响应和项目详细信息。

发布链接或 gist 为可选操作。不要发布团队无意共享的存储库或对话内容。

## 可选：扩展或委派

核心研讨会已经完成。Copilot CLI 还提供用于处理大型任务的命令：

- `/fleet`可将独立子任务分配给多个子智能体并行运行。
- `/worktree`可为另一项任务创建隔离的 Git worktree。
- `/delegate`可将任务发送给异步工作的 Copilot 云智能体，该智能体可能会打开拉取请求。

这些命令为可选项，因为它们可能创建额外的 worktree 或远程工作。尝试前，请先启动一个全新且边界明确的任务，并通过常规工作流审查结果。若想深入了解异步智能体工作，可继续学习[云智能体研讨会][cloud-workshop]。

## 总结和后续步骤

使用 Copilot CLI 中的斜杠命令，可以配置工具、共享会话，并了解后台运行情况。本课中，你：

- 使用 `/context` 和 `/compact`了解了 Copilot 如何管理对话上下文。
- 使用 `/model`探索了可用模型。
- 了解了 `/share`如何导出或共享会话。
- 探索了用于并行工作、worktree 和委派给云智能体的可选命令。

还有更多斜杠命令可供探索！接下来，让我们通过[复习所学内容][next-lesson]和一些继续学习的建议来结束旅程。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [上下文管理][context-management]
- [关于 Copilot 云智能体][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
