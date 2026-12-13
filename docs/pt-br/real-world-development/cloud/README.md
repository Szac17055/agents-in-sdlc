---
slug: pt-br/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O [GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent) permite que o GitHub Copilot trabalhe de forma assíncrona na nuvem. Você atribui trabalho no GitHub e o agente o realiza em segundo plano — explora o repositório, faz alterações e abre um pull request — enquanto você fica livre para realizar outras tarefas.

Nestes exercícios, você adicionará instruções personalizadas que o agente seguirá, atribuirá uma issue do GitHub e permitirá que ele implemente o trabalho. Você revisará os resultados, usará agentes personalizados para orientar a abordagem, monitorará e direcionará sessões no painel de agentes e encerrará revisando os pull requests e iterando sobre os resultados.

## Exercícios

| Exercício | Tema | Descrição |
|----------|------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Crie o repositório e o codespace |
| [1. Instruções personalizadas][ex1] | Contexto | Adicione instruções personalizadas que o cloud agent seguirá |
| [2. Cloud Agent][ex2] | Agente assíncrono | Atribua issues ao GitHub Copilot cloud agent |
| [3. Agentes personalizados][ex3] | Agentes especializados | Revise e use agentes personalizados |
| [4. Gerenciamento de agentes][ex4] | Monitoramento | Monitore e oriente sessões de agentes |
| [5. Iteração][ex5] | Revisão | Revise PRs, itere sobre o trabalho do Copilot e escolha os próximos passos |

## Pré-requisitos

Antes de participar deste workshop, confirme que você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] O cloud agent habilitado para sua conta ou organização

> [!TIP]
> Não tem um plano pago? Estudantes verificados podem obter o GitHub Copilot gratuitamente pelo [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui o agente, MCP, revisão de código e recursos do Copilot CLI usados neste workshop, portanto você pode concluir todas as trilhas com ele.

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> O cloud agent está disponível nos planos **Copilot Student, Pro, Pro+, Business e Enterprise** — todos, exceto o Copilot Free. No Copilot Business ou Enterprise, um administrador precisa habilitá-lo para sua organização.

> [!NOTE]
> Este workshop não aborda MCP. Para explorar servidores MCP com o Copilot, consulte a [trilha do CLI](../cli/) ou a [trilha do VS Code](../vscode/).

## Começar

**[Começar com o Exercício 0: Pré-requisitos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
