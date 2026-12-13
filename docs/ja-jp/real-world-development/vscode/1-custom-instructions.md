---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使う際、コンテキストは重要です。タスクの進め方に指定がある場合や、Copilot が知っておくべき背景がある場合は、その情報を参照できるようにします。[指示ファイル][instruction-files]を使うと、コード生成の指針を伝えられます。

この演習では、リポジトリとパスごとのカスタム指示が Copilot に伝わる方法を確認し、既存の指示でフィルター用の出版社データ ヘルパーを作成します。続いて `.github/copilot-instructions.md` に新しい標準を追加し、同じプロンプトを再実行して生成コードの変化を確認します。最後に、指示の変更とフィルターの最初のデータ部分を `main` にマージし、次の演習で新しい指示を使えるようにします。

> [!CAUTION]
> 生成コードは、指定した規約の一部に従わない場合があります。Copilot の動作は確率的です。この演習では出力を完全に一致させるのではなく、指示を変更した後の傾向を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には、データレイヤーに単体テストを用意する、UI をダーク モードでモダンにする、コードに TSDoc コメントを追加する、各ファイルの先頭に内容を説明するコメントを記述する、という開発規約があります。指示ファイルを使い、Copilot がこれらの慣行に沿って作業できるようにします。

### カスタム指示

カスタム指示では、コーディング スタイルや要件を Copilot に伝えられます。規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体にも、特定のファイル形式やタスクにも指示を設定できます。

- `.github/copilot-instructions.md` は、リポジトリへのすべてのリクエストで Copilot に送られます。技術スタック、プロジェクトの概要、共通のガイダンスなどを記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル形式、UI コンポーネント作成やテスト作成などのタスク向けの指示を記載します。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。Copilot Chat、Copilot CLI、Copilot cloud agent はリポジトリ レベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` の両方を使います。AGENTS.md や CLAUDE.md など、ほかの標準の指示ファイルにも対応しています。

### 指示ファイルを管理するためのベスト プラクティス

リポジトリの `copilot-instructions.md` にはプロジェクトの構成や共通規約を記載し、`*.instructions.md` にはファイル形式やタスクに固有の指示を記載します。自然な言葉で、明確なガイダンスと例を示してください。指示ファイルの構成に唯一の正解はありません。プロジェクトに合わせて試し、改善します。

> [!TIP]
> このプロジェクトには [UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク用の指示ファイルがあります。Copilot にファイルを生成してもらうこともできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、環境によって方法が異なります。テンプレートには [awesome-copilot][awesome-copilot] も利用できます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

1. Codespace に戻り、`.github/copilot-instructions.md` を開きます。
2. プロジェクトの説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などを確認します。**Code standards** 内の **GitHub Actions Workflows** の指針も確認します。
3. `.github/instructions` を開き、Astro、Drizzle データレイヤー、テストなどの指示を見ます。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が対象ファイルを指定する glob であることを確認します。
5. `.github/instructions/drizzle.instructions.md` の他の指示や既存プロジェクト ファイルへのリンクも確認します。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはコーディング規約がありますが、コード内のドキュメントはまだ必須ではありません。次の手順で TSDoc コメントとファイル先頭コメントを追加します。

## 変更用ブランチを作る

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) でターミナルを開きます。
3. ブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

既存の指示を使った場合の結果を確認してから、同じプロンプトを使って変更後の結果と比較します。

1. 前の演習で開いたエディター タブを閉じ、Copilot に必要なコンテキストだけを与えます。
2. `src/lib/publishers.ts` を開き、ヘルパーの場所を Copilot に示します。
3. Chat ビューのエージェント一覧から **Agent** を選択します。

   ![Chat ビューのエージェント ピッカー](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べ、ヘルパーやテストを更新します。
6. 提案されたヘルパーが `db` クライアントを最初の引数に取り、型付きの出版社配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` の規約によるものです。
7. 生成コードに TSDoc コメントとファイル先頭コメントがないことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもコメントを追加する場合があります。その場合も問題ありません。指示を更新した後の一貫性の向上を確認するのが目的です。

## リポジトリ全体の標準を追加する

`.github/copilot-instructions.md` を開き、**Code formatting requirements** セクションの最後に次の規則を追加して保存します。

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

> [!TIP]
> リポジトリ レベルの指示ファイルはプロジェクト全体の標準に適しています。

## プロンプトを再実行して変化を確認する

1. Copilot Chat で **New Chat** を選び、入力内容をクリアします。
2. `src/lib/publishers.ts` を開き、もう一度同じプロンプトを送信します。
3. 生成されたファイルの先頭に、次のようなコメントがあることを確認します。

   ```typescript
   /**
    * Tailspin Toys Crowd Funding プラットフォームの出版社データ アクセス ヘルパーです。
    * データベースから出版社情報を取得する関数を提供します。
    */
   ```

4. 関数に、次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * ID と名前を含むすべての出版社の一覧を返します。
    *
    * @param db - Drizzle データベース クライアントです。
    * @returns 出版社オブジェクトの配列に解決される Promise です。
    */
   ```

Copilot に新しい標準を伝え、次の演習の基礎となるコードに適用しました。

## 指示をコミットしてブランチをプッシュする

1. ターミナルで `git status` を実行し、指示とヘルパーの変更を確認します。
2. 指示ファイルと Copilot が変更したヘルパー関連のファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示された場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プル リクエストを作成してマージする

1. Codespace で Copilot Chat を開き、**Agent** を選択します。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) で Copilot Chat を開きます。
3. 次のプロンプトで、指示更新 issue を見つけ、現在のブランチから PR を作成するよう依頼します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. GitHub の操作を許可するよう求められた場合は、コマンドを確認してから **Allow** を選択します。
5. PR が作成されたら、次のプロンプトでマージしてローカル ブランチを `main` に戻すよう依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. GitHub 操作やシェル コマンドを許可するよう求められた場合は、内容を確認してから許可します。

GitHub Copilot の支援で PR を作成し、マージできました。

## まとめと次のステップ

Copilot が指示ファイルを使う方法を確認し、既存の指示と更新後の指示でコード生成を試しました。次は[agent mode でフィルター機能を追加します][next-lesson]。

## リソース

- [GitHub Copilot のカスタム指示ファイル][instruction-files]
- [カスタム指示のベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
