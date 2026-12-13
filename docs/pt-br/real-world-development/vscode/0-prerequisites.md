---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de começar os exercícios no VS Code, prepare o ambiente. Você criará uma cópia do repositório Tailspin Toys, iniciará um [codespace][codespaces] e confirmará que o GitHub Copilot Chat está ativo no editor.

## Configurar o repositório do laboratório

1. Em uma nova janela do navegador, acesse o [modelo Tailspin Toys][tailspin-template].
2. Crie sua própria cópia selecionando **Use this template** e depois **Create a new repository**.

    ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver participando de um evento conduzido pelo GitHub ou pela Microsoft, siga as instruções das pessoas mentoras. Caso contrário, use uma organização na qual tenha acesso ao GitHub Copilot.

    ![Configurações do repositório criado a partir do modelo](../../../_images/ex0-repository-settings.png)

4. Anote o caminho criado (**organization-or-user-name/repository-name**).

> [!NOTE]
> **Seu backlog está pronto**
>
> Ao criar o repositório a partir do modelo, um backlog de issues do GitHub é criado automaticamente. Você trabalhará com essas issues durante todo o workshop.

## Criar um codespace

[GitHub Codespaces][codespaces] oferece um ambiente de desenvolvimento baseado na nuvem no navegador.

1. Acesse o repositório criado.
2. Selecione o botão verde **Code**.
3. Selecione **Codespaces** e o botão **+**.

    ![Criar um codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> Você retornará ao codespace em um exercício futuro. Por enquanto, deixe-o aberto em uma guia do navegador.

> [!NOTE]
> Este workshop pode ser executado em um codespace ou em um [dev container][dev-containers] local.

## Usar o GitHub Copilot Chat e o modo agente

O modo agente do GitHub Copilot Chat exige a extensão GitHub Copilot Chat no VS Code.

1. Retorne ao codespace.
2. Se o Copilot Chat não estiver visível, selecione o ícone do Copilot no topo do editor.
3. Envie uma mensagem como `Hello world` e pressione Enter.
4. Se necessário, autentique-se na sua conta do GitHub.

    ![Exemplo de prompt de autenticação do Copilot Chat](../../../_images/ex1-copilot-authentication.png)

## Resumo

Você criou o repositório e configurou o codespace. Continue com o [Exercício 1 - Instruções personalizadas][next-lesson].

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[next-lesson]: ../1-custom-instructions/
