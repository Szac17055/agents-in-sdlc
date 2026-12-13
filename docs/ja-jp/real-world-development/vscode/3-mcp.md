---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

Agent mode でフィルター機能を作成しました。プル リクエストを開く前に、ブラウザーで動作することを確認しましょう。Playwright MCP サーバーを接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、Model Context Protocol (MCP) と MCP サーバーが Copilot にツールを追加する仕組みを学び、Playwright MCP サーバーをワークスペースに追加して、フィルター機能をテストし、プル リクエストを開きます。

## Model Context Protocol (MCP) とは

Agent mode は、エディターの外部にあるツールを使うと、さらに便利になります。Model Context Protocol (MCP) は Copilot が外部ツールやサービスと通信するための標準的な方法です。

![agent mode の内部構成とコンテキスト、LLM、MCP サーバーや VS Code 拡張機能が提供するツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

[MCP](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントはリソースを通じて最新情報にアクセスしたり、ツールを使ってユーザーに代わる操作をしたりできます。MCP サーバーはエージェントと外部ツールの橋渡しをし、各サーバーが異なるツールやリソースを提供します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリ、issue、プル リクエストを管理する API を提供します。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化を提供します。

GitHub は、MCP サーバーの検索や貢献に使える [MCP レジストリ](https://github.com/mcp)をホストしています。

> [!CAUTION]
> MCP サーバーは他の依存関係と同様に扱ってください。利用前にソース コードと公開元を確認し、セキュリティへの影響を検討します。信頼できるサーバーのみを利用し、機密リソースや操作へのアクセスを慎重に許可してください。

## MCP の構成を確認する

`.vscode/mcp.json` は、この VS Code ワークスペースで利用する MCP サーバーを構成します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` サーバーが設定されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

このエントリはテンプレートに含まれているため、前の演習で Copilot がバックログの issue を読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を HTTP 経由で利用し、初回に認証します。

## Playwright MCP サーバーを追加する

[Playwright MCP サーバー][playwright-mcp-server]は、Copilot が操作できるブラウザーを提供します。

1. `.vscode/mcp.json` の `github` と同じ階層に `playwright` を追加します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

`github` はリモート サーバーですが、`playwright` はローカル サーバーです。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` は画面を表示せずにブラウザーを実行するオプションです。Codespace には表示用デスクトップがないため必要です。

> [!NOTE]
> Tailspin Toys では E2E テストに Playwright を使うため、ブラウザーは通常インストール済みです。見つからない場合は `npx playwright install chromium` を実行して再試行します。

## サーバーを起動して信頼する

VS Code は必要に応じて MCP サーバーを起動します。初めて Copilot がサーバーのツールを使うとき、VS Code が起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上に表示される **Start** を選択して起動します。
2. 信頼の確認が表示されたら構成を確認し、サーバーを信頼します。

手動で起動しなくてもかまいません。その場合は次の手順でツールが必要になったときに、VS Code が起動と信頼の確認を行います。

## フィルター機能をテストする

Playwright MCP サーバーを接続し、アプリが起動している状態で、Copilot に次のテストを依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Playwright MCP サーバーはスクリーンショットではなく、ページの[アクセシビリティ ツリー][playwright-mcp-server]を使います。Copilot はラベル付きのボタン、リンク、リスト項目を使って状態を確認でき、機能テストと同時に簡単なアクセシビリティ確認もできます。

Copilot はブラウザーを起動して各手順を試し、結果を報告します。issue の受け入れ条件と照らし合わせ、問題があれば PR を開く前に質問するか、コード修正を依頼します。

> [!NOTE]
> テストするにはアプリが `http://localhost:4321` で動作している必要があります。開発サーバーを停止した場合は再起動します。初回利用時にブラウザーのダウンロードが必要な場合は、Copilot に `npx playwright install chromium` を実行させます。

## ブランチを公開してプル リクエストを作成する

1. Codespace の **Source Control** パネルで Copilot の変更をレビューします。
2. **+** アイコンで変更をステージします。
3. **Sparkle** ボタンでコミット メッセージを生成します。

   ![Source Control パネルに変更が表示された画面](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プル リクエストを作成する

GitHub.com や GitHub CLI からも PR を作成できますが、ここでは Copilot に関連する issue を見つけて PR を作成してもらいます。

1. Copilot Chat で **New Chat** を選びます。
2. エージェント一覧で GitHub ツールを使える **Agent** を選びます。
3. 次のプロンプトを送信します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選び、GitHub ツールの利用を許可します。初回利用時は GitHub 認証を求められることがあります。
5. Copilot が issue を検索して PR を作成したことを確認します。
6. Copilot のリンクから PR を開いてレビューします。まだマージしないでください。

## まとめと次のステップ

MCP と MCP サーバーによる Copilot の拡張、Playwright MCP を使ったブラウザー テスト、ブランチ公開と PR 作成を行いました。次は[カスタム エージェントを作成し][next-lesson]、アクセシビリティ レビューなどの作業を効率化します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP レジストリ][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
