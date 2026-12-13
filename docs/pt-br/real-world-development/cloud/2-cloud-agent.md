---
title: "Exercício 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Aula anterior: Instruções personalizadas][previous-lesson] |
|:--|

O GitHub Copilot cloud agent executa tarefas em segundo plano, como atualizar código e adicionar funcionalidades. Ao concluir o trabalho, ele cria um pull request preparado para revisão humana.

## Cenários

O Tailspin Toys possui dívidas técnicas a resolver. Primeiro, adicione comentários TSDoc a todas as funções exportadas. Segundo, adicione uma seção de jogos relacionados à página de detalhes de um jogo para testes de aceitação da experiência.

## Configurar o ambiente

O cloud agent usa [GitHub Actions][github-actions] e um fluxo de configuração em `.github/workflows/copilot-setup-steps.yml`.

## Adicionar documentação

1. Abra uma nova issue no repositório.
2. Defina o título como `Code lacks documentation`.
3. Defina a descrição como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

4. Selecione **Assign to Copilot**.
5. Monitore o pull request e a sessão até que o trabalho esteja pronto para revisão.

## Adicionar uma seção de jogos relacionados

Crie outra issue chamada `Show related games on the game details page`. Solicite um auxiliar em `src/lib/`, uma seção “Related games”, tratamento para jogos sem jogos relacionados e testes unitários.

## Resumo

Você atribuiu tarefas ao cloud agent e revisou como ele prepara o ambiente e cria pull requests.

| [Próxima aula: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[github-actions]: https://docs.github.com/actions
