---
title: "Exercício 2 - Adicionar funcionalidades com o modo agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O modo agente pode explorar o projeto, localizar os arquivos relevantes, fazer alterações coordenadas, executar testes e corrigir problemas.

## Cenário

À medida que a lista de jogos cresce, os usuários precisam filtrar por categoria e editora. Primeiro será criada a infraestrutura de dados e em seguida a interface e os testes.

## Executar o site

1. Crie uma branch:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

2. Inicie o servidor:

   ```bash
   npm run dev
   ```

3. Abra `http://localhost:4321`.

## Consultar o backlog

No Copilot Chat, selecione **Agent** e envie:

```plaintext
Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
```

## Implementar a filtragem

1. Adicione o contexto do arquivo de instruções da interface.
2. Selecione **Agent** e envie:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

3. Revise as alterações propostas.
4. Execute os testes e aceite as alterações somente depois da revisão.

## Resumo

Você usou o modo agente para coordenar alterações na camada de dados, na interface e nos testes.

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
