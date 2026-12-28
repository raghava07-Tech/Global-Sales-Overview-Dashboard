# Global Sales Overview Dashboard (Power BI)

A 4-page Power BI dashboard analyzing **185,295 marketplace transactions** across **14 active markets** (16 standardized CSV reports) from **Jan 1 to Dec 15, 2026**. All amounts are converted to USD across 10 currencies so sales, fees, and profit can be compared fairly.

- **Live Interactive Dashboard (GitHub Pages):** [https://raghava07-tech.github.io/Global-Sales-Overview-Dashboard/](https://raghava07-tech.github.io/Global-Sales-Overview-Dashboard/)
- **Power BI File:** [Global Sales Overview Dashboard.pbix](./Global%20Sales%20Overview%20Dashboard.pbix) (Dark Marketplace Analytics theme: `#161B33` / `#1E2547`)
- **Supporting Docs & Data:** [Page Summaries](./PAGE_SUMMARIES.md) · [DAX Measures](./DAX_Measures.md) · [Data Schema](./DATA_SCHEMA.md) · [Background theme.json](./Background%20theme.json) · [data/](./data/) (16 CSV files)

---

## Executive Snapshot (Jan – Dec 15, 2026)

| Metric | Value |
| :--- | ---: |
| Total Orders | 176,032 |
| Units Sold | 180,046 |
| Total Refunds | 3,425 (1.95% refund rate) |
| Gross Order Sales | $3,423,154.32 |
| Net Product Sales | $3,353,069.52 |
| Marketplace Fees (Selling + FBA + Other) | -$1,770,263.29 (51.71% of gross) |
| Net Operating Profit | $1,490,574.99 (44.45% margin) |
| Bank Transfers (Payouts) | -$1,425,747.30 |
| Released vs Deferred Balance | $1,402,596.13 / $87,978.86 |
| Unique SKUs / 14-Day Settlement Windows | 61 SKUs / 234 windows |

*USD values use the placeholder `Fx_Rates` table in the Power BI model and can be updated anytime in **Transform data → `Fx_Rates`**.*

---

## Page 1: Sales Overview (13 Visuals)

The landing page gives a quick pulse check on sales growth, operating profit, order volume, top products, and country performance.

![Page 1 Layout Preview](./images/overview_page1.png)

![Sales and Profit Trend](./images/page1_sales_profit_trend.png)

- **Top Banner & KPI Cards:** Dynamic title banner showing active filters, paired with `Sales MoM Growth`, `Total Sales (USD)`, `Profit MoM Growth`, `Net Profit (USD)`, `Total Orders` (`176,032`), and `Units Sold` (`180,046`).
- **Sales Trend (Line Chart):** Compares monthly net product sales against the previous month. Strongest months are **January ($345.9K)** and **November ($371.8K)**, with November up **+51.3%** over October. *(December covers Dec 1–15.)*
- **Profit Trend (Line Chart):** Compares monthly operating profit (excluding transfers and debt) against the previous month. Profit peaked in **January ($201.5K)** and **March ($186.2K)**, with November up **+47.8%** over October.

![Top 10 Products by Sales](./images/page1_top10_products.png)

- **Top 10 Products by Sales:** `Cutting Board Oil 12oz` leads at **$680.5K**, followed by `Cutting Board Finishing Kit` (**$374.5K**) and `Oil & Wax Kit (2 Pack)` (**$368.3K**). In the `.pbix` and live web dashboard, this visual includes MoM % and trend arrows (`▲`/`▼`).
- **Sales by Country Map:** World map with clickable country bubbles split by `Amazon` vs `Shopify`, yellow country labels, and a `Fulfillment Type` dropdown in the corner.

---

## Page 2: Profit Overview (12 Visuals)

Breaks down where marketplace fees are spent, separates fulfilled orders from non-order adjustments, and compares profitability across all 16 country reports.

![Page 2 Layout Preview](./images/overview_page2.png)

- **KPI Strip:** `Gross Order Sales` ($3.42M), `Total Fees` (-$1.77M), `Fee Rate` (51.71%), `Net Profit` ($1.49M), and `Profit Margin` (44.45%).
- **Total Fees Share by Country (Pie Chart):** **United States** accounts for **85.6%** ($1.52M net), **Canada** is **12.2%** ($215.1K), **United Kingdom** is **1.4%** ($25.5K), and the remaining 11 active markets total **0.8%** ($13.4K).
- **Amazon vs Shopify (Clustered Column Chart):** **Amazon** drives all **$3.35M** in product sales, **$1.30M** in fees (abs), and **$2.05M** in net operating profit. Rows originally missing a fulfillment value (`N/A`) were tagged **Shopify** to isolate inventory fees, adjustments, transfers, and debt (**-$560.4K** net impact).
- **Country Summary Table & Filters:** Lists all 16 countries with orders, units, sales, selling fees, FBA fees, other/tax, fee rate %, net profit, margin %, and refund %, paired with bottom slicers for `Country`, `Fulfillment Type`, and `Transaction Status`.

---

## Page 3: Profit by Products (10 Visuals)

Zooms into SKU-level profit contribution and return volume across all 61 products.

![Top 10 Products by Net Profit and Refund Count](./images/page3_top10_profit_and_refunds.png)

- **KPI Strip:** `Total Units Sold` (`180,046`), `Total Orders` (`176,032`), `Total Refunds` (`3,425`), and `Refund Rate` (`1.95%`).
- **Top 10 Products by Net Profit (Green Column Chart):** `Cutting Board Oil 12oz` earns the most (**$335.6K**, 49.3% margin). Bundled kits deliver noticeably higher margins — `Finishing Kit` earns **$271.5K** (72.5% margin) and `Oil & Wax Kit (2 Pack)` earns **$249.7K** (67.8% margin).
- **Top 10 Products by Refund Count (Orange Horizontal Bar Chart):** `Cutting Board Oil 12oz` leads with **839 refunds** (driven by its 57,522 orders), followed by `Oil & Wax Kit (2 Pack)` (`204`) and `Mineral Oil 8oz (Unscented)` (`201`).
- **SKU Table & Filters:** Full 61-SKU P&L breakdown with bottom slicers for `Country` and `Fulfillment Type`.

---

## Page 4: Settlements & Cashflow (11 Visuals)

Reconciles operating profit with bank payouts across all **234 biweekly (14-day) settlement windows** and tracks deferred funds.

![Monthly Net Profit by Status and Released vs Deferred Share](./images/page4_settlements_and_status.png)

- **KPI Strip:** `Net Operating Profit` ($1.49M), `Bank Transfers` (-$1.43M), `Deferred Amount` ($87.98K), and `Refund Amount`.
- **Monthly Net Profit by Status (Clustered Column Chart):** From January through November, virtually all profit is **Released**. In **December**, the open settlement window leaves most recent activity marked **Deferred**.
- **Released vs Deferred Share (Donut Chart):** Overall, **94.1% ($1.40M)** of operating profit is released and **5.9% ($88.0K)** is deferred across 6,619 rows.
- **Settlement Window Table & Filters:** Lists all 234 14-day cycles by country and currency with clean date-only `Period Start` and `Period End` columns, plus bottom slicers for `Country`, `Fulfillment Type`, and `Transaction Status`.

---

## Data Model & Preparation

- **Standardized Schema:** Cleaned 16 country reports into a uniform 21-column CSV format (`dd/mm/yyyy` dates, English headers/statuses, plain decimals, no preamble/extra columns).
- **Anonymization:** Randomized order IDs and SKUs (1-to-1 with product names) and grouped settlements into 234 continuous 14-day cycles per country.
- **Star Schema:** `Transactions` fact table connected via active one-to-many (`1:*`) relationships to `Dim_Date`, `Dim_Products`, `Dim_Settlements`, and `Fx_Rates`.

```mermaid
erDiagram
    Dim_Date ||--o{ Transactions : "Date -> date/time"
    Dim_Products ||--o{ Transactions : "sku -> sku"
    Dim_Settlements ||--o{ Transactions : "settlement id -> settlement id"
    Fx_Rates ||--o{ Transactions : "Currency -> Currency"
```

## How to Use

1. **View live in browser:** Open [https://raghava07-tech.github.io/Global-Sales-Overview-Dashboard/](https://raghava07-tech.github.io/Global-Sales-Overview-Dashboard/) to click through all 4 pages, hover charts, search tables, and filter by country, channel, or status.
2. **Open in Power BI Desktop:** Download [Global Sales Overview Dashboard.pbix](./Global%20Sales%20Overview%20Dashboard.pbix). All data is embedded inside the file.
