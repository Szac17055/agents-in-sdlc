---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

多くの組織が技術的負債に悩んでいます。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能などが例です。GitHub Copilot cloud agent は、コードの更新や機能追加などを自律的に実行できます。作業が終わると、人間がレビューできるドラフト PR を作成します。時間のかかるタスクを任せることで、開発者はより大きな課題に集中できます。

この演習では、コード生成用の環境のカスタマイズ、セキュリティを考慮した操作、範囲が明確な issue の重要性、Copilot への issue 割り当てを確認します。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを開発した担当者がドキュメントを残していないため、まずアプリ内のエクスポート関数に TSDoc コメントを追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示し、UX の受け入れテストに使える簡単な機能を求めています。優先度の高い issue がほかにあるため、これらは後回しになりやすいタスクです。cloud agent に非同期で作業させれば、開発者は別の作業を進めた後で結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドで作業できます。たとえば [GitHub issue を Copilot に割り当てる][assign-issue]と、Copilot は進捗を追跡するドラフト PR を作成し、環境を準備してタスクに取り組みます。進行中でも完了後でもセッションを確認できます。レビューの準備ができると、プル リクエストで通知されます。

## 範囲が明確な指示の重要性

GitHub Copilot を使っても、考える作業を省略できるわけではありません。単純に見える操作にも複雑さがあります。[cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に定めてください。AI ペア プログラマーとして扱い、段階的に学び、試し、改善します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

これまでの演習では、カスタム指示が Copilot を導く方法を学びました。`.github/copilot-instructions.md` を使ったことがない場合は、この機会に内容を確認しましょう。Copilot cloud agent に作業を割り当てる前に、リポジトリに含まれる指示ファイルを読み取り専用で確認しておくと、後で影響を見つけやすくなります。

GitHub Web UI または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** の TypeScript 規約と TSDoc コメントに関する指示を確認します。
- `.github/instructions/unit-tests.instructions.md` — `**/*.test.ts` に適用される `applyTo` frontmatter を確認します。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てるとき、作成された PR に TSDoc コメント、TypeScript 規約、ファイル先頭コメントが反映されているか確認します。

## Copilot cloud agent 用の開発環境を準備する

コードを作成する際は、通常、ツールと依存関係を準備する環境が必要です。Copilot にタスクを割り当てる場合も同様です。cloud agent は GitHub Actions の環境で作業します。[セットアップ ワークフロー][setup-workflow]を `.github/workflows/copilot-setup-steps.yml` に用意すると、作業前に必要なツールや依存関係をインストールできます。このラボでは、Node.js、プロジェクト依存関係、E2E テスト用ブラウザー、Astro アプリ用にマイグレーションとシードを行った SQLite データベースを利用できるよう、あらかじめ設定されています。

ワークフローは、ほかの GitHub Actions ワークフローと同様に構成されています。主な内容を確認しましょう。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Copilot は操作用の独自トークンを受け取るため、この手順に必要な最小限の権限を設定します。
    permissions:
      # セットアップ手順でリポジトリをクローンする場合 (依存関係のインストールなど) は contents: read が必要です。クローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ — Node.js (アプリ全体は Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテスト用にローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

このワークフローには `copilot-setup-steps` という1つのジョブがあり、Copilot が PR 作業を始める前に GitHub Actions で実行されます。`workflow_dispatch` トリガーを使うと、Copilot の実行を待たずにリポジトリの **Actions** タブから手動でテストできます。

## ドキュメントを追加する

多くのプロジェクトでは、ドキュメントが古いか不足しています。保守や新しい開発者の参加が難しくなる技術的負債ですが、Copilot はドキュメントの作成に役立ちます。まずコードの関数に TSDoc コメントを追加する issue を Copilot cloud agent に割り当て、後の演習で結果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブ、**New issue**、**Blank issue** の順に選択します。
3. **Title** に `Code lacks documentation` と入力します。
4. **Description** に次を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

5. **Create** を選択して issue を作成します。
6. 右側の **Assign to Copilot** を選択し、ダイアログで **Assign** を選びます。

   ![Copilot を issue に割り当てる](../../../_images/shared-assign-copilot.png)

7. **Pull Requests** タブを開き、`[WIP]: Code lacks documentation` のようなタイトルの PR を開きます。表示されない場合は少し待ってからページを更新します。
8. 数分後、Copilot が todo リストを作成したことを確認し、作業予定をレビューします。
9. PR のタイムラインで Copilot が作業を開始したことを確認し、**View session** を選択します。

   ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!NOTE]
> Copilot が環境を作成し、プロジェクトを分析して方針を決めるため、todo リストが表示されるまで数分かかることがあります。

セッションでは、Copilot がコードを調べ、計画を考え、コードを作成する様子を確認できます。作業には数分かかるため、もう1つのタスクを割り当てている間に別の作業を進めましょう。

## ゲーム詳細ページに関連ゲームを追加する

cloud agent に作業を任せている間に別のタスクを進められます。デザイン チーム向けに関連ゲーム セクションの issue を作成して割り当てます。

1. github.com のリポジトリで **Issues**、**New issue**、**Blank issue** の順に選択します。
2. **Title** に `Show related games on the game details page` と入力します。
3. **Description** に次を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. **Create** を選択して issue を作成します。
5. **Assign to Copilot** を選択してから **Assign** を選びます。

issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことを示します。

![Copilot が issue に取り組んでいることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目の依頼に取り組み始めます。完了後にレビューすればよいため、常に監視する必要はありません。次はカスタム エージェントを作成して使います。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] に issue を割り当て、技術的負債、新機能、フレームワーク移行などを非同期で処理できることを確認しました。開発環境のカスタマイズ、セキュリティを考慮した操作、明確な issue の重要性も学びました。

cloud agent がバックグラウンドで作業している間に、[カスタム エージェントを作成して使います][next-lesson]。cloud agent は [MCP サーバー][cloud-agent-mcp]とカスタム指示にも対応しています。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
