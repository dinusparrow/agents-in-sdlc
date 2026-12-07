---
title: "演習 6 - GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← 前のレッスン: エージェントの監視と管理][previous-lesson] |
| :-- |

## 作業をレビューする

このラボでは、ユーザー体験の改善に関する複数のタスクを GitHub Copilot と進めてきました。エージェントモードでクライアントとサーバーにまたがるフィルター機能を追加し、Playwright MCP サーバーでブラウザーから動作を手動テストしました。その後、カスタムエージェントを使って高コントラストとライトモードの切り替えを実装し、作業中のセッションを調整して範囲を広げました。次はローカルの変更を公開し、チームと同じ方法でレビューします。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。Copilot が生成したものには、引き続きしっかりとしたレビューが必要です。Codespace からアクセシビリティの変更をプッシュし、プルリクエストを作成して、チームに共有する前に差分を確認しましょう。

## アクセシビリティ機能を公開する

[演習 4][exercise-4] と[演習 5][exercise-5]でアクセシビリティ用カスタムエージェントを使って実装した高コントラストとライトモードの切り替えは、Codespace でコミット済みの変更になっています。ブランチをプッシュし、チームがレビューできるようプルリクエストを作成します。

1. Codespace に戻ります。
2. VS Code で **Source Control** ビューを開きます。
3. アクセシビリティの変更がコミット済みであることを確認します。演習 5 から未コミットの変更がある場合は、ここでステージして、`Add high-contrast and light-mode toggles` などの分かりやすいメッセージでコミットします。
4. **Publish Branch** を選択してブランチを公開します (または **...** メニューから **Push** を選択します)。
5. VS Code から github.com で新しいブランチを開くよう促されたら、その案内を選択します。または手動でリポジトリに移動し、ブランチのバナーにある **Compare & pull request** を選択します。
6. `Add high-contrast and light-mode toggles` など、明確なタイトルと変更内容・理由を簡潔にまとめた説明を設定します。
7. **Create pull request** を選択します。
8. PR を開いたら **Files changed** タブを選択して、変更全体をレビューします。特に次の点を確認します。
   - モード切り替え用の UI コンポーネント。
   - ユーザー設定を保存するための local storage の使用。
   - 高コントラストモードとライトモードに関する CSS またはスタイルの変更。
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)。
   - モード切り替えを管理する JavaScript/TypeScript コード。

9. **Conversation** タブに戻ります。
10. ワークフローの承認待ちがある場合は、**Approve and run workflows** を選択します。

    ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

11. ワークフローが完了するまで待ちます。問題がなければ成功します。

> [!TIP]
> アクセシビリティの作業について別の意見が必要ですか。PR コメントで `@copilot` に「この PR にほかの WCAG の問題がないかレビューしてください」や「キーボード操作の改善を提案してください」などと依頼します。Copilot はコメントに対応する新しいセッションを開始します。

## 省略可能な演習 - ローカルでさらに試す

IDE 内でエージェントと反復的に作業することもスキルの1つであり、身に付けるには繰り返しが欠かせません。VS Code から実行できる追加セッションの例を紹介します。

- ゲーム詳細ページに支援者向けの関心フォームを追加する。
- ゲーム一覧ページにページネーションを実装する。
- `src/lib/` のデータアクセスヘルパーに入力検証とエラー処理を追加する。
- アクセシビリティエージェントの対象範囲を広げる。たとえば、サイト全体のキーボードフォーカス順序を監査する。

## まとめ

おめでとうございます。VS Code ハーネスを完了しました。このラボでは、次のことを行いました。

- **Playwright MCP を使って機能を手動テストしました。** Playwright MCP サーバーを追加し、プルリクエストを作成する前に Copilot にブラウザーを操作させてフィルター機能を検証しました。
- **エージェントモードでスタック全体の変更を連携して進めました。** 1つのセッションで、クライアント、サーバー、テストにまたがるフィルター機能を追加しました。
- **カスタムエージェントを使いました。** エージェント選択メニューからアクセシビリティに特化したカスタムエージェントを選び、リポジトリに高コントラストモードを実装する様子を確認しました。
- **エージェントのセッションを管理して調整しました。** 提案された変更をインラインでレビューし、必要なものを受け入れ、ライトモードを追加するプロンプトで作業を広げました。
- **プルリクエストで作業を完了しました。** ローカルの変更を公開し、チームと同じ方法で全体をレビューしました。

## 振り返りと次のステップ

必須の VS Code ハーネスはこれで完了です。ワークショップはここで終えても構いません。

Copilot のエージェント機能をさらに学びたい場合は、ほかのハーネスで異なる環境から関連シナリオを試せます。

- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot モード、スキル、QA カスタムエージェント、Playwright MCP、Agent Merge、コンテキストを保った引き継ぎを使って、ターミナルから2つの変更をレビューしてリリースします。
- ☁️ **[Cloud agent ハーネス](../../cloud/)** — Issue を cloud agent に割り当て、エージェントページからセッションを監視し、プルリクエストを非同期で改善します。

ここで始めた作業をさらに発展させることもできます。[awesome-copilot][awesome-copilot] には、自分のプロジェクトに応用できる指示ファイル、カスタムエージェント、スキルが豊富にあります。

省略可能な拡張として、[Foundry を組み込む][exercise-7]演習では VS Code と Microsoft Foundry Toolkit を使い、モデルを準備し、Backer Concierge をデプロイしてサイトに接続します。

## リソース

- [GitHub Copilot][github-copilot]
- [VS Code の Copilot Chat][copilot-chat-vscode]
- [エージェントモードを使う][agent-mode]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
