---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两节练习中，你让 Copilot 云智能体处理了三个任务，旨在改善用户体验并添加功能。云智能体会异步自主工作，但监控任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制面板中，可以查看所有已创建开放拉取请求（PR）的智能体任务，查看执行过的操作，也可以为正在运行的会话提供指导。

本课将：

- 探索智能体页面，监控云智能体任务。
- 向运行中的会话提供指导，要求添加额外功能。

## 场景

将任务分配给智能体以实现高对比度模式后，团队意识到也可以同时添加浅色模式。既然已经开始更新网站样式并添加模式切换功能，就适合一并完成。你将引导智能体，要求它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

先查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。应能看到分配给 Copilot 的任务，包括：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 创建 Copilot 的工作环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的其他步骤。

> [!NOTE]
> 具体显示的步骤会因 Copilot 工作状态和采取的方法而异。

4. 同时留意右侧的拉取请求（PR）窗格。可以在其中查看 PR 和更改的文件，以便进一步监控。

## 引导云智能体

现在已经了解正在进行的任务，可以在智能体实现高对比度模式时，要求它同时加入浅色模式切换开关。

1. 选择与添加高对比度模式有关的会话。确切标题会因 Copilot 采用的名称和当前工作状态而异。

   ![控制面板中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到 Copilot 完成设置并开始工作。看到类似的消息时，就表示已开始处理任务。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面上的云智能体任务，其中突出显示了 steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务！收到消息时，它会先完成当前步骤，然后将新要求加入工作流程。

这同样需要几分钟，正好可以暂停一下，回顾目前学到和探索过的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。在此可以跟踪所有正在进行和已完成的任务、审查已执行的工作，还可以调整正在运行的任务范围或提供额外指导。

本课探索了以下内容：

- 使用智能体控制面板和智能体页面监控云智能体任务。
- 引导正在运行的会话，要求添加额外功能。

Copilot 正在完成无障碍功能，接下来可以[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
