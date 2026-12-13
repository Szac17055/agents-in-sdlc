---
title: "演習 4 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に特化した AI アシスタントを作成できます。リポジトリの `.github/agents` にある Markdown ファイルで指示、ベスト プラクティス、コーディング パターン、専門知識を定義します。たとえば WCAG に沿ったアクセシビリティ エージェント、安全なコーディングを促すセキュリティ エージェント、一貫したテスト パターンを守るテスト エージェントを作成できます。

エージェントはプロジェクト内の `.github/agents` またはグローバルな `~/.copilot/agents` に定義します。各ファイルには `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門知識、指示を記述します。

### カスタム エージェントとエージェント スキルの比較

カスタム エージェントと[エージェント スキル][agent-skills-concept]はどちらも、AI に作業方法を伝える Markdown ファイルで定義されます。簡潔に言うと、**カスタム エージェントは作業者、スキルはツール**です。カスタム エージェントには独自のコンテキスト ウィンドウがあり、スキルやほかのエージェントを調整します。このラボのアクセシビリティ エージェントは、ガイドラインに沿ってサイトをレビュー・更新し、必要に応じてテストや PR ワークフローのスキルを使います。

> [!NOTE]
> カスタム エージェントの作成に唯一の正解はありません。環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず誰もが使えるサイトを目指しています。現在のダーク テーマは文字と背景のコントラストが十分でなく、読みにくいと感じるユーザーがいます。デザイン チームは、オン・オフを切り替えられるハイ コントラスト モードを求めています。この演習では、アクセシビリティ エージェントを使って機能を実装します。

## アクセシビリティ カスタム エージェントを確認する

アクセシビリティ エージェントはすでに用意されています。Codespace に戻り、新しいブランチを `main` から作成します。Exercise 3 のフィルター PR とは分けて作業します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントには `name` と `description` の frontmatter が必要です。

3. アクセシブルなサイトのコードを生成する際の責任、ベスト プラクティス、HTML/CSS/JavaScript の例、よくある問題を確認します。

## Copilot Chat でカスタム エージェントを使う

VS Code の Copilot Chat ビュー下部にあるエージェント一覧には、`.github/agents` に定義したカスタム エージェントが表示されます。選択すると、そのエージェントの指示とツールに沿って会話します。

> [!TIP]
> **Copilot Chat を開く**
>
> Copilot Chat パネルで **New Chat** を選び、新しい会話を始めます。

1. エージェント一覧で **Agent** を選択します。
2. Chat ビュー下部のエージェント一覧を開きます。既定では **default** が選択されています。
3. **Accessibility agent** を選択します。
4. 次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードを調べて変更を提案し、プロジェクト ファイルを編集します。編集内容は、ファイル パスと差分とともにチャットに表示されます。
6. **Files changed** の表示で、エージェントが変更したファイルを確認します。

> [!NOTE]
> Astro コンポーネント、CSS、関連テストなどのファイルを更新するため、数分かかることがあります。次の演習では、作業中のセッションをレビューして誘導します。

## まとめと次のステップ

カスタム エージェントの定義方法と Copilot Chat の agent mode での使い方を学びました。次は[エージェントの作業を監視して誘導します][next-lesson]。変更を確認し、同じセッションにライト モードも追加します。

## リソース

- [カスタム エージェントについて][custom-agents]
- [IDE でカスタム エージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタム エージェント][custom-agents-vscode]
- [カスタム エージェントの設定][custom-agents-config]
- [awesome-copilot のカスタム エージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP で機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
