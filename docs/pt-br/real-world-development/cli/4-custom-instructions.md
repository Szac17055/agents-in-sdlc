---
title: "Lição 4 - Orientar o Copilot com instruções personalizadas"
description: "Explore instruções do repositório, adicione um padrão de documentação e aplique-o ao código de filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Os arquivos de instruções informam ao Copilot não apenas o que deve ser criado, mas também como o código deve ser estruturado.

## Explorar os arquivos de instruções

1. Abra `.github/copilot-instructions.md`.
2. Revise a descrição do projeto e as orientações de codificação.
3. Abra `.github/instructions` e explore os arquivos para Astro, Drizzle e testes.
4. Observe o campo `applyTo` em `.github/instructions/unit-tests.instructions.md`.

## Atualizar as instruções

Na seção **Code formatting guidance** de `.github/copilot-instructions.md`, adicione:

```markdown
- All new TypeScript should contain TSDocs comments for documentation purposes.
```

## Aplicar a orientação atualizada

1. Feche a conversa com `/exit`.
2. Na branch `game-filters-cli`, retome-a com `copilot --resume`.
3. Solicite:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Use `/diff` e confirme que os arquivos TypeScript agora incluem comentários TSDoc precisos.

## Resumo

Você explorou instruções do repositório e aplicou um novo padrão de documentação ao recurso.

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
