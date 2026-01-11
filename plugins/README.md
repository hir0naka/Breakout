# Tuna Plugins Directory

このディレクトリには、Tunaプラグインのビルド済みZIPファイルが配置されます。

## ディレクトリ構造

```
plugins/
├── tuna-full-2.0.0.zip                  # 完全パッケージ
├── tuna-coding-agents-2.0.0.zip         # コーディングエージェント
├── tuna-business-agents-2.0.0.zip       # ビジネスエージェント
├── tuna-skills-2.0.0.zip                # スキル
├── tuna-commands-2.0.0.zip              # コマンド
├── tuna-hooks-2.0.0.zip                 # Hooks
├── tuna-sensei-2.0.0.zip                # Sensei（教育用）
├── tuna-guardian-2.0.0.zip              # Guardian（障害対応）
└── README.md                            # このファイル
```

## プラグインのビルド方法

各プラグインは以下の構造でZIPファイル化されます：

```
plugin-name/
├── agents/         # エージェント実装
├── skills/         # スキル実装
├── commands/       # コマンド実装
├── hooks/          # Hooks実装
├── package.json    # プラグイン情報
└── README.md       # プラグインドキュメント
```

### ビルドコマンド

```bash
# 開発環境でビルド
npm run build

# プラグインをパッケージング
npm run package

# 全プラグインをビルド
npm run build:all
```

## プラグインの配布

ビルドされたZIPファイルは、GitHub Releasesまたは直接ダウンロード用にホストされます。

### GitHub Releasesの利用

```bash
# リリースを作成
gh release create v2.0.0 \
  plugins/*.zip \
  --title "Tuna Plugins v2.0.0" \
  --notes "Release notes here"
```

### ダウンロードURL

marketplace.json で指定されるURLの形式：

```
https://raw.githubusercontent.com/hir0naka/Breakout/main/plugins/[plugin-name]-[version].zip
```

または GitHub Releases を使用：

```
https://github.com/hir0naka/Breakout/releases/download/v2.0.0/[plugin-name]-[version].zip
```

## 開発者向け情報

プラグイン開発の詳細については、[開発者ガイド](../docs/developer-guide.md) を参照してください。

## 注意事項

- プラグインファイルは`.gitignore`で除外されている場合があります
- 実際の配布にはビルドプロセスが必要です
- セキュリティのため、プラグインには署名が推奨されます
