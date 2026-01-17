# データカタログ（データ定義書）

EC分析基盤のデータ定義書です。

---

## ビジネス用語辞典

| 用語 | 定義 | 計算式 |
|------|------|--------|
| 売上 | 税込の販売金額合計 | SUM(total_amount) |
| 粗利 | 売上から原価を引いた金額 | 売上 - 原価 |
| アクティブユーザー | 過去30日に1回以上購入した顧客 | last_order_date >= 30日前 |
| リピーター | 2回以上購入した顧客 | order_count >= 2 |
| 客単価 | 1注文あたりの平均金額 | 売上 / 注文件数 |
| コンバージョン率 | 購入者 / サイト訪問者 | buyers / visitors * 100 |

---

## テーブル定義

### customers（顧客マスタ）

| カラム名 | データ型 | 説明 | NULL | 例 |
|----------|----------|------|------|-----|
| customer_id | STRING | 顧客ID（主キー） | No | C0001 |
| customer_name | STRING | 顧客名 | No | 田中太郎 |
| age | INTEGER | 年齢 | No | 35 |
| prefecture | STRING | 都道府県 | Yes | 東京都 |

- **オーナー**: マーケティング部
- **更新頻度**: 日次（毎朝6時）
- **データソース**: ECサイト会員DB

---

### products（商品マスタ）

| カラム名 | データ型 | 説明 | NULL | 例 |
|----------|----------|------|------|-----|
| product_id | STRING | 商品ID（主キー） | No | P0001 |
| product_name | STRING | 商品名 | No | Tシャツ |
| category | STRING | カテゴリ | No | 衣類 |
| price | INTEGER | 販売価格（税込） | No | 2980 |

- **オーナー**: 商品部
- **更新頻度**: 日次（毎朝6時）
- **データソース**: 商品管理システム

---

### orders（注文トランザクション）

| カラム名 | データ型 | 説明 | NULL | 例 |
|----------|----------|------|------|-----|
| order_id | STRING | 注文ID（主キー） | No | O0001 |
| customer_id | STRING | 顧客ID（外部キー） | No | C0001 |
| product_id | STRING | 商品ID（外部キー） | No | P0001 |
| order_date | DATE | 注文日 | No | 2024-01-15 |
| quantity | INTEGER | 数量 | No | 2 |
| total_amount | INTEGER | 合計金額（税込） | No | 5960 |

- **オーナー**: 経営企画部
- **更新頻度**: 日次（毎朝6時）
- **データソース**: 受注管理システム

---

## データフロー
```
ECサイトDB → Fivetran → BigQuery(raw) → dbt → BigQuery(mart) → Looker Studio
```

---

## 更新履歴

| 日付 | 更新者 | 内容 |
|------|--------|------|
| 2024-01-17 | asumimikan | 初版作成 |
