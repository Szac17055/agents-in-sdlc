---
title: "演習 3 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に特化した AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを置き、指示、ベスト プラクティス、コーディング パターン、分野固有の知識を定義します。たとえば、[WCAG][wcag] に沿ったアクセシビリティ エージェント、安全なコーディングを促すセキュリティ エージェント、一貫したテスト パターンを守るテスト エージェントを作成できます。

エージェントはプロジェクト内の `.github/agents`、またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには少なくとも `name` と `description` を含む YAML frontmatter を記述し、その後に動作、専門知識、指示を記載します。

### カスタム エージェントとエージェント スキルの比較

カスタム エージェントと[エージェント スキル][agent-skills-concept]には共通点があります。どちらも主に Markdown ファイルで定義され、AI に作業方法を伝えます。分かりやすく言うと、**カスタム エージェントは作業者、スキルはツール**です。

カスタム エージェントには独自のコンテキスト ウィンドウがあり、スキルやほかのエージェントを調整して作業します。このラボのアクセシビリティ エージェントは、ガイドラインに沿ってサイトをレビュー・更新し、必要に応じて PR ワークフローやテスト実行のスキルを使います。

> [!NOTE]
> カスタム エージェントの作成に唯一の正解はありません。AI のほかの使い方と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず誰もが使えるクラウドファンディング プラットフォームを目指しています。現在のダーク テーマは文字と背景のコントラストが十分でなく、読みにくいと感じるユーザーがいます。デザイン チームは、オン・オフを切り替えられるハイ コントラスト モードを求めています。アクセシビリティは重要なため、カスタム エージェントに機能を実装させます。

このレッスンでは、カスタム エージェントの定義方法と、そのエージェントへのタスク割り当てを学びます。

## アクセシビリティ カスタム エージェントを確認する

アクセシビリティ用のカスタム エージェントはすでに用意されています。Codespace に戻り、`.github/agents/accessibility.md` を開きます。

1. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントには `name` と `description` の frontmatter が必要です。

2. アクセシブルな Web サイトのコード生成に関する責任、ベスト プラクティス、HTML/CSS/JavaScript の例、よくある問題を確認します。

## issue を作成して割り当てる

Mission control は、環境内のエージェントを操作する中心的な場所です。Copilot cloud agent にタスクを割り当て、進捗を監視し、追加の指示を送れます。まず、ハイ コントラスト モードを実装するタスクを Copilot に割り当てます。

1. リポジトリを開き、**Issues**、**New issue**、**Blank issue** の順に選択します。
2. **Title** に `Add high contrast mode to website` と入力します。
3. **Description** に次を入力します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

4. **Create** を選択して issue を作成します。
5. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。
6. 一覧から **Accessibility agent** を選び、**Assign** を選択します。

   ![カスタム エージェントと Accessibility が選択された Copilot cloud agent の割り当て画面](../../../_images/ex5-select-custom-agent.png)

Copilot はバックグラウンドで作業を開始します。

## まとめと次のステップ

[カスタム エージェント][custom-agents]は、特定のタスクや分野に特化した AI アシスタントです。チームの専門知識と規約を再利用可能な形にまとめ、Copilot を効果的に導けます。次は Mission control から[エージェント セッションを監視して誘導します][next-lesson]。

## リソース

- [カスタム エージェントについて][custom-agents]
- [組織でカスタム エージェントを使う準備][org-custom-agents]
- [エンタープライズでカスタム エージェントを使う準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
