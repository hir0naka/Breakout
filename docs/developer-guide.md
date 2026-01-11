# Tuna 開発者ガイド

Tunaのプラグインシステムを使って、独自のエージェント、スキル、コマンドを作成する方法を解説します。

## 目次

1. [開発環境のセットアップ](#開発環境のセットアップ)
2. [カスタムエージェントの作成](#カスタムエージェントの作成)
3. [カスタムスキルの作成](#カスタムスキルの作成)
4. [カスタムコマンドの作成](#カスタムコマンドの作成)
5. [カスタムHooksの作成](#カスタムhooksの作成)
6. [テストとデバッグ](#テストとデバッグ)
7. [プラグインの公開](#プラグインの公開)

## 開発環境のセットアップ

### 必要なツール

```bash
# Node.js (v18以上)
node --version

# Claude Code CLI
claude --version

# Tuna CLI
/tuna --version
```

### 開発用プロジェクト作成

```bash
# プラグイン開発用プロジェクト作成
/tuna create-plugin my-custom-plugin

# ディレクトリ構造
my-custom-plugin/
├── agents/          # カスタムエージェント
├── skills/          # カスタムスキル
├── commands/        # カスタムコマンド
├── hooks/           # カスタムHooks
├── tests/           # テスト
├── package.json
└── tuna.config.json
```

## カスタムエージェントの作成

### エージェントの基本構造

```typescript
// agents/MyCustomAgent.ts
import { Agent, AgentContext, AgentResult } from '@tuna/sdk';

export class MyCustomAgent extends Agent {
  name = 'my-custom-agent';
  description = 'カスタムエージェントの説明';
  version = '1.0.0';

  async execute(context: AgentContext): Promise<AgentResult> {
    // エージェントのロジック
    const { input, options } = context;

    try {
      // 処理を実行
      const result = await this.performTask(input);

      return {
        success: true,
        data: result,
        message: 'タスク完了'
      };
    } catch (error) {
      return {
        success: false,
        error: error.message
      };
    }
  }

  private async performTask(input: any): Promise<any> {
    // 実際の処理
    return { processed: input };
  }
}
```

### エージェントの登録

```typescript
// agents/index.ts
import { MyCustomAgent } from './MyCustomAgent';

export default {
  agents: [
    new MyCustomAgent()
  ]
};
```

### エージェントのテスト

```typescript
// tests/MyCustomAgent.test.ts
import { MyCustomAgent } from '../agents/MyCustomAgent';

describe('MyCustomAgent', () => {
  it('should execute successfully', async () => {
    const agent = new MyCustomAgent();
    const result = await agent.execute({
      input: 'test input',
      options: {}
    });

    expect(result.success).toBe(true);
  });
});
```

## カスタムスキルの作成

### スキルの基本構造

```typescript
// skills/my-custom-skill.ts
import { Skill, SkillContext, SkillResult } from '@tuna/sdk';

export class MyCustomSkill extends Skill {
  name = 'my-custom-skill';
  description = 'カスタムスキルの説明';
  command = '/my-custom-skill';

  async execute(context: SkillContext): Promise<SkillResult> {
    const { args, flags } = context;

    // スキルのロジック
    console.log('Executing custom skill...');

    return {
      success: true,
      message: 'スキル実行完了'
    };
  }

  // オプション: スキルのヘルプ
  help(): string {
    return `
      使用方法: /my-custom-skill [options]

      オプション:
        --option1    オプション1の説明
        --option2    オプション2の説明

      例:
        /my-custom-skill --option1 value1
    `;
  }
}
```

### スキルの登録

```typescript
// skills/index.ts
import { MyCustomSkill } from './my-custom-skill';

export default {
  skills: [
    new MyCustomSkill()
  ]
};
```

## カスタムコマンドの作成

### コマンドの基本構造

```typescript
// commands/my-command.ts
import { Command, CommandContext } from '@tuna/sdk';

export class MyCommand extends Command {
  name = 'my-command';
  description = 'カスタムコマンドの説明';
  aliases = ['mc', 'custom'];

  async execute(context: CommandContext): Promise<void> {
    const { args, options } = context;

    console.log('Executing my command...');

    // コマンドのロジック
    if (options.verbose) {
      console.log('Verbose mode enabled');
    }

    // 結果を返す
    this.success('コマンド実行完了');
  }

  // オプション定義
  options() {
    return [
      {
        name: 'verbose',
        alias: 'v',
        type: 'boolean',
        description: '詳細出力'
      },
      {
        name: 'output',
        alias: 'o',
        type: 'string',
        description: '出力先'
      }
    ];
  }
}
```

## カスタムHooksの作成

### Hookの基本構造

```typescript
// hooks/my-hook.ts
import { Hook, HookContext, HookResult } from '@tuna/sdk';

export class MyHook extends Hook {
  name = 'my-custom-hook';
  type = 'pre-commit'; // or 'post-commit', 'pre-push', etc.

  async execute(context: HookContext): Promise<HookResult> {
    const { files, branch } = context;

    console.log(`Running hook on ${files.length} files...`);

    // Hookのロジック
    const isValid = await this.validate(files);

    if (!isValid) {
      return {
        success: false,
        error: 'Validation failed'
      };
    }

    return {
      success: true,
      message: 'Validation passed'
    };
  }

  private async validate(files: string[]): Promise<boolean> {
    // バリデーションロジック
    return true;
  }
}
```

## テストとデバッグ

### ユニットテスト

```typescript
// tests/setup.ts
import '@tuna/test-utils';

// tests/my-agent.test.ts
import { MyCustomAgent } from '../agents/MyCustomAgent';
import { mockContext } from '@tuna/test-utils';

describe('MyCustomAgent', () => {
  let agent: MyCustomAgent;

  beforeEach(() => {
    agent = new MyCustomAgent();
  });

  it('should handle valid input', async () => {
    const context = mockContext({ input: 'valid' });
    const result = await agent.execute(context);

    expect(result.success).toBe(true);
  });

  it('should handle invalid input', async () => {
    const context = mockContext({ input: 'invalid' });
    const result = await agent.execute(context);

    expect(result.success).toBe(false);
  });
});
```

### デバッグモード

```bash
# デバッグモードで実行
/tuna debug my-custom-agent

# ログレベル設定
/tuna-config --set debug.level=verbose
```

### ローカルテスト

```bash
# ローカルでプラグインをテスト
/tuna test-plugin ./my-custom-plugin

# 特定のエージェントをテスト
/tuna test-agent my-custom-agent --input "test data"
```

## プラグインの公開

### パッケージング

```bash
# プラグインをビルド
cd my-custom-plugin
npm run build

# プラグインをパッケージング
/tuna package
```

### marketplace.json の作成

```json
{
  "name": "my-marketplace",
  "plugins": [
    {
      "name": "my-custom-plugin",
      "version": "1.0.0",
      "displayName": "My Custom Plugin",
      "description": "カスタムプラグインの説明",
      "downloadUrl": "https://example.com/plugins/my-custom-plugin-1.0.0.zip",
      "tags": ["custom", "utility"],
      "license": "MIT"
    }
  ]
}
```

### GitHub Releases での公開

```bash
# GitHubリリースを作成
gh release create v1.0.0 \
  my-custom-plugin-1.0.0.zip \
  --title "v1.0.0" \
  --notes "初回リリース"
```

### マーケットプレイスへの登録

```bash
# マーケットプレイスに登録申請
/tuna submit-plugin my-custom-plugin
```

## ベストプラクティス

### 1. エラーハンドリング

```typescript
try {
  const result = await riskyOperation();
  return { success: true, data: result };
} catch (error) {
  console.error('Error:', error);
  return { success: false, error: error.message };
}
```

### 2. 型安全性

```typescript
interface MyAgentInput {
  data: string;
  options?: {
    format?: 'json' | 'xml';
  };
}

async execute(context: AgentContext<MyAgentInput>): Promise<AgentResult> {
  // 型安全な実装
}
```

### 3. ドキュメント

```typescript
/**
 * カスタムエージェント
 *
 * @description データを処理するエージェント
 * @example
 * ```
 * const agent = new MyCustomAgent();
 * const result = await agent.execute({ input: 'data' });
 * ```
 */
export class MyCustomAgent extends Agent {
  // ...
}
```

### 4. バージョニング

Semantic Versioning (SemVer) に従う:
- MAJOR: 互換性のない変更
- MINOR: 後方互換性のある機能追加
- PATCH: 後方互換性のあるバグ修正

## リソース

- [Tuna SDK ドキュメント](https://docs.tuna.dev/sdk)
- [APIリファレンス](https://docs.tuna.dev/api)
- [サンプルプラグイン](https://github.com/tuna-plugins/examples)
- [Discord コミュニティ](#)

## サポート

質問や問題がある場合は:
- [GitHub Issues](https://github.com/hir0naka/Breakout/issues)
- [Discord コミュニティ](#)
- Email: support@tuna.dev
