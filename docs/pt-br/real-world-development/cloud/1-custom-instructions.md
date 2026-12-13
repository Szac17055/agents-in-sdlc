---
title: "Exercício 1 - Instruções personalizadas (cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Aula anterior: Pré-requisitos][previous-lesson] · [Próxima aula: Cloud agent do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisar ser executada de determinada maneira ou houver informações que o Copilot deva conhecer, esse contexto precisa ser acessível. Os [arquivos de instruções][instruction-files] fornecem essa orientação.

Neste exercício, você vai:

- explorar como o contexto específico do projeto, as diretrizes de codificação e os padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo por caminho;
- adicionar um novo padrão global em `.github/copilot-instructions.md`.

> [!NOTE]
> Ao contrário dos ambientes do VS Code e da CLI, este exercício não usa um prompt antes/depois: o cloud agent do Copilot trabalha de forma assíncrona em issues do GitHub.

## Arquivos de instruções

O Tailspin Toys possui diretrizes para práticas de desenvolvimento, incluindo testes unitários para a camada de dados, interface em modo escuro, documentação TSDoc no código e comentários de cabeçalho em cada arquivo.

### Instruções personalizadas

Os arquivos `.github/copilot-instructions.md` fornecem contexto em todas as solicitações do repositório. Os arquivos `.github/instructions/*.instructions.md` podem fornecer contexto específico para linguagens, tipos de arquivo ou tarefas.

## Explorar os arquivos de instruções do projeto

1. Abra `.github/copilot-instructions.md`.
2. Revise a descrição do projeto e as seções **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions/unit-tests.instructions.md` e revise o campo `applyTo`.
4. Abra `.github/instructions/drizzle.instructions.md` e observe como ele referencia outros arquivos de instruções.

## Adicionar um novo padrão ao repositório

1. Crie e mude para uma nova branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abra `.github/copilot-instructions.md`.
3. Na seção **Code formatting requirements**, adicione:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

## Confirmar, enviar e mesclar a atualização

```bash
git add .github/copilot-instructions.md
git commit -m "Add doc comment and file-header standards to copilot instructions"
git push -u origin custom-instructions-cloud
```

Abra um pull request de `custom-instructions-cloud` para `main` no GitHub e mescle-o.

## Resumo e próximos passos

Você explorou os arquivos de instruções e adicionou um padrão global ao repositório. Continue com o [Exercício 2 - Cloud agent do GitHub Copilot][next-lesson].

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
