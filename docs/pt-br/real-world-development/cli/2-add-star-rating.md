---
title: "Lição 2 - Adicionar avaliações por estrelas: uma vitória rápida"
description: "Use o Copilot CLI para fazer uma alteração pequena nos cartões de jogos, revisá-la em um navegador encaminhado e mesclá-la como seu primeiro pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou o Copilot CLI e experimentou uma conversa, é hora de fazer sua primeira alteração no projeto. A mudança será pequena: os jogos já têm uma avaliação por estrelas nos dados, mas os cartões da página inicial ainda não a exibem. Você pedirá ao agente que a adicione, revisará a alteração e mesclará seu primeiro pull request.

Nesta lição, você vai:

- iniciar uma conversa focada em uma branch de recurso;
- pedir ao agente que faça uma alteração pequena;
- revisar a alteração com `/diff`;
- executar o aplicativo em um navegador encaminhado;
- abrir e mesclar seu primeiro pull request.

## Cenário

Cada jogo no Tailspin Toys pode ter uma avaliação por estrelas. Ela já aparece na página de detalhes, mas não nos cartões da página inicial. Como aquecimento, o agente exibirá a avaliação existente em cada cartão.

## Iniciar uma conversa e solicitar a alteração

1. Retorne ao Codespace e abra o terminal.
2. Inicie o Copilot:

   ```bash
   copilot --yolo
   ```

3. Inicie uma nova sessão com `/new`.
4. Solicite a alteração:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## Revisar o diff

1. Execute `/diff`.
2. Confirme que a avaliação numérica aparece quando existe e `No rating yet` aparece quando `starRating` é `null`.
3. Confirme que os testes cobrem os dois estados.
4. Revise as verificações e peça correções quando necessário.

## Confirmar as alterações

Peça ao Copilot que inicie o aplicativo:

```plaintext
Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
```

Abra o endereço encaminhado pelo Codespaces e confirme as avaliações. Depois peça:

```plaintext
Stop the development server you started.
```

## Abrir e mesclar o pull request

Peça ao agente que confirme a alteração e use `/pr create`. Revise o PR e mescle-o.

## Resumo

Você iniciou uma conversa focada, fez uma alteração pequena, revisou o diff, testou no navegador e mesclou seu primeiro pull request.

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
