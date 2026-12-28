# Global Sales Overview Dashboard (Power BI)

A 4-page Power BI dashboard built to analyze **185,295 marketplace transactions** across **14 active countries** (16 standardized CSV reports) from **Jan 1 to Dec 15, 2026**. All amounts are converted to USD so sales, fees, and profit can be compared fairly across 10 currencies.

- **Dashboard file:** [Global Sales Overview Dashboard.pbix](./Global%20Sales%20Overview%20Dashboard.pbix)
- **Raw & cleaned data:** [data/](./data/) (16 standardized CSV files)
- **More details:** [Page Summaries](./PAGE_SUMMARIES.md) · [DAX Measures](./DAX_Measures.md) · [Data Schema](./DATA_SCHEMA.md) · [Background theme.json](./Background%20theme.json)

---

## Key Numbers (Jan – Dec 15, 2026)

| Metric | Value |
| :--- | ---: |
| Total Orders | 176,032 |
| Units Sold | 180,046 |
| Total Refunds | 3,425 (1.95%) |
| Gross Order Sales | $3,423,154.32 |
| Net Product Sales | $3,353,069.52 |
| Marketplace Fees (Selling + FBA + Other) | -$1,770,263.29 (51.71% of gross) |
| Net Operating Profit | $1,490,574.99 (44.45% margin) |
| Bank Transfers (Payouts) | -$1,425,747.30 |
| Released vs Deferred Balance | $1,402,596.13 / $87,978.86 |
| Products / Settlement Windows | 61 SKUs / 234 (14-day cycles) |

*Note: USD values use the `Fx_Rates` table in the model. You can swap those rates for exact accounting rates inside Power BI Desktop.*

---

## Page 1: Sales Overview

This page tracks overall sales and profit momentum, shows the top-selling products, and maps sales by country across Amazon and Shopify.

![Sales and Profit Trend](./images/page1_sales_profit_trend.png)

- **Sales Trend:** Monthly net sales peak in **January ($345.9K)** and **November ($371.8K)**, with steady demand between $241K and $307K through the rest of the year. (December covers data through Dec 15.)
- **Profit Trend:** Operating profit was strongest in Q1 (**$201.5K** in Jan, **$186.2K** in Mar) before leveling off around **$83K–$122K** per month from May onward.

![Top 10 Products by Sales](./images/page1_top10_products.png)

- **Top 10 Products by Sales:** `Cutting Board Oil 12oz` leads by a wide margin at **$680.5K**, followed by `Cutting Board Finishing Kit` (**$374.5K**) and `Oil & Wax Kit (2 Pack)` (**$368.3K**).

*Inside the `.pbix`, this page also includes the interactive world map with Amazon vs Shopify pie bubbles, high-contrast country labels, MoM KPI cards, and a Fulfillment Type dropdown.*

---

## Page 2: Profit Overview

This page breaks down where marketplace fees go and how Amazon-fulfilled orders compare with Shopify-tagged non-order entries.

![Fees Share by Country and Channel Comparison](./images/page2_fees_pie_and_channel.png)

- **Total Marketplace Fees Share by Country (Pie Chart):** The **United States** accounts for **85.6%** of total fees ($1.52M net), **Canada** makes up **12.2%** ($215.1K), the **United Kingdom** is **1.4%** ($25.5K), and the remaining 11 markets combined are **0.8%** ($13.4K).
- **Amazon vs Shopify (Column Chart):** **Amazon** drives all **$3.35M** in product sales and **$2.05M** in operating profit after fees. Rows originally missing a fulfillment value were tagged **Shopify** to separate inventory fees, adjustments, and other non-order costs (**-$560.4K** net impact).

| Top Markets | Currency | Orders | Net Sales (USD) | Net Profit (USD) | Margin |
| :--- | :---: | ---: | ---: | ---: | ---: |
| United States | USD | 150,286 | $2,898,803.60 | $1,256,209.08 | 43.3% |
| Canada | CAD | 21,948 | $394,192.71 | $212,862.16 | 54.0% |
| United Kingdom | GBP | 2,402 | $35,814.14 | $10,367.44 | 28.9% |
| Germany | EUR | 965 | $15,979.53 | $7,716.06 | 48.3% |
| France | EUR | 151 | $2,973.94 | $1,148.88 | 38.6% |
| Spain | EUR | 124 | $2,267.00 | $1,013.32 | 44.7% |

See [PAGE_SUMMARIES.md](./PAGE_SUMMARIES.md) for the full 16-country table.

---

## Page 3: Profit by Products

This page focuses on product-level earnings and return volume across all 61 SKUs.

![Top 10 Products by Net Profit and Refund Count](./images/page3_top10_profit_and_refunds.png)

- **Top 10 Products by Net Profit (Bar Chart):** `Cutting Board Oil 12oz` earns the most profit at **$335.6K**, while higher-value bundles like `Finishing Kit` (**$271.5K**, 72.5% margin) and `Oil & Wax Kit (2 Pack)` (**$249.7K**, 67.8% margin) contribute heavily with fewer units shipped.
- **Top 10 Products by Refund Count (Horizontal Bar Chart):** `Cutting Board Oil 12oz` has the highest return count (**839 refunds**), largely because it is the highest-volume item (57,522 orders). `Oil & Wax Kit (2 Pack)` (204) and `Mineral Oil 8oz (Unscented)` (201) are next.

---

## Page 4: Settlements & Cashflow

This page reconciles operating profit with biweekly (14-day) payouts and highlights how much balance is still deferred.

![Monthly Net Profit by Status and Released vs Deferred Share](./images/page4_settlements_and_status.png)

- **Monthly Net Profit by Status (Column Chart):** From January through November, virtually all operating profit is **Released**. In **December**, most transactions are still within the open settlement window (**Deferred**).
- **Released vs Deferred Share (Donut Chart):** Overall, **94.1% ($1.40M)** of net operating profit has been released, while **5.9% ($88.0K)** remains deferred across 6,619 rows.

---

## Data Preparation & Model

- **Data cleaning:** Removed preamble/extra columns, translated non-English headers and statuses into English, standardized dates to `dd/mm/yyyy`, fixed numeric formatting quirks (scientific notation, Unicode minus signs, double-dot thousands), and consolidated country-specific fee/tax columns into a uniform 21-column schema.
- **Anonymization:** Replaced order IDs and SKUs with random IDs (keeping 1-to-1 product mappings) and grouped settlements into 234 biweekly 14-day windows per country.
- **Star schema:** `Transactions` fact table connected via active one-to-many (`1:*`) relationships to `Dim_Date`, `Dim_Products`, `Dim_Settlements`, and `Fx_Rates`.

```mermaid
erDiagram
    Dim_Date ||--o{ Transactions : "Date -> date/time"
    Dim_Products ||--o{ Transactions : "sku -> sku"
    Dim_Settlements ||--o{ Transactions : "settlement id -> settlement id"
    Fx_Rates ||--o{ Transactions : "Currency -> Currency"
```

## How to Open

1. Download [Global Sales Overview Dashboard.pbix](./Global%20Sales%20Overview%20Dashboard.pbix).
2. Open it in **Power BI Desktop**. All data is embedded inside the file, so no separate folder setup is required.
3. To change exchange rates, open **Transform data -> `Fx_Rates`**, update `RateToUSD`, and click **Close & Apply**.
