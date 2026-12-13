---
title: "练习 8 - 创建并合并功能 PR"
description: "一起审查筛选功能、指令、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、质量保证（QA）配置和测试都已保存在同一个分支上。现在可以一起审查并打开拉取请求。星级评分 PR 是你亲自合并的；这次将允许 **Agent Merge** 管理流程。

> [!NOTE]
> 通常应将功能、指令更新、技能更新和 QA 智能体拆分为多个 PR。为简化研讨会，你把完整筛选和质量工作流放在同一个对话和分支中，全部工作都进入此 PR。

在本课中，你将：

- 了解 Agent Merge 及其如何自动化合并生命周期。
- 检查完整功能更改和验证证据。
- 创建筛选 PR。
- 完成审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

整个筛选工作流中，你使用 Copilot 规划、实现和验证功能。Tailspin Toys 希望自动化剩余的 PR 工作，同时让开发者掌握合并授权。

## 介绍 Agent Merge

**Agent Merge** 可自动化完成拉取请求合并所需的剩余工作。启用后，Copilot 会处理阻止 PR 的问题：修复失败的持续集成（CI）检查、回应审查意见，并在需要时 rebase；随后，在存储库允许的情况下启用 GitHub 自动合并。

此前你亲自选择了 **Merge pull request**。Agent Merge 可以接手这项职责。先审查工作并确认其已就绪，再启用 Agent Merge。

## 使用 Agent Merge 管理 PR

代码已全部创建，下面一起审查、创建 PR，并让 Agent Merge 管理其余流程。

1. 返回你的 Codespace。
2. 输入 `/agent`打开智能体对话框。
3. 从选项列表中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 使用 `/pr create`创建新 PR。
5. 使用 `/pr agentmerge` 激活 Agent Merge。
6. Copilot 会监控 PR 上的持续集成流程。一切成功后，它会执行合并。
7. 确信看到类似“PR #14 was squash-merged successfully”的 Copilot 消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需批准、分支保护、合并队列、存储库设置或缺失的权限。如果流程受阻，请阅读报告原因，并在存储库允许时手动完成已审查的合并。

## 总结和后续步骤

你已自动化开发流程中的多个环节，包括生成代码、测试和验证代码，以及现在的拉取请求流程。你：

- 了解了 Agent Merge 及其如何自动化合并生命周期。
- 检查了完整功能更改和验证证据。
- 创建了筛选 PR。
- 完成审查后启用 Agent Merge，并确认 PR 已合并。

接下来，你将[探索更多有用的 Copilot CLI 斜杠命令][next-lesson]，用于管理上下文、模型、共享和可选云委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
