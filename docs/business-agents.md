# Tuna Business Agents

Tuna Business Agents は、ビジネスプロセスを自動化する16の専門エージェントを提供します。

## 含まれるエージェント

### マーケティング系

#### 1. MarketingAgent
**マーケティング戦略**
- マーケティングキャンペーン企画
- ターゲット分析
- ROI計算

#### 2. ContentAgent
**コンテンツ作成**
- ブログ記事自動生成
- SNS投稿作成
- ニュースレター作成

#### 3. SEOAgent
**SEO最適化**
- キーワード分析
- メタタグ最適化
- コンテンツSEO改善

#### 4. SocialMediaAgent
**SNS管理**
- 投稿スケジュール管理
- エンゲージメント分析
- トレンド分析

#### 5. EmailAgent
**メールマーケティング**
- メールキャンペーン作成
- A/Bテスト実施
- 開封率分析

#### 6. AdAgent
**広告運用**
- 広告コピー作成
- ターゲティング最適化
- 予算管理

### 営業・顧客管理系

#### 7. SalesAgent
**営業支援**
- 営業資料作成
- 提案書生成
- フォローアップ管理

#### 8. CRMAgent
**顧客管理**
- 顧客データ分析
- セグメンテーション
- リテンション分析

#### 9. CustomerSupportAgent
**カスタマーサポート**
- FAQ自動生成
- チケット分類
- 回答テンプレート作成

### 分析・戦略系

#### 10. AnalyticsAgent
**データ分析**
- ビジネスメトリクス分析
- ダッシュボード作成
- レポート自動生成

#### 11. YouTubeAgent
**動画マーケティング**
- 動画企画立案
- サムネイル提案
- タイトル最適化

#### 12. BrandAgent
**ブランディング**
- ブランド戦略立案
- ブランドガイドライン作成
- 一貫性チェック

#### 13. PRAgent
**広報活動**
- プレスリリース作成
- メディアリスト管理
- 危機管理対応

### プロダクト・戦略系

#### 14. ProductAgent
**プロダクト管理**
- ロードマップ作成
- 機能優先順位付け
- ユーザーフィードバック分析

#### 15. StrategyAgent
**事業戦略**
- 市場分析
- 競合分析
- SWOT分析

#### 16. ReportAgent
**レポート作成**
- 月次レポート自動生成
- KPIダッシュボード
- 経営報告資料作成

## インストール

```bash
/plugin install tuna-business-agents@tuna-official
```

## 使用例

### マーケティングキャンペーン作成
```
/marketing-campaign "新製品ローンチキャンペーン"
```

### 営業資料生成
```
/sales-deck "SaaS製品の提案資料"
```

### データ分析レポート
```
/analytics-report "先月のユーザー行動分析"
```

## 設定

各エージェントは `~/.claude/tuna/business-agents.json` で設定可能です。

```json
{
  "marketing": {
    "defaultTone": "professional",
    "targetAudience": "B2B"
  },
  "analytics": {
    "reportFormat": "pdf",
    "includeTrends": true
  }
}
```

## ベストプラクティス

1. **定期的なデータ更新**: CRMデータを最新に保つ
2. **A/Bテスト**: マーケティング施策は常にテスト
3. **クロスファンクショナル連携**: 複数エージェントを組み合わせて使用

## トラブルシューティング

よくある問題と解決方法は [FAQ](./faq.md) を参照してください。
