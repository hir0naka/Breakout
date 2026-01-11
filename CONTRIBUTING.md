# Contributing to Tuna Plugins

Tuna Plugins へのコントリビューションをお待ちしています！このガイドでは、プロジェクトへの貢献方法を説明します。

## 目次

- [行動規範](#行動規範)
- [始める前に](#始める前に)
- [開発環境のセットアップ](#開発環境のセットアップ)
- [コントリビューションの種類](#コントリビューションの種類)
- [プルリクエストの流れ](#プルリクエストの流れ)
- [コーディング規約](#コーディング規約)
- [コミットメッセージ](#コミットメッセージ)
- [テスト](#テスト)
- [ドキュメント](#ドキュメント)

## 行動規範

このプロジェクトは、全ての参加者に敬意を持って接することを期待しています。

### 私たちの約束

- オープンで歓迎的な環境を提供
- 多様な視点と経験を尊重
- 建設的な批判を受け入れる
- コミュニティの最善を考える

## 始める前に

コントリビューションを始める前に：

1. **既存のIssuesを確認**: 同じ問題や提案がないか確認
2. **Discussionに参加**: 大きな変更の場合は事前に議論
3. **ドキュメントを読む**: [開発者ガイド](docs/developer-guide.md)を確認

## 開発環境のセットアップ

### 必要なツール

- Node.js v18以上
- npm または yarn
- Git
- Claude Code CLI

### セットアップ手順

```bash
# 1. リポジトリをフォーク
# GitHubのUIでフォークボタンをクリック

# 2. クローン
git clone https://github.com/YOUR_USERNAME/Breakout.git
cd Breakout

# 3. 依存関係をインストール
npm install

# 4. ビルド
npm run build

# 5. テスト実行
npm test
```

## コントリビューションの種類

### バグ報告

バグを見つけた場合：

1. **再現手順を確認**: バグが再現可能か確認
2. **既存のIssueを検索**: 同じバグが報告されていないか確認
3. **新しいIssueを作成**: テンプレートに従って報告

#### バグ報告テンプレート

```markdown
**バグの説明**
何が起こったかを明確に説明してください。

**再現手順**
1. '...'を実行
2. '...'をクリック
3. '...'を確認

**期待される動作**
何が起こるべきだったかを説明してください。

**スクリーンショット**
該当する場合、スクリーンショットを追加してください。

**環境**
- OS: [e.g. macOS 14.0]
- Claude Code バージョン: [e.g. 1.0.0]
- Tuna バージョン: [e.g. 2.0.0]

**追加情報**
その他の情報があれば記載してください。
```

### 機能リクエスト

新機能を提案する場合：

1. **Discussionで議論**: まず提案を共有
2. **ユースケースを説明**: なぜ必要か説明
3. **実装案を提示**: 可能であれば実装方法を提案

#### 機能リクエストテンプレート

```markdown
**機能の概要**
提案する機能を簡潔に説明してください。

**動機**
なぜこの機能が必要なのか説明してください。

**提案する解決策**
どのように実装すべきか説明してください。

**代替案**
検討した代替案があれば記載してください。

**追加情報**
その他の情報があれば記載してください。
```

### コード貢献

コードを貢献する場合：

1. **Issueを確認/作成**: 取り組む問題を明確に
2. **ブランチを作成**: `feature/your-feature-name`
3. **実装**: コーディング規約に従う
4. **テスト追加**: 新機能やバグ修正にテストを追加
5. **プルリクエスト作成**: テンプレートに従う

### ドキュメント改善

ドキュメントの改善は常に歓迎です：

- タイポ修正
- 説明の改善
- 例の追加
- 翻訳

## プルリクエストの流れ

### 1. ブランチ作成

```bash
# mainブランチから最新の変更を取得
git checkout main
git pull origin main

# 新しいブランチを作成
git checkout -b feature/your-feature-name
```

ブランチ名の規則：
- `feature/`: 新機能
- `fix/`: バグ修正
- `docs/`: ドキュメント
- `refactor/`: リファクタリング
- `test/`: テスト追加

### 2. 変更を実装

```bash
# ファイルを編集
# ...

# 変更を確認
git status
git diff

# ステージング
git add .

# コミット
git commit -m "feat: add new feature"
```

### 3. テスト実行

```bash
# ユニットテスト
npm test

# リント
npm run lint

# ビルド確認
npm run build
```

### 4. プッシュ

```bash
git push origin feature/your-feature-name
```

### 5. プルリクエスト作成

GitHubで：
1. "Compare & pull request" をクリック
2. テンプレートに従って説明を記入
3. "Create pull request" をクリック

#### プルリクエストテンプレート

```markdown
**変更の概要**
この PR で何を変更したか説明してください。

**関連 Issue**
Fixes #123

**変更の種類**
- [ ] バグ修正
- [ ] 新機能
- [ ] 破壊的変更
- [ ] ドキュメント更新

**テスト方法**
どのようにテストしたか説明してください。

**チェックリスト**
- [ ] コードが規約に従っている
- [ ] テストを追加した
- [ ] ドキュメントを更新した
- [ ] 全てのテストが通過する
```

## コーディング規約

### TypeScript/JavaScript

```typescript
// ✓ 良い例
function processData(input: string): Result {
  const trimmed = input.trim();
  return {
    success: true,
    data: trimmed
  };
}

// ✗ 悪い例
function processData(input) {
  return {success:true,data:input.trim()}
}
```

### スタイル

- インデント: 2スペース
- セミコロン: 使用する
- クォート: シングルクォート
- 末尾カンマ: ES5スタイル

### ESLintとPrettier

```bash
# コードフォーマット
npm run format

# リント実行
npm run lint

# 自動修正
npm run lint:fix
```

## コミットメッセージ

[Conventional Commits](https://www.conventionalcommits.org/) を使用します。

### 形式

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Type

- `feat`: 新機能
- `fix`: バグ修正
- `docs`: ドキュメント
- `style`: フォーマット
- `refactor`: リファクタリング
- `test`: テスト
- `chore`: その他

### 例

```bash
# 新機能
git commit -m "feat(agent): add CodeGenAgent"

# バグ修正
git commit -m "fix(review): handle null values"

# ドキュメント
git commit -m "docs: update README with examples"

# 破壊的変更
git commit -m "feat(api)!: change agent interface

BREAKING CHANGE: Agent.execute() now requires context parameter"
```

## テスト

### テスト作成

```typescript
// MyAgent.test.ts
import { MyAgent } from '../agents/MyAgent';

describe('MyAgent', () => {
  let agent: MyAgent;

  beforeEach(() => {
    agent = new MyAgent();
  });

  it('should execute successfully', async () => {
    const result = await agent.execute({
      input: 'test'
    });

    expect(result.success).toBe(true);
  });

  it('should handle errors', async () => {
    const result = await agent.execute({
      input: null
    });

    expect(result.success).toBe(false);
  });
});
```

### テスト実行

```bash
# 全テスト
npm test

# ウォッチモード
npm test -- --watch

# カバレッジ
npm test -- --coverage

# 特定のファイル
npm test MyAgent.test.ts
```

## ドキュメント

### コメント

```typescript
/**
 * データを処理するエージェント
 *
 * @example
 * ```typescript
 * const agent = new MyAgent();
 * const result = await agent.execute({ input: 'data' });
 * ```
 */
export class MyAgent extends Agent {
  /**
   * エージェントを実行
   *
   * @param context - 実行コンテキスト
   * @returns 実行結果
   */
  async execute(context: AgentContext): Promise<AgentResult> {
    // ...
  }
}
```

### README更新

新機能を追加した場合、READMEを更新してください：

- インストール手順
- 使用例
- API リファレンス

## レビュープロセス

プルリクエストは、以下の基準でレビューされます：

1. **コード品質**: 規約に従っているか
2. **テスト**: 適切なテストがあるか
3. **ドキュメント**: 必要なドキュメントがあるか
4. **パフォーマンス**: パフォーマンスへの影響
5. **セキュリティ**: セキュリティリスクがないか

## リリースプロセス

メンテナーがリリースを担当します：

1. バージョン番号の決定（SemVer）
2. CHANGELOG の更新
3. タグの作成
4. npm への公開
5. GitHub Release の作成

## 質問がある場合

- [Discord コミュニティ](#)
- [GitHub Discussions](https://github.com/hir0naka/Breakout/discussions)
- Email: contribute@tuna.dev

---

**ありがとうございます！あなたの貢献がTunaをより良くします。🐟**
