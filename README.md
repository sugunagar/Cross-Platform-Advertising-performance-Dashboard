# Cross-Platform Advertising Performance Dashboard

One SQL query, one dashboard — Facebook, Google, and TikTok advertising brought together so channels can be compared fairly instead of in separate platform reports.

**Live Dashboard:** [Looker Studio Report](https://lookerstudio.google.com/reporting/35b46a2a-34a9-4aaf-8d97-d82a9a885168)
**Query:** `Unified_Query.sql` in this repo

## 📜 Project Overview

Each ad platform exports performance data in its own format, with different column names, different metrics supplied, and different gaps. This project standardizes all three into one unified reporting table in BigQuery, pre-calculates the key performance metrics once, and presents the result in a Looker Studio dashboard — so an analyst can compare platforms, campaigns, and ad groups on the same definitions.

## 📊 Data Source

Three platform exports, loaded into BigQuery in the project `concise-haven-487417-c2`, dataset `ads_data`:

| Platform | Source table |
|---|---|
| Facebook | `ads_data.facebook_ads` |
| Google Ads | `ads_data.google_ads` |
| TikTok Ads | `ads_data.tiktok_ads` |

The unified output table is `ads_data.unified_ads_performance`, created by `CREATE OR REPLACE TABLE` in `Unified_Query.sql`.

## 🎯 Problem Statement and Project Goal

Comparing ad performance across platforms was slow and error-prone because the exports did not share a schema: Facebook calls it `spend`, Google calls it `cost`; Google supplies CTR and CPC, TikTok supplies neither; each platform is missing a different set of fields. The goal was one consistent table — same columns, same metric definitions, same grain — that any dashboard could read directly without re-cleaning per platform.

## 🧹 Data Cleaning and Transformation

`Unified_Query.sql` normalizes each platform in its own CTE, then merges them with `UNION ALL` (no deduplication — each row is unique ad data), ordered by date, platform, and campaign name:

- **Standardized naming:** `spend` → `cost`, `ad_set_id` / `adgroup_id` → `ad_group_id`, `ad_set_name` / `adgroup_name` → `ad_group_name`, and a `platform` label added to every row for source tracking.
- **Aligned types:** the same column list and types in all three CTEs, so the union is clean.
- **Missing fields made explicit:** fields a platform does not export are set to `CAST(NULL AS ...)` instead of being silently dropped — for example, conversion value, quality score, likes, shares, and comments are null for Facebook; video views, engagement rate, reach, and frequency are null for Google; engagement rate, reach, frequency, and conversion value are null for TikTok.
- **Metrics calculated in SQL** (see KPIs below), so the dashboard reads them directly instead of recalculating per chart.

## 🗄️ Data Modeling

One unified fact table, grain = one row per date × platform × campaign × ad group:

| Column group | Columns |
|---|---|
| Keys | date, platform, campaign_id, campaign_name, ad_group_id, ad_group_name |
| Volume | impressions, clicks, cost, conversions, video_views, reach, frequency |
| Engagement | engagement_rate, likes, shares, comments |
| Quality | conversion_value, quality_score |
| Calculated metrics | ctr, cpc, cpa, conversion_rate |

Verification queries are included at the end of `Unified_Query.sql`: record counts and date ranges by platform, and total spend, impressions, clicks, conversions, and average CTR by platform.

## 📈 KPIs and SQL Measures

All four core metrics are calculated with `SAFE_DIVIDE` so a zero denominator returns null instead of erroring:

| KPI | Formula in the query |
|---|---|
| CTR | `SAFE_DIVIDE(clicks, impressions)` |
| CPC | `SAFE_DIVIDE(cost, clicks)` — for Google, `avg_cpc` is used directly |
| CPA | `SAFE_DIVIDE(cost, conversions)` |
| Conversion rate | `SAFE_DIVIDE(conversions, clicks)` |

No totals are stated here — run the verification queries at the end of `Unified_Query.sql` against the live table for current spend, impressions, clicks, and conversions by platform.

## 📸 Dashboard Screenshot

The Looker Studio dashboard built on `unified_ads_performance` is live at the link at the top of this README.

## 🛠 Tech Stack

SQL (BigQuery), Looker Studio

## How to Use

1. Load the three platform exports into BigQuery as `facebook_ads`, `google_ads`, and `tiktok_ads` in your own project, then update the project/dataset names at the top of `Unified_Query.sql`.
2. Run `Unified_Query.sql` to build `unified_ads_performance`.
3. Connect Looker Studio to that table, or open the live report linked above.

## Author

Suguna Garmidi — Data Analyst / BI Analyst
Portfolio: https://glistening-pure-space-folio.base44.app/
