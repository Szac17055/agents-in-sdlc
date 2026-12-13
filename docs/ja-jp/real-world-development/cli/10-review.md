---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2つのプル リクエスト、再利用できるカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローで GitHub Copilot CLI を使いました。Codespace を準備して Copilot CLI をインストールし、プロジェクトと登録済みのフィルター issue を確認しました。星評価を追加し、転送されたブラウザーで結果を確認して、最初の PR を手動でマージしました。続いて issue からフィルター機能を計画・実装・レビューし、カスタム指示、`quality-checks` スキル、Playwright MCP、QA エージェントを使用しました。変更全体をレビューし、Agent Merge でフィルター PR をマージして、最後にスラッシュ コマンドを確認しました。

## リリースしたもの

ワークショップには、更新された `main` からそれぞれ専用ブランチで作成する2つの PR があります。

1. **星評価:** ゲームカードに既存の `starRating` と未評価状態を表示します。
2. **フィルター機能と品質ワークフロー:** フィルターを実装し、指示を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルと関連テストを追加します。

フィルター機能の計画から PR 作成まで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、作業を1つの PR にまとめました。

## さまざまな検証方法

自動テスト、ブラウザーでの手動確認、MCP 経由の Copilot によるブラウザー操作でコードを確認しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式で報告しました。QA はこれらの結果を、PR 前の要件とテスト カバレッジのレビューにまとめました。

追加するテストは実際の不足を補うものであるべきです。新しいテストが不要という QA 結果も正しい場合があります。ツール不足、未実行のチェック、失敗は明確な阻害要因であり、成功ではありません。マージを許可する前にコードと根拠を確認し、変更後は関連する根拠を更新します。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが、作業の質を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成して、MCP サーバーを設定しました。セッション間でカスタマイズを再利用し、チームのニーズに合わせて調整します。指示は規約を定め、スキルは繰り返し作業をまとめ、カスタム エージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選択します。構築前に方針を検討するには **Plan**、対象を絞った変更に関与し続けるには **Interactive**、範囲が明確なタスクには **Autopilot** を使います。定型編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

インフラと同じくらいコンテキストが重要です。何を、なぜ、どのように作るかを明確に伝えると、結果は大きく変わります。

## さらに確認する機能

- `/review` でコード レビュー エージェントに変更を分析してもらいます。
- `/rubber-duck` で問題を整理し、別の視点からフィードバックを得ます。
- `/fleet` で独立したサブタスクを並列に調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを委任します。

## 次のステップ

ツールを上達させる最良の方法は使い続けることです。本番コード、趣味のコード、長年作りたいと思っていた小さなアプリにも活用してください。学んだことをチームと共有し、ドキュメントも確認しましょう。

ターミナルから Tailspin Toys を拡張する場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境を比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプル リクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
