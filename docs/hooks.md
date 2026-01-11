# Tuna Hooks

Tuna Hooks は、Pre/Post Tool Hooksでワークフローを完全自動化します。

## Hooksとは？

Hooksは、特定のイベント（ツール実行前後、コミット前後など）に自動実行されるスクリプトです。これにより、開発ワークフローを完全に自動化できます。

## 利用可能なHooks

### Pre Hooks（処理前）

#### pre-commit
コミット前に実行

```json
{
  "pre-commit": {
    "enabled": true,
    "tasks": [
      "lint",
      "format",
      "test"
    ]
  }
}
```

#### pre-push
プッシュ前に実行

```json
{
  "pre-push": {
    "enabled": true,
    "tasks": [
      "test-full",
      "build",
      "security-check"
    ]
  }
}
```

#### pre-deploy
デプロイ前に実行

```json
{
  "pre-deploy": {
    "enabled": true,
    "tasks": [
      "test-e2e",
      "build-production",
      "backup-database"
    ]
  }
}
```

#### pre-read
ファイル読み込み前に実行

```json
{
  "pre-read": {
    "enabled": true,
    "tasks": [
      "decrypt-sensitive-files"
    ]
  }
}
```

#### pre-write
ファイル書き込み前に実行

```json
{
  "pre-write": {
    "enabled": true,
    "tasks": [
      "backup-file",
      "format-code"
    ]
  }
}
```

### Post Hooks（処理後）

#### post-commit
コミット後に実行

```json
{
  "post-commit": {
    "enabled": true,
    "tasks": [
      "notify-team",
      "update-changelog"
    ]
  }
}
```

#### post-push
プッシュ後に実行

```json
{
  "post-push": {
    "enabled": true,
    "tasks": [
      "trigger-ci",
      "notify-slack"
    ]
  }
}
```

#### post-deploy
デプロイ後に実行

```json
{
  "post-deploy": {
    "enabled": true,
    "tasks": [
      "health-check",
      "smoke-test",
      "notify-deployment"
    ]
  }
}
```

#### post-read
ファイル読み込み後に実行

```json
{
  "post-read": {
    "enabled": true,
    "tasks": [
      "log-access",
      "analyze-content"
    ]
  }
}
```

#### post-write
ファイル書き込み後に実行

```json
{
  "post-write": {
    "enabled": true,
    "tasks": [
      "git-add",
      "generate-docs"
    ]
  }
}
```

## 設定方法

Hooksは `~/.claude/tuna/hooks.json` で設定します。

```json
{
  "hooks": {
    "pre-commit": {
      "enabled": true,
      "parallel": true,
      "tasks": [
        {
          "name": "lint",
          "command": "npm run lint",
          "failOnError": true
        },
        {
          "name": "format",
          "command": "npm run format",
          "failOnError": false
        },
        {
          "name": "test",
          "command": "npm test",
          "failOnError": true
        }
      ]
    },
    "post-commit": {
      "enabled": true,
      "tasks": [
        {
          "name": "notify",
          "command": "echo 'Commit successful!'",
          "failOnError": false
        }
      ]
    }
  }
}
```

## カスタムHooks

独自のHooksを作成できます。

### Hook作成例

```javascript
// custom-hook.js
module.exports = {
  name: 'custom-validation',
  async execute(context) {
    // カスタムバリデーションロジック
    const isValid = await validateCode(context.files);

    if (!isValid) {
      throw new Error('Validation failed');
    }

    return {
      success: true,
      message: 'Validation passed'
    };
  }
};
```

### Hook登録

```json
{
  "hooks": {
    "pre-commit": {
      "enabled": true,
      "tasks": [
        {
          "name": "custom-validation",
          "script": "./hooks/custom-hook.js",
          "failOnError": true
        }
      ]
    }
  }
}
```

## 条件付き実行

特定の条件下でのみHooksを実行することも可能です。

```json
{
  "hooks": {
    "pre-commit": {
      "enabled": true,
      "conditions": {
        "branch": ["main", "develop"],
        "filePattern": "*.ts"
      },
      "tasks": [
        {
          "name": "strict-lint",
          "command": "npm run lint:strict"
        }
      ]
    }
  }
}
```

## エラーハンドリング

Hooksのエラーハンドリング設定。

```json
{
  "hooks": {
    "pre-commit": {
      "enabled": true,
      "errorHandling": {
        "mode": "strict",
        "retryCount": 3,
        "timeout": 30000
      },
      "tasks": [...]
    }
  }
}
```

## 通知設定

Hooksの実行結果を通知できます。

```json
{
  "notifications": {
    "slack": {
      "enabled": true,
      "webhookUrl": "https://hooks.slack.com/...",
      "events": ["pre-deploy", "post-deploy"]
    },
    "email": {
      "enabled": true,
      "recipients": ["team@example.com"],
      "events": ["post-deploy"]
    }
  }
}
```

## ベストプラクティス

### 1. 軽量なPre Hooks
Pre Hooksは実行時間が短いタスクに限定する。

```json
{
  "pre-commit": {
    "tasks": [
      "lint",        // ✓ 速い
      "format"       // ✓ 速い
      // "test-e2e"  // ✗ 遅い（post-commitに移動）
    ]
  }
}
```

### 2. 並列実行
独立したタスクは並列実行する。

```json
{
  "parallel": true,
  "tasks": [
    "lint",
    "type-check",
    "security-scan"
  ]
}
```

### 3. 適切なエラーハンドリング
重要なタスクのみ `failOnError: true` に設定。

```json
{
  "tasks": [
    {
      "name": "test",
      "failOnError": true    // テスト失敗時はコミット阻止
    },
    {
      "name": "notify",
      "failOnError": false   // 通知失敗は無視
    }
  ]
}
```

## トラブルシューティング

### Hookが実行されない

```bash
# Hooksの状態を確認
/tuna hooks status

# Hooksを再インストール
/tuna hooks reinstall
```

### Hook実行が遅い

```bash
# 実行時間を計測
/tuna hooks benchmark

# 並列実行を有効化
/tuna-config --set hooks.parallel=true
```

## 高度な使用例

### CI/CD統合

```json
{
  "hooks": {
    "post-push": {
      "tasks": [
        {
          "name": "trigger-ci",
          "command": "curl -X POST https://ci.example.com/trigger"
        }
      ]
    }
  }
}
```

### 自動ドキュメント更新

```json
{
  "hooks": {
    "post-write": {
      "conditions": {
        "filePattern": "src/**/*.ts"
      },
      "tasks": [
        {
          "name": "update-docs",
          "command": "npm run doc-gen"
        }
      ]
    }
  }
}
```

詳細は [開発者ガイド](./developer-guide.md) を参照してください。
