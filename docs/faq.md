# Tuna Plugins FAQ

よくある質問と回答をまとめています。

## 一般的な質問

### Q: Tuna とは何ですか？

A: Tuna は、Claude Code を完全自律型AI開発オペレーションプラットフォームに変革するプラグインスイートです。25以上のAIエージェント、22のスキル、50以上のコマンドを提供し、開発からビジネスまで幅広いタスクを自動化します。

### Q: Tuna は無料ですか？

A: はい、Tuna のコアプラグインは全て無料でオープンソースです。Apache 2.0 ライセンスの下で公開されています。

### Q: どのようなプラットフォームで動作しますか？

A: Tuna は Claude Code が動作する全てのプラットフォーム（Windows, macOS, Linux）で動作します。

## インストールに関する質問

### Q: インストール方法を教えてください

A: 以下の3ステップでインストールできます：

```bash
# 1. マーケットプレイスを追加
/marketplace add tuna-official https://raw.githubusercontent.com/hir0naka/Breakout/main/marketplace.json

# 2. フルパッケージをインストール
/plugin install tuna-full@tuna-official

# 3. 動作確認
/help
```

### Q: 特定のプラグインだけインストールできますか？

A: はい、必要なプラグインだけを選択してインストールできます。

```bash
# コーディングエージェントのみ
/plugin install tuna-coding-agents@tuna-official

# ビジネスエージェントのみ
/plugin install tuna-business-agents@tuna-official
```

### Q: インストールに失敗します

A: 以下を確認してください：
1. Claude Code が最新版か確認
2. インターネット接続を確認
3. マーケットプレイスのURLが正しいか確認

```bash
# マーケットプレイス一覧を確認
/marketplace list

# プラグインを再インストール
/plugin uninstall tuna-full@tuna-official
/plugin install tuna-full@tuna-official
```

## 使用方法に関する質問

### Q: どのエージェントを使えばよいですか？

A: タスクの種類によって異なります：

- **コード生成**: CodeGenAgent
- **コードレビュー**: ReviewAgent
- **デプロイ**: DeploymentAgent
- **マーケティング**: MarketingAgent
- **データ分析**: AnalyticsAgent

詳細は [エージェント一覧](./coding-agents.md) を参照してください。

### Q: スキルとコマンドの違いは？

A:
- **スキル**: 特定のタスクを実行する機能単位（例: /test-gen）
- **コマンド**: スキルを組み合わせた複雑な操作（例: /tuna-init）

### Q: カスタムエージェントを作成できますか？

A: はい、Tuna SDK を使用してカスタムエージェントを作成できます。詳細は [開発者ガイド](./developer-guide.md) を参照してください。

## トラブルシューティング

### Q: エージェントが動作しません

A: 以下を試してください：

```bash
# 1. プラグインの状態を確認
/plugin list

# 2. 設定を確認
/tuna-config --show

# 3. ログを確認
/tuna logs --level debug

# 4. プラグインを再起動
/tuna restart
```

### Q: エラーメッセージ "Agent not found" が表示されます

A: エージェントがインストールされているか確認してください：

```bash
# インストール済みエージェントを確認
/tuna agents list

# 該当エージェントを含むプラグインをインストール
/plugin install tuna-coding-agents@tuna-official
```

### Q: Hooks が実行されません

A: Hooks の設定を確認してください：

```bash
# Hooks の状態を確認
/tuna hooks status

# Hooks を有効化
/tuna-config --set hooks.enabled=true

# Hooks を再インストール
/tuna hooks reinstall
```

### Q: パフォーマンスが遅いです

A: 以下の最適化を試してください：

```bash
# 1. 不要なプラグインを無効化
/plugin disable tuna-business-agents@tuna-official

# 2. キャッシュをクリア
/tuna cache clear

# 3. 並列実行を有効化
/tuna-config --set agents.parallel=true

# 4. ログレベルを下げる
/tuna-config --set log.level=error
```

## 設定に関する質問

### Q: 設定ファイルはどこにありますか？

A: 設定ファイルは以下の場所にあります：

- メイン設定: `~/.claude/tuna/config.json`
- エージェント設定: `~/.claude/tuna/agents.json`
- スキル設定: `~/.claude/tuna/skills.json`
- コマンド設定: `~/.claude/tuna/commands.json`
- Hooks設定: `~/.claude/tuna/hooks.json`

