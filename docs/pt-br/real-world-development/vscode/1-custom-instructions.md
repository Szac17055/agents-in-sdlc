---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Aula anterior: Pré-requisitos][previous-lesson] · [Próxima aula: Modo agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Use [arquivos de instruções][instruction-files] para informar ao Copilot a maneira e os padrões esperados do projeto.

Neste exercício, você vai:

- explorar instruções do repositório e instruções com escopo por caminho;
- gerar a primeira parte de dados para filtragem;
- adicionar um padrão global em `.github/copilot-instructions.md`;
- observar o código gerado seguir o novo padrão.

## Explorar os arquivos de instruções

1. Abra `.github/copilot-instructions.md`.
2. Observe as seções **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions/unit-tests.instructions.md` e revise o campo `applyTo`.
4. Abra `.github/instructions/drizzle.instructions.md` e observe as referências a outros arquivos.

## Criar uma branch

```bash
git checkout -b custom-instructions
```

## Gerar antes de atualizar as instruções

Abra `src/lib/publishers.ts`, selecione **Agent** no Copilot Chat e envie:

```plaintext
Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
```

Revise o código gerado e observe se ele possui comentários TSDoc e um cabeçalho no início do arquivo.

## Adicionar o novo padrão

Na seção **Code formatting requirements** de `.github/copilot-instructions.md`, adicione:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

## Executar o prompt novamente

Limpe a conversa, abra novamente `src/lib/publishers.ts` e envie o mesmo prompt. Compare o novo resultado com o anterior.

## Confirmar e abrir um pull request

```bash
git status
git add .github/copilot-instructions.md src/lib/publishers.ts
git commit -m "Add doc comment standards and publishers helper foundation"
git push -u origin custom-instructions
```

Use o Copilot Chat para criar um PR associado à issue do backlog e mesclá-lo após a revisão.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
