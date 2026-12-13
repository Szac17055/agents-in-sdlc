---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O Copilot Chat mostra em tempo real as ferramentas usadas, os arquivos explorados e as alterações propostas pelo agente.

## Monitorar o progresso

1. Retorne à conversa do agente de acessibilidade.
2. Revise cada diff com **Keep** ou **Undo**.
3. Verifique o indicador **Files changed**.
4. Aguarde o agente concluir o modo de alto contraste.

## Adicionar o modo claro

Envie este acompanhamento na mesma conversa:

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

O agente usará o contexto da sessão anterior. Revise cada alteração e use **Keep** ou **Undo**.

## Revisar o conjunto de alterações

Antes de confirmar, revise no **Controle de Código-Fonte** os componentes, os estilos e os testes modificados.

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
