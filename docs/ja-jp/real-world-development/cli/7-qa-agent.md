---
title: "レッスン 7 - QA エージェントを作成して使う"
description: "issue の要件、quality-checks スキル、Playwright MCP を組み合わせる QA カスタム エージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` スキルで自動チェックを実行し、Playwright MCP でブラウザー上のフィルター機能を確認しました。次は、明確な QA プロセスを持つカスタム エージェントにこれらの機能をまとめます。

このレッスンでは、指示、スキル、MCP ツールとカスタム エージェントの連携を確認し、再利用可能な品質保証 (QA) プロファイルを作成して、フィルター機能の issue に照らした結果をレビューします。

## シナリオ

Tailspin Toys では、プル リクエスト (PR) を作成する前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザー動作を一貫して確認したいと考えています。カスタム エージェントを使うと、この QA プロセスをまとめて再利用可能なレポートを作成できます。

## カスタム エージェントとは

カスタム エージェントは、目的、指示、利用可能なツールを Markdown プロファイルで定義した、Copilot の特化版です。この演習では `.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

ここまで使ったカスタマイズには、それぞれ異なる役割があります。リポジトリの指示はチームの規約を示し、`quality-checks` スキルは繰り返し実行するチェックをまとめ、Playwright MCP はブラウザー ツールを提供します。QA プロファイルは、それらを使って要件を評価し、結果を報告する方法を Copilot に伝えます。

## QA プロファイルを作成する

機能の PR を開く前に、再利用可能な QA プロファイルの作成を Copilot に依頼します。プロファイルには QA チェックと遵守すべき制約を定義します。

1. Codespace に戻り、フィルター機能の会話が Interactive モードであることを確認します。
2. 既定のエージェントに、次のカスタム エージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使う前に、指示どおりの QA プロセスと制約が設定されていることを確認します。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須で、`name` は任意ですが、設定すると表示名が明確になります。
3. 要件から確認を始め、リポジトリの指示に従い、`quality-checks` スキルと Playwright MCP を使うことを確認します。
4. 根拠を添えて報告し、実装コードを変更する前に許可を求め、コミットや PR 作成を行わないことを確認します。
5. 要件が欠けていたり制約が足りなかったりする場合は、続行する前に既定のエージェントに修正を依頼します。

## issue に対して QA を実行する

Copilot CLI は会話開始時にプロジェクトのエージェントを読み込みます。プロファイルを作成した後、同じフィルター機能の会話を再開し、QA を選択します。

1. 次のプロンプトでエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成したばかりのエージェントは一覧に表示されない場合がありますが、上記コマンドで有効にできます。

2. 次のプロンプトで機能の確認を依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントの作業が終わったら、レポートを確認します。

## まとめと次のステップ

再利用可能な専門家の役割を追加し、その結果を確認しました。次は[機能 PR にすべてをまとめ、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用のカスタム エージェントを作成する][create-agents]
- [カスタム エージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
