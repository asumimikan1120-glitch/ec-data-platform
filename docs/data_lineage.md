# データリネージュ（データの流れ）

データがどこから来て、どう加工され、どこで使われるかを示します。

---

## 全体図
```
┌─────────────────┐
│   データソース    │
│  (ECサイトDB等)  │
└────────┬────────┘
         ↓
┌─────────────────┐
│    Fivetran     │  ← データ連携ツール
│   (ETL/ELT)     │
└────────┬────────┘
         ↓
┌─────────────────┐
│  BigQuery(raw)  │  ← 生データ
│  - raw_customers│
│  - raw_products │
│  - raw_orders   │
└────────┬────────┘
         ↓
┌─────────────────┐
│      dbt        │  ← データ変換
└────────┬────────┘
         ↓
┌─────────────────┐
│ BigQuery(staging)│ ← クレンジング済み
│  - stg_customers│
│  - stg_products │
│  - stg_orders   │
└────────┬────────┘
         ↓
┌─────────────────┐
│      dbt        │  ← 集計・加工
└────────┬────────┘
         ↓
┌─────────────────┐
│  BigQuery(mart) │  ← 分析用データ
│ - mart_monthly_sales    │
│ - mart_customer_analysis│
└────────┬────────┘
         ↓
┌─────────────────┐
│  Looker Studio  │  ← ダッシュボード
│   (BIツール)     │
└─────────────────┘
```

---

## テーブル別リネージュ

### mart_monthly_sales（月別売上）
```
ECサイトDB.orders
    ↓ Fivetran（毎日5:00同期）
raw_orders
    ↓ dbt run（毎日6:00）
stg_orders
    ↓ dbt run（毎日6:00）
mart_monthly_sales
    ↓ Looker Studio（自動更新）
経営ダッシュボード
```

**依存テーブル**: stg_orders, stg_products

---

### mart_customer_analysis（顧客分析）
```
ECサイトDB.customers
    ↓ Fivetran（毎日5:00同期）
raw_customers
    ↓ dbt run（毎日6:00）
stg_customers
    ↓ dbt run（毎日6:00）
mart_customer_analysis
    ↓ Looker Studio（自動更新）
マーケティングダッシュボード
```

**依存テーブル**: stg_customers, stg_orders

---

## 障害調査ガイド

### ダッシュボードがおかしい場合

| 手順 | 確認内容 | 問題があれば |
|------|----------|-------------|
| 1 | Looker Studio のエラー | 接続設定を確認 |
| 2 | mart テーブルのデータ | dbt のログを確認 |
| 3 | stg テーブルのデータ | dbt のログを確認 |
| 4 | raw テーブルのデータ | Fivetran のログを確認 |
| 5 | ソースDB のデータ | システム担当に連絡 |

**ポイント**: 下流（ダッシュボード）から上流（ソース）に向かって調査する

---

## 影響分析ガイド

### テーブルを変更する前に確認

| 変更対象 | 影響を受けるもの |
|----------|-----------------|
| raw_orders | stg_orders → mart_monthly_sales → 経営ダッシュボード |
| raw_customers | stg_customers → mart_customer_analysis → マーケダッシュボード |
| stg_products | mart_monthly_sales → 経営ダッシュボード |

**ポイント**: 変更前に下流への影響を必ず確認する

---

## 更新履歴

| 日付 | 更新者 | 内容 |
|------|--------|------|
| 2024-01-17 | asumimikan | 初版作成 |
