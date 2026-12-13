---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルター機能、指示、スキル、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルター機能、指示の更新、スキルの更新、QA プロファイル、テストはすべて1つのブランチに保存されています。まとめてレビューし、プル リクエストを作成しましょう。星評価のプル リクエスト (PR) は自分でマージしましたが、今回は **Agent Merge** にプロセスを任せます。

> [!NOTE]
> 通常は機能、指示、スキル、QA エージェントを複数の PR に分けます。このワークショップでは、手順を簡潔にするため、フィルター機能と品質ワークフローを同じ会話とブランチで進め、1つの PR にまとめました。

このレッスンでは、Agent Merge によるマージ ライフサイクルの自動化を学び、機能全体と検証結果を確認してから PR を作成します。レビュー後に Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

フィルター機能の開発では、Copilot を使って計画、実装、検証を行いました。Tailspin Toys では、マージを許可する権限は開発者の管理下に置いたまま、残りの PR 作業を自動化します。

## Agent Merge とは

**Agent Merge** は、プル リクエストをマージするまでに必要な残りの作業を自動化します。有効にすると、Copilot は CI チェックの失敗を修正し、レビュー コメントに対応し、必要に応じてリベースするなど、PR を妨げている要因に対処します。その後、リポジトリで許可されていれば GitHub の自動マージを有効にします。

これまでは自分で **プル リクエストをマージ**を選択していました。Agent Merge を有効にする前に、変更をレビューして準備ができていることを確認してください。

## Agent Merge で PR を管理する

コードのレビュー、PR 作成を行い、残りのプロセスを Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力してエージェント ダイアログを開きます。
3. 一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで PR を作成します。
5. `/pr agentmerge` を実行して Agent Merge を有効にします。
6. Copilot が PR の CI を監視します。すべて成功するとマージを行います。
7. Copilot から `PR #14 was squash-merged successfully.` のようなメッセージが表示されたことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、マージ キュー、リポジトリ設定、権限不足を回避しません。処理が止まった場合は理由を確認し、リポジトリで許可されている手順に従ってレビュー済みの PR を手動でマージします。

## まとめと次のステップ

コード生成、テストと検証、プル リクエストの処理など、開発プロセスを自動化しました。次は[コンテキスト、モデル、共有、任意のクラウド委任に使える Copilot CLI のスラッシュ コマンドを確認します][next-lesson]。

## リソース

- [Copilot CLI でプル リクエストを管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
