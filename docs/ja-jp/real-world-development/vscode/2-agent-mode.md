---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

簡単な更新でも、複数ファイルの編集やテスト実行が必要になることがあります。関連ファイルの特定、変更、テスト、デバッグ、見落としたファイルの修正を繰り返す作業を、Copilot Agent Mode が支援します。プロジェクトを調べ、必要な変更を行い、テストを実行し、見つかった問題を自動的に修正します。

> [!NOTE]
> agent mode と cloud agent は名前が似ていますが、用途が異なります。Agent mode は IDE 内で動作し、すぐにフィードバックを得て対話できます。Cloud agent はチーム メンバーのように非同期で作業し、issue とプル リクエストを通じて連携します。

この演習では、Copilot Agent Mode がプロジェクトを調べて関連ファイルを特定する方法、UI とデータレイヤーにまたがる機能を実装する方法、生成された変更とテストをレビューする方法を学びます。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリとパブリッシャーで絞り込めるようにします。前の演習で追加した出版社ヘルパーを使い、Agent Mode で残りのデータレイヤー、UI、テストを作成します。

## Tailspin Toys の Web サイトを実行する

Tailspin Toys は開発者をテーマにしたボードゲームのクラウドファンディング サイトです。単一の Astro アプリで、ビルド時に静的 HTML を生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接参照します。独立したバックエンド API やクライアント UI フレームワークはありません。再利用可能なデータ アクセス ヘルパーは `src/lib/` にあり、対話処理には DOM API を使う小さな Astro `<script>` を使用します。

### Web サイトを起動する

1. Codespace に戻ります。前の演習後は `main` にいるはずです。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) でターミナルを開きます。
3. フィルター機能用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro の開発サーバーが起動すると `http://localhost:4321` が表示されます。
5. ターミナルで <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら URL を選択します。

> [!NOTE]
> Codespace のターミナルから localhost URL を開くと、`https://<your-codespace-name>-4321.app.github.dev/` に転送されます。

### Web サイトを確認する

ホームページには、ボードゲームのタイトル、画像、説明が一覧表示されます。ゲームを選ぶと、タイトル、説明、パブリッシャー、カテゴリなどを示す詳細ページが開きます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> Copilot Chat パネルを開き、**New Chat** で新しい会話を始めます。モードとモデルの選択は演習によって異なります。

テンプレートからプロジェクトを作成すると、issue のバックログも自動で作成されます。GitHub Copilot に内容を表示するよう依頼します。

1. Chat ビューのエージェント一覧から **Agent** を選びます。Agent は複数ファイルを調べて変更し、コマンドを実行してツールを使えます。

   ![Chat ビューのエージェント ピッカー](../../../_images/shared-chat-mode-selector.png)

2. モデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このモデルを特に推奨するものではありません。ワークショップ作成時に使用したモデルであり、比較的一貫した体験を得る目的で記載しています。LLM は確率的に動作するため、提案内容が異なることがあります。

3. 次のプロンプトを送信します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. issue の一覧表示を実行するため **Continue** を選択します。
5. Copilot が作成した一覧と優先順位を確認します。

## 指示ファイルを確認する

コードを生成する前に、Copilot にコンテキストを与える `.github/instructions/ui.instructions.md` を読みます。アーキテクチャ、コンポーネント設計、テスト可能性、アクセシビリティの原則、Astro・Tailwind CSS・Drizzle の指示へのリンクを確認します。

> [!TIP]
> 指示ファイルは、ほかの指示ファイルやプロジェクト内のファイルを参照できます。相対パスで再利用を促し、大きな指示を小さく分け、例やテンプレートを示せます。

## フィルター機能を実装する

フィルター機能には、`src/lib/` のデータレイヤー、動作を確認するテスト、ゲーム一覧ページの UI が必要です。Agent Mode に実装を依頼します。

1. 現在の会話を続けるか、**New Chat** で新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択します。

   ![UI 指示ファイルを選択する画面](../../../_images/ex3-select-instructions-file.png)

3. エージェント一覧で **Agent** が選択されていることを確認します。
4. **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの issue を参照して、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot が関連ファイルとテストを特定して変更し、テストを実行する様子を確認します。
7. 求められたら **Continue** を選び、テストを実行します。
8. Copilot がコードとテストを反復する間、**Keep** と **Undo** の変更を確認します。完了するまで操作する必要はありません。
9. 生成されたコードに問題がないか確認します。
10. ブラウザーで動作を試します。
11. 問題がなくコードをレビューできたら、Copilot Chat で **Keep** を選びます。

> [!CAUTION]
> Copilot やほかの AI ツールが生成したコードは、必ずレビューしてください。

## まとめと次のステップ

Copilot Agent Mode を使って Tailspin Toys に機能を追加しました。次は[Playwright MCP サーバーで機能をテストし][next-lesson]、プル リクエストを作成します。

### 追加演習 — ページ分割を実装する

ゲーム一覧が増えた場合に備え、Copilot にページ分割を実装させます。既存の指示ファイルを使い、ページ サイズをユーザーが選ぶか固定するかを検討し、希望する実装に必要なコンテキストをプロンプトで示します。必要に応じて Copilot に変更や追加のコンテキストを依頼します。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの用途][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
