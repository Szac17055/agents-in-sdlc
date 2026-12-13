---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、コードへのドキュメント追加、関連ゲーム機能の作成、ハイ コントラストとライト モードによるアクセシビリティ改善を Copilot に依頼しました。コードをレビューし、必要に応じてフィードバックを送って改善しましょう。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って作業します。チームのレビューを有効にする前に、ドキュメント、関連ゲーム、アクセシビリティ機能に関する Copilot の変更を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期かつ人間の監督なしで作業するため、安全性を保つための制約があります。

- Copilot はリポジトリへの読み取り権限を持ち、書き込みは作業用ブランチに限られます。
- Cloud agent は GitHub Actions 内に一時的な独立環境を作成して実行されます。
- GitHub Actions ワークフローの実行には、人間の承認が必要です。
- MCP サーバーを含む[外部リソースへのアクセスは既定で制限][agent-firewall]されています。

## 生成されたドキュメントをレビューする

Copilot cloud agent が作成した最初のドキュメント追加 PR を、GitHub.com の標準的な PR 画面で確認します。

> [!NOTE]
> PR に GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。外部リソースや MCP サーバーへのアクセスは既定で制限されているため、これは想定された動作です。必要であれば [cloud agent のファイアウォールを構成または無効化][agent-firewall]できます。

1. github.com でリポジトリを開き、**Pull Requests** を選択します。
2. **Add missing documentation** などのタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR に **[WIP]** が表示されます。作業が完了するまで待ちます。

3. **Files changed** タブを選び、変更を確認します。
4. 追加された TSDoc コメントやその他のドキュメントを確認します。具体的な変更内容は異なります。演習 2 で確認した指示ファイルによる TSDoc、TypeScript 規約、ファイル先頭コメントにも注目します。
5. 問題がなければ **Conversation** タブに戻り、ワークフローの承認待ちを確認します。
6. 承認待ちの場合は **Approve and run workflows** を選びます。チェックにワークフローが表示され、単一 Astro アプリのチェックが成功するまで数分待ちます。

## GitHub Copilot に変更を依頼する

PR のコメントやコード行へのインライン コメントで **@copilot** に依頼できます。Copilot はコメントを確認し、変更に取り組む新しいセッションを開始します。結果は予測できないため、依頼内容の例を示します。

- 各コード ファイルの先頭に、目的を簡潔に説明するコメントを追加する。
- TypeScript と Astro ファイルに TSDoc コメントを追加する。
- Astro アプリの構成を説明する README を作成する。

PR に **@copilot** を含むコメントを追加し、ドキュメントの変更を依頼します。**View Session** で作業を確認し、完了したら **Files changed** タブで新しいコミットをレビューします。必要に応じて反復し、問題がなければドラフトをレビュー可能にしてマージします。

## 関連ゲーム機能をレビューする

1. リポジトリの **Pull Requests** タブで、関連ゲーム機能の PR を開きます。
2. **Files changed** で変更をレビューします。
3. **Conversation** タブでワークフローの承認待ちを確認します。必要なら **Approve and run workflows** を選び、チェックの完了を待ちます。
4. **任意:** Copilot のブランチを Codespace でチェックアウトし、手動でテストします。`<branch-name>` を Copilot が作成したブランチ名 (例: **copilot/fix-8**) に置き換えます。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

変更について、表示する関連ゲームの数やコメント追加などを Copilot に依頼できます。コメントは **Conversation** タブに追加すると、Copilot が新しいセッションで処理します。

## アクセシビリティ機能をレビューする

最後に、カスタム アクセシビリティ エージェントが実装した機能をレビューします。この PR には演習 3 のハイ コントラスト モードと、演習 4 で依頼したライト モードが含まれます。

1. **Pull Requests** タブで **Add high contrast mode to website** などの PR を開きます。
2. **Files changed** タブで変更をレビューします。
3. モードを切り替える UI、設定を保存する local storage、スタイル変更、ARIA 属性やキーボード操作、モード切り替えの JavaScript/TypeScript を確認します。
4. **Conversation** タブでワークフローを承認し、チェックが成功するまで待ちます。
5. **任意:** Codespace でブランチをチェックアウトし、アプリを起動して両方のモードとページ再読み込み後の設定保持を確認します。

アクセシビリティ上の問題や改善点があれば、PR コメントで **@copilot** に変更を依頼します。

## 任意の演習 — 委任を続ける

cloud agent に実際のバックログを割り当て、別の作業を進める習慣をつけましょう。次のような issue を作成できます。

- ゲーム詳細ページに支援者向けの関心フォームを追加する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセス ヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。カスタム指示を確認し、issue を Copilot cloud agent に割り当て、非同期の環境設定・計画・実行を観察しました。アクセシビリティ用のカスタム エージェントを作成して使い、Copilot agents ページからセッションを監視・誘導し、PR をレビューして **@copilot** で変更を依頼し、ワークフローを承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。ほかのハーネスでは、VS Code の Copilot Chat agent mode と MCP 統合、CLI の Plan/Autopilot、スキル、QA エージェント、Playwright MCP、Agent Merge、任意の `/delegate` を使った cloud agent 連携を学べます。

自分のリポジトリでは、リファクタリングやテスト カバレッジの issue を cloud agent に割り当てたり、別分野のカスタム エージェントを作成したり、異なる技術スタック向けの `copilot-setup-steps.yml` を設定したりできます。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
