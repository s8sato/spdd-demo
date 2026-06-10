# Spec/Plan駆動開発 デモ用プロジェクト格納リポジトリ

ドメイン仕様（SPEC.md）と実装計画（PLAN.md）を起点に、Copilot エージェントが実装・検証・コミットのループを自律的に回す開発手法のデモ用リポジトリ。

## 開発手法

- [導入（ユーザー向け）](https://github.com/s8sato/settings/blob/main/.vscode/README.md)
- [詳細仕様（エージェント向け）](https://github.com/s8sato/settings/blob/main/.vscode/blueprints/WORKFLOW.md)

## デモ用プロジェクト

### notes-cli

1. `code notes-cli`
2. プロジェクト直下に [`.vscode/`](https://github.com/s8sato/settings/tree/main/.vscode) をコピー
3. `Developer: Reload Window`
4. リポジトリ規約を確認する。デモでは `FIX_CMD` と `CHECK_CMD` は `true` のまま
5. SPEC を配備する。`.example` 拡張子を削除
   - `.vscode/blueprints/SPEC.example.md`
6. 作業ブランチを切る：`feat/demo`
7. PLAN を配備する。`.example` 拡張子を削除
   - `.vscode/blueprints/feat/demo/PLAN.example.md`
8. `implementor` を選択し「開始」とプロンプト入力
9. 必要に応じて Bypass Approvals し、handoff 時のみユーザーが介入する
   > ⚠️ Autopilot (Preview) は handoff が正しく動作しないため使用しない
10. 全ステップ完了後に `Agent` を選択し `/summarize` をプロンプト入力
