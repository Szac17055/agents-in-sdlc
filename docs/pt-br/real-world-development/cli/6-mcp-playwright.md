---
title: "Lição 6 - Validar funcionalidades com Playwright MCP"
description: "Configure o Playwright MCP no Copilot CLI e use-o para explorar a funcionalidade de filtragem em um navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O Model Context Protocol (MCP) permite que o Copilot CLI use ferramentas externas. Neste exercício, você configurará o Playwright MCP para testar a interface em um navegador real.

## Adicionar o servidor Playwright

Se o servidor ainda não estiver configurado:

1. Execute `/mcp add`.
2. Defina o nome como `playwright`.
3. Selecione o tipo **STDIO**.
4. Em **Command**, informe:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

5. Salve com <kbd>Control</kbd>+<kbd>S</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux).

## Pedir ao Copilot que valide no navegador

Envie:

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

Revise o relatório antes de prosseguir.

## Resumo

Você adicionou o Playwright MCP e usou um navegador real para validar a funcionalidade.

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