### Q: デフォルト設定に戻すには？

A: 以下のコマンドで設定をリセットできます：

```bash
# 全ての設定をリセット
/tuna-config --reset

# 特定の設定のみリセット
/tuna-config --reset agents
```

### Q: 環境変数で設定できますか？

A: はい、環境変数で設定を上書きできます：

```bash
export TUNA_LOG_LEVEL=debug
export TUNA_PARALLEL=true
export TUNA_TIMEOUT=30000
```

## セキュリティに関する質問

### Q: Tuna は安全ですか？

A: はい、Tuna は以下のセキュリティ対策を実装しています：

- オープンソースで監査可能
- 最小権限の原則
- セキュアな依存関係管理
- 定期的なセキュリティアップデート

### Q: APIキーなどの機密情報はどう管理されますか？

A: 機密情報は暗号化されて保存され、必要な時のみ復号化されます。

```bash
# 機密情報を安全に保存
/tuna secrets set API_KEY your-api-key

# 機密情報を取得
/tuna secrets get API_KEY
```

### Q: プラグインに権限を与える必要がありますか？

A: はい、プラグインは必要最小限の権限を要求します。インストール時に確認メッセージが表示されます。

## 開発に関する質問

### Q: カスタムプラグインを開発するには？

A: [開発者ガイド](./developer-guide.md) を参照してください。基本的な流れは：

```bash
# 1. プラグインプロジェクトを作成
/tuna create-plugin my-plugin

# 2. エージェント/スキル/コマンドを実装
# 3. テスト
/tuna test-plugin ./my-plugin

# 4. パッケージング
/tuna package
```

### Q: TypeScript で開発できますか？

A: はい、TypeScript での開発を推奨しています。Tuna SDK は完全な型定義を提供しています。

### Q: デバッグ方法は？

A: デバッグモードを使用してください：

```bash
# デバッグモードで実行
/tuna debug my-agent --input "test"

# 詳細ログを有効化
/tuna-config --set log.level=debug
```

## コミュニティに関する質問

### Q: サポートはどこで受けられますか？

A: 以下のチャンネルでサポートを受けられます：

- [Discord コミュニティ](#)
- [GitHub Issues](https://github.com/hir0naka/Breakout/issues)
- [ドキュメント](https://docs.tuna.dev)

### Q: バグを報告するには？

A: GitHub Issues で報告してください：

```bash
# バグレポートテンプレート
/tuna bug-report
```

### Q: 機能リクエストは？

A: GitHub Issues で機能リクエストを作成してください。コミュニティの投票により優先度が決まります。

### Q: 貢献するには？

A: コントリビューションを歓迎します！

1. リポジトリをフォーク
2. 機能ブランチを作成
3. 変更を実装
4. テストを追加
5. プルリクエストを作成

詳細は [CONTRIBUTING.md](../CONTRIBUTING.md) を参照してください。

## ライセンスに関する質問

### Q: 商用利用できますか？

A: はい、Apache 2.0 ライセンスの下で商用利用が可能です。

### Q: ライセンス条件は？

A: Apache 2.0 ライセンスの主な条件：

- 自由な使用、修正、配布が可能
- ライセンスと著作権表示が必要
- 変更内容の明示が必要
- 特許権の付与

詳細は [LICENSE](../LICENSE) を参照してください。

## その他の質問

### Q: アップデート方法は？

A: 以下のコマンドでアップデートできます：

```bash
# 全プラグインをアップデート
/plugin update-all

# 特定のプラグインをアップデート
/plugin update tuna-full@tuna-official
```

### Q: アンインストール方法は？

A: 以下のコマンドでアンインストールできます：

```bash
# プラグインをアンインストール
/plugin uninstall tuna-full@tuna-official

# マーケットプレイスを削除
/marketplace remove tuna-official
```

### Q: 他のプラグインと併用できますか？

A: はい、Tuna は他のプラグインと併用できるように設計されています。

---

## さらにヘルプが必要な場合

質問が解決しない場合は：

- [Discord コミュニティ](#) に参加
- [GitHub Issues](https://github.com/hir0naka/Breakout/issues) で質問
- Email: support@tuna.dev

**ハッピーコーディング！🐟**
