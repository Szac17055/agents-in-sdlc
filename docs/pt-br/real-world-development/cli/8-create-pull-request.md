---
title: "Lição 8 - Criar e mesclar o PR do recurso"
description: "Revise a implementação, as instruções, a skill, o perfil de QA e os testes; depois crie um PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora a implementação, as atualizações de instruções, a skill, o agente de QA e os testes estão na mesma branch. Você revisará tudo e criará um pull request.

## Usar o Agent Merge

1. Selecione `/agent` e escolha **Default**.
2. Crie o PR com `/pr create`.
3. Ative o Agent Merge com `/pr agentmerge`.
4. Aguarde as verificações de integração contínua.
5. Confirme a mesclagem somente após revisar o PR.

> [!IMPORTANT]
> O Agent Merge não contorna aprovações obrigatórias, proteções de branch, filas de mesclagem, configurações do repositório ou permissões ausentes.

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
