---
title: "练习 10 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义配置及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在一个连续的 Tailspin Toys 工作流中使用了 GitHub Copilot CLI。你：

- 准备 Codespace，安装 Copilot CLI，探索项目，并找到预置的筛选议题。
- 添加星级评分，在转发浏览器中审查结果，并手动合并第一个拉取请求（PR）。
- 从筛选议题出发，在 Plan 模式中确定方案，在 Autopilot 模式中构建，并在 Interactive 模式中审查。
- 使用自定义指令指导智能体，随后自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright 模型上下文协议（MCP）服务器，并用它在真实浏览器中探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整的筛选更改，并授权 Agent Merge 合并筛选 PR。
- 探索用于上下文、模型、会话共享和可选云委派的斜杠命令。

## 交付成果

研讨会包含两个 PR 里程碑，分别位于从更新后的 `main` 创建的分支上：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选和质量工作流：** 实现筛选功能，更新并应用指令，自定义 `quality-checks` 报告，创建 QA 配置，并添加相关测试。

从规划筛选功能到打开 PR，你始终使用了同一个对话和分支。我们将这些工作合并到一个 PR 中，以简化研讨会流程。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、自行浏览器检查，以及 Copilot 通过 MCP 进行的浏览器探索。`quality-checks` 技能运行单元测试、lint 和类型检查，并按你的新格式报告结果。QA 将这些结果与需求和测试覆盖率审查相结合，然后再打开 PR。

新增的测试应弥补真正的遗漏；无需新增测试的 QA 运行也可能是正确的。授权合并前，请审查代码和证据，并在更改后刷新受影响的证据。

## 最佳实践

你提供给 Copilot 的上下文和工具会影响其工作。在本研讨会中，你更新了指令、自定义了技能、创建了 QA 配置，并配置了 MCP 服务器。请在不同对话中复用这些自定义配置，并根据团队需求进行调整。指令用于设定标准，技能用于描述可重复任务，自定义智能体用于定义专家角色，MCP 服务器用于连接外部工具。请审查实际更改和工具结果，不要只看智能体的摘要。

让**模式与模型**匹配任务。使用 **Plan** 在构建前思考方案，使用 **Interactive** 在处理重点更改时保持参与，使用 **Autopilot** 完成边界明确的任务。日常编辑使用速度较快的模型，复杂工作使用能力更强的模型。

基础设施之外，上下文同样重要。清楚说明要构建*什么*、*为什么*以及*如何*构建，会显著改变结果。

## 更多探索

核心工作流已经完成。还有一些值得了解的 CLI 功能：

- 使用 `/review` 请代码审查智能体分析更改。
- 使用 `/rubber-duck` 梳理问题并获取另一种视角。
- 使用 `/fleet` 并行编排独立子任务。
- 使用 `/worktree` 隔离另一项任务。
- 使用 `/delegate` 将任务委派给 Copilot 云智能体。

## 后续步骤

改进任何工具的最好方式，就是持续使用它！可将其用于生产代码、兴趣项目，或你多年想做却一直没有开始的应用。与团队分享你的收获，也向他们学习。与以往一样，请继续探索文档。

如果想继续从终端扩展 Tailspin Toys，请继续可选的 [Foundry Backer Concierge 系列][foundry]。要比较其他环境，请探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
