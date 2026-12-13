---
title: "Lição 3 - Modos de agente: Plan e Autopilot"
description: "Use o modo Plan para concordar com uma abordagem, o modo Autopilot para criar filtros a partir de uma issue e o modo interativo para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Mudanças maiores exigem um processo robusto. Neste exercício, você começará a partir de uma issue, usará o modo Plan para definir a abordagem e o modo Autopilot para implementar a funcionalidade.

## Modos de conversa

Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre:

- **Interactive**: o agente sugere alterações e aguarda sua entrada;
- **Plan**: o agente cria um plano sem editar arquivos;
- **Autopilot**: o agente escreve código, executa testes e itera até concluir a tarefa.

## Começar pela issue

1. Confirme que o PR de avaliações foi mesclado.
2. Atualize `main` e crie uma branch:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

3. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

4. Abra a guia **Issues**, selecione a issue **Allow users to filter games by category and publisher** e adicione-a ao prompt.

## Planejar a funcionalidade

1. Alterne para o modo Plan.
2. Envie:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Revise o plano e responda às perguntas do Copilot.
4. Solicite ajustes até que o plano corresponda às decisões tomadas.

## Aprovar o Autopilot

Selecione **Accept plan and build on autopilot (recommended)**. O Copilot implementará o plano, executará testes e iterará até concluir.

## Revisar e verificar

1. Volte ao modo Interactive.
2. Execute `/diff` e revise a implementação e os testes.
3. Compare o resultado com a issue e o plano.
4. Execute os testes e corrija eventuais falhas.

## Explorar a funcionalidade

Peça ao Copilot que inicie o aplicativo, abra o endereço encaminhado pelo Codespaces e teste filtros por categoria, editora e combinações.

## Resumo

Você começou a partir de uma issue, definiu um plano, implementou em Autopilot e validou o resultado.

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
