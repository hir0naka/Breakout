# Tuna Commands

Tuna Commands は、50以上のスラッシュコマンドでワンコマンドで複雑な作業を完了します。

## コマンド一覧

### プロジェクト管理

#### /tuna-init
新規プロジェクトを初期化

```bash
/tuna-init my-project --template react-ts
```

#### /tuna-config
Tuna の設定を管理

```bash
/tuna-config --show
/tuna-config --set key=value
```

#### /tuna-status
現在のプロジェクト状態を表示

```bash
/tuna-status
```

### Git 操作

#### /quick-commit
変更を素早くコミット

```bash
/quick-commit "feat: add new feature"
```

#### /auto-pr
自動でPRを作成

```bash
/auto-pr --base main --title "New Feature"
```

#### /sync-branch
ブランチを同期

```bash
/sync-branch develop
```

### コード生成

#### /gen-component
コンポーネントを生成

```bash
/gen-component UserProfile --with-tests
```

#### /gen-api
APIエンドポイントを生成

```bash
/gen-api users --crud
```

#### /gen-model
データモデルを生成

```bash
/gen-model User --fields "name:string,email:string"
```

#### /gen-test
テストを生成

```bash
/gen-test src/utils/helper.ts
```

### コード品質

#### /fix-all
すべての問題を自動修正

```bash
/fix-all --lint --format --type-check
```

#### /audit
プロジェクト全体を監査

```bash
/audit --security --performance
```

#### /improve
コードを改善

```bash
/improve src/components/LegacyComponent.tsx
```

### テスト

#### /test-run
テストを実行

```bash
/test-run --coverage
```

#### /test-watch
テストをウォッチモードで実行

```bash
/test-watch src/
```

#### /test-report
テストレポートを生成

```bash
/test-report --format html
```

### ドキュメント

#### /doc-all
すべてのドキュメントを生成

```bash
/doc-all
```

#### /changelog
CHANGELOGを自動生成

```bash
/changelog --from v1.0.0 --to v2.0.0
```

#### /api-docs
API ドキュメントを生成

```bash
/api-docs --format swagger
```

### デプロイ

#### /build-prod
プロダクションビルド

```bash
/build-prod --optimize
```

#### /deploy-auto
自動デプロイ

```bash
/deploy-auto production
```

#### /rollback-safe
安全にロールバック

```bash
/rollback-safe v1.2.3
```

### データベース

#### /db-migrate
マイグレーションを実行

```bash
/db-migrate up
```

#### /db-seed
シードデータを投入

```bash
/db-seed --env development
```

#### /db-backup
データベースをバックアップ

```bash
/db-backup --output ./backups
```

### パッケージ管理

#### /deps-update
依存関係を更新

```bash
/deps-update --safe
```

#### /deps-audit
依存関係を監査

```bash
/deps-audit --fix
```

#### /deps-clean
不要な依存関係を削除

```bash
/deps-clean
```

### モニタリング

#### /monitor-start
モニタリングを開始

```bash
/monitor-start --metrics --logs
```

#### /monitor-report
モニタリングレポートを生成

```bash
/monitor-report --last 24h
```

### 開発サーバー

#### /dev-start
開発サーバーを起動

```bash
/dev-start --hot-reload
```

#### /dev-stop
開発サーバーを停止

```bash
/dev-stop
```

### ユーティリティ

#### /search-code
コードを検索

```bash
/search-code "TODO" --exclude node_modules
```

#### /rename-all
一括リネーム

```bash
/rename-all OldName NewName
```

#### /cleanup
プロジェクトをクリーンアップ

```bash
/cleanup --deep
```

#### /benchmark
ベンチマークを実行

```bash
/benchmark src/utils/performance.ts
```

### AI アシスト

#### /explain
コードを説明

```bash
/explain src/complex/algorithm.ts
```

#### /suggest
改善案を提案

```bash
/suggest src/components/
```

#### /debug-help
デバッグを支援

```bash
/debug-help "Cannot read property 'x' of undefined"
```

## コマンドエイリアス

よく使うコマンドにはエイリアスを設定できます。

```bash
/tuna-config --alias qc=/quick-commit
/tuna-config --alias t=/test-run
```

## カスタムコマンド

独自のコマンドを作成することも可能です。

```bash
/tuna create-command my-custom-cmd
```

## 設定

コマンドの動作は `~/.claude/tuna/commands.json` で設定可能です。

```json
{
  "quickCommit": {
    "autoStage": true,
    "conventionalCommits": true
  },
  "deploy": {
    "confirmBeforeDeploy": true,
    "defaultTarget": "staging"
  }
}
```

## トラブルシューティング

よくある問題と解決方法は [FAQ](./faq.md) を参照してください。
