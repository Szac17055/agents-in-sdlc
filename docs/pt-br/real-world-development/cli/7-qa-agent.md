---
title: "Lição 7 - Criar e usar um agente de QA"
description: "Crie um agente personalizado de QA que combine requisitos da issue, a skill quality-checks e o Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Nesta lição, você combinará verificações automatizadas e validação no navegador em um agente personalizado de QA.

## Criar o agente

Peça ao agente padrão que crie `.github/agents/qa.agent.md`:

```plaintext
Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

Just create the profile for now so I can review it.
```

## Inspecionar o perfil

1. Use `/diff` e abra o arquivo criado.
2. Confirme o frontmatter e a descrição.
3. Verifique que o agente segue instruções, executa `quality-checks`, usa Playwright MCP e relata evidências.
4. Confirme que ele pede autorização antes de alterar código de implementação e não confirma nem abre PRs.

## Executar o QA

Ative o agente com `/agent QA` e envie:

```plaintext
Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
```

Revise o relatório de requisitos, testes e navegador.

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
