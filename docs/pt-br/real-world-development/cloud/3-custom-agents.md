---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Os [agentes personalizados][custom-agents-concept] do GitHub Copilot permitem criar assistentes especializados para tarefas ou áreas específicas. Eles são definidos por arquivos Markdown em `.github/agents`.

> [!NOTE]
> Não existe uma única maneira correta de criar um agente personalizado. Teste e itere até encontrar o formato adequado ao ambiente.

## Cenário

O Tailspin Toys recebeu solicitações para tornar a plataforma acessível. Crie ou use um agente de acessibilidade para implementar um modo de alto contraste.

## Revisar o agente de acessibilidade

1. Abra `.github/agents/accessibility.md`.
2. Revise os campos `name` e `description` no frontmatter.
3. Examine as responsabilidades principais, as práticas recomendadas, os exemplos de código e os erros comuns.

## Criar e atribuir uma issue

1. Abra uma issue em branco.
2. Defina o título como `Add high contrast mode to website`.
3. Use esta descrição:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

4. Selecione **Assign to Copilot**.
5. Escolha **Accessibility agent** e selecione **Assign**.

## Resumo

Você criou o contexto necessário para usar agentes personalizados e atribuiu uma tarefa ao cloud agent.

| [← Aula anterior: Cloud agent do GitHub Copilot][previous-lesson] | [Próxima aula: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
