# Tuna Skills

Tuna Skills は、開発効率を劇的に向上させる22のスキルを提供します。

## スキル一覧

### 開発スキル

#### 1. /quick-start
新規プロジェクトを素早く立ち上げ

**使用例:**
```bash
/quick-start react-app my-app
```

#### 2. /scaffold
コンポーネント、モデル、コントローラーなどのボイラープレートを生成

**使用例:**
```bash
/scaffold component UserProfile
```

#### 3. /optimize
コードのパフォーマンスを最適化

**使用例:**
```bash
/optimize src/utils/dataProcessor.ts
```

#### 4. /refactor
コードをリファクタリング

**使用例:**
```bash
/refactor src/legacy/oldModule.js
```

#### 5. /test-gen
テストコードを自動生成

**使用例:**
```bash
/test-gen src/services/auth.ts
```

### レビュースキル

#### 6. /code-review
包括的なコードレビュー

**使用例:**
```bash
/code-review --strict
```

#### 7. /security-check
セキュリティ脆弱性をチェック

**使用例:**
```bash
/security-check src/
```

#### 8. /performance-audit
パフォーマンス監査

**使用例:**
```bash
/performance-audit
```

### ドキュメンテーション

#### 9. /doc-gen
ドキュメントを自動生成

**使用例:**
```bash
/doc-gen src/api/
```

#### 10. /api-spec
API仕様書を生成

**使用例:**
```bash
/api-spec --format openapi
```

#### 11. /readme-update
READMEを自動更新

**使用例:**
```bash
/readme-update
```

### デプロイメント

#### 12. /deploy
アプリケーションをデプロイ

**使用例:**
```bash
/deploy production
```

#### 13. /rollback
前のバージョンにロールバック

**使用例:**
```bash
/rollback v1.2.3
```

#### 14. /health-check
システムヘルスチェック

**使用例:**
```bash
/health-check
```

### データベース

#### 15. /migration
データベースマイグレーションを生成

**使用例:**
```bash
/migration add-user-table
```

#### 16. /seed
シードデータを生成

**使用例:**
```bash
/seed users --count 100
```

### 分析スキル

#### 17. /analyze-deps
依存関係を分析

**使用例:**
```bash
/analyze-deps
```

#### 18. /bundle-size
バンドルサイズを分析

**使用例:**
```bash
/bundle-size
```

#### 19. /code-metrics
コードメトリクスを計測

**使用例:**
```bash
/code-metrics src/
```

### ユーティリティ

#### 20. /format
コードを自動フォーマット

**使用例:**
```bash
/format --style prettier
```

#### 21. /lint
コードをリント

**使用例:**
```bash
/lint --fix
```

#### 22. /clean
不要なファイルを削除

**使用例:**
```bash
/clean node_modules dist
```

## スキルの組み合わせ

複数のスキルを組み合わせることで、より強力なワークフローを構築できます。

### 例: 新機能開発フロー
```bash
# 1. コンポーネント生成
/scaffold component NewFeature

# 2. テスト生成
/test-gen src/components/NewFeature.tsx

# 3. コードレビュー
/code-review

# 4. ドキュメント更新
/doc-gen src/components/

# 5. デプロイ
/deploy staging
```

## カスタムスキル

独自のスキルを作成することも可能です。

```bash
/tuna create-skill my-custom-skill
```

詳細は [開発者ガイド](./developer-guide.md) を参照してください。

## 設定

スキルの動作は `~/.claude/tuna/skills.json` で設定可能です。

```json
{
  "scaffold": {
    "defaultTemplate": "typescript",
    "includeTests": true
  },
  "deploy": {
    "defaultEnvironment": "staging",
    "confirmBeforeDeploy": true
  }
}
```

## トラブルシューティング

よくある問題と解決方法は [FAQ](./faq.md) を参照してください。
