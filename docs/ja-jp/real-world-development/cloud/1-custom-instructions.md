---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使う際、コンテキストは重要です。タスクの進め方に指定がある場合や、Copilot が知っておくべき背景がある場合は、そのコンテキストを参照できるようにします。[指示ファイル][instruction-files]を使うと、Copilot に「何を」するかだけでなく、「どのように」行うかも伝えられます。

この演習では、次の操作を行います。

- リポジトリのカスタム指示とパスごとの指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code と CLI のハーネスとは異なり、ここでは *変更前と変更後* のプロンプトを比較しません。Copilot cloud agent は GitHub issue を非同期に処理するため、リアルタイムの比較が難しいためです。このハーネスの後半で cloud agent が作成した PR をレビューするときに、指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には開発ガイドラインがあります。データレイヤーには必ず単体テストを用意すること、UI はダーク モードでモダンなデザインにすること、コードに TSDoc のドキュメント コメントを追加すること、各ファイルの先頭にファイルの目的を説明するコメントを記述することです。

指示ファイルを使い、Copilot がこれらの慣行に沿って作業できるようにします。

### カスタム指示

カスタム指示を使うと、コーディング スタイルや要件を Copilot に伝えられます。規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体、または特定のファイル形式やタスクに対して指示を作成できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリへのすべてのリクエストで Copilot に送られます。技術スタック、開発中の内容、ベスト プラクティスなど、ほとんどのチャットや CLI リクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語やファイル形式、UI コンポーネントや単体テストの作成などのタスク向けのガイドラインを記載します。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの指示と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準の指示ファイルにも対応しています。

### 指示ファイルを管理するためのベスト プラクティス

指示ファイルの作成方法は、このワークショップの範囲外です。サンプル プロジェクトには、代表的な方法を示す例が含まれています。基本的には、`copilot-instructions.md` にプロジェクトの説明、構成、共通規約を記載し、`*.instructions.md` にはファイル形式やタスクに固有の指示を記載します。自然な言葉で、明確なガイダンスと例を示してください。AI の使い方に唯一の正解はありません。試しながらプロジェクトに合う方法を見つけましょう。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイルを用意することをお勧めします。このプロジェクトには [UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot に指示ファイルを作成してもらうこともできます。VS Code では **チャットの構成 → エージェントの指示を生成**、Copilot CLI では `/init` など、環境によって操作が異なります。該当するレッスンで説明します。
>
> テンプレートや出発点を探す場合は、指示ファイル、カスタム エージェント、各種リソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリには、中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** の指針も、Copilot とのあらゆるやりとりに適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データレイヤー、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` がリポジトリを基準とする glob で対象ファイルを指定していることを確認します。たとえば `**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. このプロジェクトで単体テストを作成する際の指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾にある他の指示ファイルやプロジェクト ファイルへのリンクを確認します。パスはリポジトリのルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング規約が記載されていますが、コード内のドキュメント コメントはまだ必須ではありません。次の手順で TSDoc コメントとファイル先頭コメントを追加します。

## リポジトリに新しい標準を追加する

次に編集するのは、リポジトリ全体に適用されるルールです。コード内のドキュメントは TSDoc コメントとファイル先頭コメントで記述するよう定めます。cloud agent は、このハーネスの後半で割り当てる issue に取り組む際にこのルールを読み込みます。

編集する前に、作業用のブランチを作成します。

1. Codespace のターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` を再度開き、既存の規約の下に次の行を追加します。

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

ファイルを保存します。

> [!TIP]
> リポジトリ レベルの `.github/copilot-instructions.md` はプロジェクト全体の標準に、`*.instructions.md` は特定の言語やファイル形式、タスクに適しています。

## 指示の変更をコミット、プッシュ、マージする

Cloud agent は、issue が対象にするブランチの指示ファイルを読み込みます。次の演習では `main` からブランチを作るため、変更を `main` に取り込む必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けたプル リクエストを作成し、マージします。次の演習で issue を Copilot に割り当てるとき、cloud agent がこの指示を読み込めるようになります。

> [!TIP]
> このワークショップではブランチを使いますが、希望する場合は `main` で直接作業してもかまいません。

## まとめと次のステップ

このプロジェクトの指示ファイルが Copilot にコンテキストを提供する方法を確認し、リポジトリ全体に適用する規約を追加しました。残りのハーネスで cloud agent が作成する PR に、この規約が反映されます。

次は[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot の指示ファイル][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
