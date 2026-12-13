---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Os [agentes personalizados][custom-agents-concept] são assistentes especializados definidos por arquivos Markdown em `.github/agents`.

## Cenário

O Tailspin Toys precisa melhorar o contraste para pessoas que tenham dificuldade com o tema escuro. Use o agente de acessibilidade para implementar um modo de alto contraste.

## Revisar o agente

1. Crie a branch `accessibility-vscode`.
2. Abra `.github/agents/accessibility.md`.
3. Revise os campos `name` e `description`, as responsabilidades, as práticas recomendadas e os exemplos de código.

> [!CAUTION]
> Os campos `name` e `description` são obrigatórios no frontmatter.

## Usar o agente no Copilot Chat

Selecione **Accessibility agent** no menu de agentes e envie:

```plaintext
Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
```

Revise as alterações antes de aceitá-las.

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
