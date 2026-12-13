---
title: "演習 5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム エージェント][previous-lesson] |
|:--|

Agent mode の Copilot は、コードベースを調べ、変更を提案し、ファイルを編集してコマンドを実行します。VS Code の Copilot Chat にはツール呼び出しやファイル編集がリアルタイムに表示されます。差分を確認し、変更ごとに採用または取り消し、追加のプロンプトでエージェントを誘導できます。

この演習では、アクセシビリティ エージェントの作業を監視し、編集内容をレビューして採用し、ハイ コントラストに加えてライト モードも追加するようセッションを誘導します。

## シナリオ

[演習 4][previous-lesson]で使ったアクセシビリティ エージェントが、ハイ コントラスト モードを実装しています。作業中にデザイン チームから、既定のテーマが暗すぎるユーザー向けにライト モードも追加したいという依頼がありました。新しい会話を始めず、既存のセッションに追加作業を依頼します。

## Copilot の進捗を監視する

Copilot Chat ビューには、エージェントが調べたファイル、実行するコマンド、提案する編集が表示されます。各ファイルの編集には差分と **Keep** / **Undo** の操作が表示されます。

1. 演習 4 の Copilot Chat ビューに戻ります。
2. チャットをスクロールし、ツール呼び出し、ファイルの読み取りと編集、実行を求めるターミナル コマンドを確認します。
3. 提案された編集を **Keep** で採用するか、**Undo** で取り消して再試行させます。
4. Chat 上部の **Files changed** で、このセッション中に変更されたすべてのファイルを確認できます。

> [!NOTE]
> ターミナル コマンドなどで許可が必要な場合、エージェントは **Allow** を表示して待機します。内容を確認し、許可してよいコマンドだけを承認してください。

5. エージェントがハイ コントラスト モードを実装し、変更をまとめた最終メッセージを表示するまで待ちます。

## ライト モードを追加するようエージェントを誘導する

同じ会話を続けると、エージェントは変更したコンポーネント、スタイル、local storage の使い方など、前の作業のコンテキストを保持します。

1. Copilot Chat の入力欄で次のプロンプトを送信します。

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. エージェントが既存の変更を調べ、ライト モードを追加する様子を確認します。
3. 各差分をレビューし、**Keep** または **Undo** を選択します。
4. 望まない方向に進んだ場合は入力欄の横にある **Stop** で停止し、追加の説明を送ります。

> [!TIP]
> 進行中のセッションに追加のプロンプトを送ると、最初からやり直さずに調整できます。たとえば、CSS の簡略化、既存の設定 UI への統合、両方の切り替え用キーボード ショートカットの追加を依頼します。

## 変更されたファイルをレビューする

1. VS Code で **Source Control** ビューを開きます。
2. 変更されたファイルの一覧を確認します。Astro コンポーネント、スタイル、関連テストなどが含まれます。
3. いくつかの差分を開き、カスタム エージェントのアクセシビリティ規約、ARIA 属性、キーボード操作、セマンティック HTML、local storage による設定保持を確認します。
4. 問題がなければ **Source Control** パネルから変更をステージしてコミットします。次のレッスンで公開します。

## まとめと次のステップ

Copilot Chat agent mode で、進行中のセッションを監視して誘導しました。ファイル編集を確認して採用または取り消し、追加プロンプトで作業を広げました。次は[アクセシビリティの変更をプル リクエストとして公開します][next-lesson]。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [Agent mode の使用][agent-mode]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
