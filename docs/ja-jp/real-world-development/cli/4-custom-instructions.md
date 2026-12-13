---
title: "レッスン 4 - カスタム指示で Copilot を導く"
description: "リポジトリの指示を確認し、ドキュメントの規約を追加して、フィルター機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使う際は、コンテキストが重要です。作業方法に指定がある場合、そのガイダンスを Copilot が参照できるようにします。[指示ファイル][instruction-files]では、必要なコードだけでなく、その構成方法も伝えられます。フィルター機能を実装したので、Copilot が参照した指示を確認し、ドキュメントの規約を追加して、コードに適用します。

このレッスンでは、次の操作を行います。

- リポジトリの指示ファイルとパスごとの指示ファイルがエージェントに適用される方法を確認します。
- コーディング規約に従うよう指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には開発規約があります。コメントにはコードの繰り返しではなく意図や自明でない判断を記述すること、`db/` と `src/lib/` のエクスポート関数には TSDoc/JSDoc で目的・引数・戻り値 (該当する場合は注入可能な `db` 引数を含む) を記述すること、再利用可能な Astro コンポーネントには `Props` の契約を文書化すること、関連コードが変わったらコメントも更新すること、既存の書式と lint の指針を維持することです。指示ファイルを使い、Copilot がこれらの慣行に沿って作業できるようにします。

## 指示ファイル

カスタム指示では、コーディング スタイルや要件を Copilot に伝えられます。使用するライブラリ、規約、コメントの書き方などを指定できます。リポジトリ全体にも、特定のファイルやタスクにも指示を設定できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリへのすべてのリクエストで Copilot に送られる単一ファイルです。技術スタック、プロジェクトの概要、共通のガイダンスなど、ほとんどのチャットや CLI リクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル形式、タスク向けのガイダンスです。

> [!NOTE]
> ほかの指示形式への対応状況は環境によって異なります。形式に依存する前に、[カスタム指示の対応状況][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

1. Codespace に戻ります。
2. Codespaces エディターで `.github/copilot-instructions.md` を開きます。
3. プロジェクトの説明とコーディング ガイダンスを確認します。これらの指示は、このリポジトリでの Copilot とのすべてのやりとりに適用されます。
4. `.github/instructions` フォルダーを開き、Astro、Drizzle データレイヤー、テストなどの指示を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が対象ファイルを指定する glob であることを確認します。
6. `.github/instructions/drizzle.instructions.md` のほかの指示ファイルやプロジェクト ファイルへのリンクを確認します。指示を小さく再利用可能な単位に分け、例を参照できます。

## チームのガイダンスに合わせて指示を更新する

新しい TypeScript に TSDoc コメントを追加するため、`copilot-instructions.md` を更新します。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを見つけます。
2. 最後の箇条書きに次の規則を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。指示を適用するため、フィルター機能の会話を終了して再開します。

1. 会話が開いている場合は `/exit` で終了します。Copilot CLI は会話を自動保存します。
2. `game-filters-cli` ブランチでリポジトリのルートから再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたら、フィルター機能の会話を選び、`game-filters-cli` ブランチであることを確認します。
3. Copilot に更新したガイダンスの適用を依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力して変更された TypeScript ファイルを確認し、追加された TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルを使う方法を確認し、新しい規約を機能に適用しました。次は[再利用可能な quality-checks スキルをカスタマイズして実行し][next-lesson]、テストと lint を一貫して実施します。

## リソース

- [Copilot CLI のカスタム指示を追加する][instruction-files]
- [カスタム指示の対応状況][custom-instructions-support]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
