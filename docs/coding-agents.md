# Tuna Coding Agents

Tuna Coding Agents は、開発プロセスを自動化する9つの専門エージェントを提供します。

## 含まれるエージェント

### 1. CoordinatorAgent
**タスク調整・分散**
- 複数のエージェント間でタスクを調整
- 並列処理の最適化
- リソース管理

### 2. CodeGenAgent
**コード自動生成**
- 要件からコードを自動生成
- ベストプラクティスの適用
- 複数言語対応

### 3. ReviewAgent
**コードレビュー**
- 自動コードレビュー
- セキュリティチェック
- パフォーマンス分析

### 4. PRAgent
**PR自動作成**
- プルリクエストの自動作成
- 変更内容の自動説明
- レビュアーの自動アサイン

### 5. DeploymentAgent
**デプロイ管理**
- CI/CDパイプラインの管理
- 自動デプロイ
- ロールバック対応

### 6. TestAgent
**テスト自動実行**
- ユニットテスト自動生成
- テストカバレッジ分析
- 継続的テスト実行

### 7. RefactorAgent
**リファクタリング支援**
- コード品質改善
- 技術的負債の解消
- パターン適用

### 8. DebugAgent
**デバッグ支援**
- バグの自動検出
- 修正提案
- ログ分析

### 9. DocAgent
**ドキュメント自動生成**
- API ドキュメント生成
- README 自動更新
- コメント自動追加

## インストール

```bash
/plugin install tuna-coding-agents@tuna-official
```

## 使用例

### コード生成
```
/codegen 「ユーザー認証機能を実装してください」
```

### コードレビュー
```
/review src/auth/login.ts
```

### PR作成
```
/create-pr "ユーザー認証機能の追加"
```

## 設定

各エージェントは `~/.claude/tuna/coding-agents.json` で設定可能です。

```json
{
  "codeGen": {
    "defaultLanguage": "typescript",
    "framework": "react"
  },
  "review": {
    "strictMode": true,
    "securityCheck": true
  }
}
```

## トラブルシューティング

よくある問題と解決方法は [FAQ](./faq.md) を参照してください。
