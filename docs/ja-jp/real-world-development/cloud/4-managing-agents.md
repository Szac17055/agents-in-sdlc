---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー体験の改善と機能追加に関する3つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、進行状況を監視することも大切です。

GitHub の[エージェント ページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがあります。ここでは、開いている PR を持つすべてのタスクを確認し、実行内容を調べ、進行中のセッションを誘導できます。

このレッスンでは、エージェント ページを使ってタスクを監視し、実行中のセッションに追加機能を依頼します。

## シナリオ

チームはハイ コントラスト モードに加えてライト モードも追加したいと考えています。サイトのスタイルと切り替え機能を変更している最中なので、既存のセッションを誘導して両方を実装してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン領域と左側の一覧にあるタスクを確認します。コードのドキュメント追加、ゲームを変更する API の生成、Web サイトへのハイ コントラスト モード追加などが表示されます。
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。リポジトリのチェックアウト、環境作成、MCP サーバー設定、タスクを完了するための各種処理などが表示されます。

> [!NOTE]
> 表示される手順は、作業の状態や Copilot が選んだ方法によって異なります。

4. 右側の PR パネルで、PR と変更されたファイルを確認します。

## cloud agent を誘導する

ハイ コントラスト モードの作業中に、ライト モードの切り替えも追加するよう依頼します。

1. ハイ コントラスト モードのセッションを選択します。タイトルは Copilot が付けた名前や作業状態によって異なります。

   ![Mission control の Accessibility セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが終わり、作業が始まったことを示すメッセージが表示されるまで待ちます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Agents ページでアクティブなセッションを誘導するダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して送信します。
5. Copilot がプロンプトを受け取り、作業に取り込むことを確認します。

## Copilot に作業を続けてもらう

Copilot は現在進めている手順を終えた後、新しい依頼を作業に取り込みます。完了まで数分かかることがあります。その間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot agents ページを使って cloud agent のタスクを監視し、進行中のセッションに追加機能を依頼しました。次は Copilot が作成した PR を[反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
