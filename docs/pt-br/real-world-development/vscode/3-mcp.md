---
title: "Exercício 3 - Testar o recurso com o servidor MCP Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O Model Context Protocol (MCP) permite que o Copilot use ferramentas externas. Neste exercício, você adicionará o servidor MCP Playwright e usará um navegador real para testar a filtragem.

## Adicionar o servidor Playwright

No arquivo `.vscode/mcp.json`, mantenha o servidor `github` e adicione `playwright`:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

Inicie o servidor e confirme que confia na configuração.

## Testar a filtragem

Com o aplicativo em `http://localhost:4321`, peça ao Copilot:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

## Publicar e abrir um pull request

1. Revise as alterações no painel **Controle de Código-Fonte**.
2. Publique a branch `filtering-vscode`.
3. Peça ao Copilot que localize a issue correspondente e crie o PR.
4. Não mescle o PR ainda.

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
