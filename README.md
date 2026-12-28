# Global Sales Overview Dashboard (Power BI)

An interactive, dark-themed **4-page Power BI executive dashboard** analyzing **185,295 multi-country marketplace transactions** (`01 Jan 2026` – `15 Dec 2026`) across **14 active international markets** (`16` standardized country reports), **10 currencies** (normalized to USD), **61 anonymized SKUs**, and **234 biweekly (14-day) settlement windows**.

> **File in this repository:** [`Global Sales Overview Dashboard.pbix`](./Global%20Sales%20Overview%20Dashboard.pbix) (`4.98 MB`, Power BI Desktop PBIR v2.0.0 format)  
> **Supporting docs:** [`PAGE_SUMMARIES.md`](./PAGE_SUMMARIES.md) · [`DAX_Measures.md`](./DAX_Measures.md) · [`DATA_SCHEMA.md`](./DATA_SCHEMA.md) · [`Background theme.json`](./Background%20theme.json) · [`data/`](./data/) (`16` standardized CSV reports)

---

## Executive KPI Summary (USD Normalized)

> **FX Note:** All USD figures below use the placeholder `Fx_Rates` table documented in [`DATA_SCHEMA.md`](./DATA_SCHEMA.md). Update `Fx_Rates[RateToUSD]` inside Power BI Desktop with your exact accounting exchange rates for final reporting.

| Metric | Value |
| :--- | ---: |
| **Date Range** | `2026-01-01` to `2026-12-15` |
| **Total Transactions (Rows)** | `185,295` |
| **Total Orders** | `176,032` |
| **Total Units Sold** | `180,046` |
| **Total Refunds** | `3,425` (`1.95%` refund rate) |
| **Gross Order Sales (USD)** | `$3,423,154.32` |
| **Net Product Sales (USD)** | `$3,353,069.52` |
| **Shipping Credits (USD)** | `$69,702.54` |
| **Promotional Rebates (USD)** | `-$107,517.10` |
| **Selling Fees (USD)** | `-$459,825.23` |
| **FBA Fees (USD)** | `-$903,506.71` |
| **Other Transaction Fees (USD)** | `-$406,931.35` |
| **Total Marketplace Fees (USD)** | `-$1,770,263.29` (`51.71%` of gross order sales) |
| **Other & Net Tax (USD)** | `-$1,478,616.78` *(includes net tax, adjustments, inventory fees, and payouts)* |
| **Net Operating Profit (USD)** | `$1,490,574.99` *(excludes `Transfer` & `Debt` rows)* |
| **Profit Margin (%)** | `44.45%` |
| **Bank Transfers (USD)** | `-$1,425,747.30` |
| **Released Balance (USD)** | `$1,402,596.13` (`178,676` rows) |
| **Deferred Balance (USD)** | `$87,978.86` (`6,619` rows) |
| **Unique SKUs / Biweekly Settlements** | `61` SKUs · `234` settlement windows |

---

## Sales & Profit Performance

### Country Profitability & Fee Breakdown (USD Normalized)

| Country | Currency | Orders | Units | Net Sales (USD) | Marketplace Fees (USD) | Net Profit (USD) | Margin % | Refunds |
| :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **United States** | `USD` | 150,286 | 153,574 | `$2,898,803.60` | `-$1,516,197.21` | `$1,256,209.08` | 43.3% | 2,826 |
| **Canada** | `CAD` | 21,948 | 22,540 | `$394,192.71` | `-$215,120.15` | `$212,862.16` | 54.0% | 532 |
| **United Kingdom** | `GBP` | 2,402 | 2,454 | `$35,814.14` | `-$25,503.28` | `$10,367.44` | 28.9% | 33 |
| **Germany** | `EUR` | 965 | 1,012 | `$15,979.53` | `-$8,536.29` | `$7,716.06` | 48.3% | 20 |
| **France** | `EUR` | 151 | 159 | `$2,973.94` | `-$1,864.81` | `$1,148.88` | 38.6% | 0 |
| **Spain** | `EUR` | 124 | 127 | `$2,267.00` | `-$1,287.39` | `$1,013.32` | 44.7% | 6 |
| **Mexico** | `MXN` | 32 | 43 | `$1,000.25` | `-$528.21` | `$380.34` | 38.0% | 0 |
| **Italy** | `EUR` | 37 | 37 | `$737.07` | `-$371.92` | `$376.21` | 51.0% | 2 |
| **Netherlands** | `EUR` | 20 | 20 | `$427.54` | `-$131.25` | `$297.33` | 69.5% | 0 |
| **Belgium** | `EUR` | 22 | 24 | `$334.62` | `-$129.05` | `$210.46` | 62.9% | 1 |
| **Sweden** | `SEK` | 11 | 13 | `$216.05` | `-$86.61` | `$129.44` | 59.9% | 0 |
| **Turkiye** | `TRY` | 22 | 31 | `$177.21` | `-$466.66` | `-$241.15` | -136.1% | 4 |
| **Poland** | `PLN` | 11 | 11 | `$115.83` | `-$29.21` | `$86.62` | 74.8% | 0 |
| **Saudi Arabia** | `SAR` | 1 | 1 | `$30.04` | `-$11.25` | `$18.78` | 62.5% | 1 |
| **Brazil** *(header-only)* | `BRL` | 0 | 0 | `$0.00` | `$0.00` | `$0.00` | — | 0 |
| **Ireland** *(header-only)* | `EUR` | 0 | 0 | `$0.00` | `$0.00` | `$0.00` | — | 0 |

### Top 10 Products by Sales (USD)

| Product | Anonymized SKU | Units Sold | Orders | Refunds | Sales (USD) | Net Profit (USD) | Margin % |
| :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CLARK'S Cutting Board Oil 12oz | `9309118048` | 58,925 | 57,522 | 839 | `$680,532.83` | `$335,582.68` | 49.3% |
| CLARK'S Cutting Board Finishing Kit | `9238058017` | 10,085 | 10,000 | 159 | `$374,464.74` | `$271,534.65` | 72.5% |
| CLARK'S Oil & Wax Kit (2 Pack) | `9641735953` | 14,415 | 14,239 | 204 | `$368,279.57` | `$249,652.58` | 67.8% |
| CLARK'S Cutting Board Spray Cleaner 12oz | `9655298671` | 10,632 | 10,421 | 145 | `$245,756.81` | `$162,738.45` | 66.2% |
| CLARK'S Coconut Cutting Board Oil 12oz | `9831535627` | 8,498 | 8,363 | 189 | `$154,884.67` | `$91,191.06` | 58.9% |
| CLARK'S Cutting Board Wax 6oz | `9511292253` | 7,020 | 6,875 | 101 | `$117,049.62` | `$69,985.68` | 59.8% |
| CLARK'S Stone & Concrete Wax 6oz | `9338679930` | 4,626 | 4,528 | 122 | `$91,697.60` | `$60,925.00` | 66.4% |
| CLARK'S Coconut Oil & Wax Kit (2 Pack) | `9369291246` | 3,217 | 3,175 | 67 | `$82,903.21` | `$54,623.47` | 65.9% |
| CLARK'S Round Oil & Wax Applicator | `9708626902` | 5,288 | 5,238 | 142 | `$80,319.91` | `$48,049.18` | 59.8% |
| CLARK'S Complete Care Kit (6 Pack) | `9193153959` | 1,178 | 1,175 | 41 | `$71,611.82` | `$55,662.24` | 77.7% |

### Monthly Sales & Profit Trend (2026)

| Month | Orders | Net Sales (USD) | Net Profit (USD) |
| :--- | ---: | ---: | ---: |
| `2026-01` | 19,817 | `$345,860.09` | `$201,511.56` |
| `2026-02` | 11,677 | `$241,166.15` | `$137,762.98` |
| `2026-03` | 15,174 | `$307,373.40` | `$186,156.04` |
| `2026-04` | 13,029 | `$268,620.36` | `$156,915.51` |
| `2026-05` | 13,700 | `$268,526.31` | `$109,256.11` |
| `2026-06` | 13,672 | `$265,878.68` | `$112,982.34` |
| `2026-07` | 13,223 | `$255,471.67` | `$101,530.57` |
| `2026-08` | 14,414 | `$274,186.33` | `$112,215.28` |
| `2026-09` | 15,159 | `$264,022.07` | `$86,371.65` |
| `2026-10` | 13,189 | `$245,820.81` | `$82,834.64` |
| `2026-11` | 20,603 | `$371,813.71` | `$122,431.05` |
| `2026-12` *(through Dec 15)* | 12,375 | `$244,329.95` | `$80,607.26` |

### Fulfillment Channel Breakdown

| Fulfillment | Rows | Orders | Net Sales (USD) | Net Profit (USD) | Notes |
| :--- | ---: | ---: | ---: | ---: | :--- |
| **Amazon** | 179,458 | 176,032 | `$3,353,069.52` | `$2,050,937.09` | Standard fulfilled orders & refunds |
| **Shopify** | 5,837 | 0 | `$0.00` | `-$560,362.11` | Non-order rows (inventory fees, adjustments, transfers, debt) originally labeled `N/A` and tagged `Shopify` for dashboard segmentation |

---

## Dashboard Pages (`4` Pages · `46` Visuals · `1920 × 1080`)

Designed with a high-contrast dark slate theme (`#0F172A` canvas, `#1E293B` cards, `#334155` borders, `#F8FAFC` / `#CBD5E1` typography).

### 1. `Sales Overview` (`13` visuals)
- **Top Banner**: Dynamic `Dashboard Title` card reflecting active filters and date range.
- **Sales Trend (Top-Left)**: `Sales MoM Growth (%)` and `Total Sales (USD)` KPI cards + line chart comparing current vs. previous month (`Dim_Date[MonthYear]`).
- **Profit Trend (Top-Right)**: `Profit MoM Growth (%)` and `Net Profit (USD)` KPI cards + line chart comparing current vs. previous month.
- **Navigation & Volume (Bottom-Left)**: Vertical `pageNavigator` + `Total Orders` and `Units Sold` KPI cards.
- **Top 10 Products (Bottom-Middle)**: Table with `Product`, `Sales USD`, `MoM %`, and `Trend` (`▲`/`▼`) arrow.
- **Sales by Country Map (Bottom-Right)**: Dark world map with `Amazon` vs. `Shopify` pie bubbles sized by `Total Sales USD`, high-contrast `#FDE047` country labels on `#0F172A` pills, and a `Fulfillment Type` dropdown slicer in the top-right corner of the map.

### 2. `Profit Overview` (`12` visuals)
- **KPI Strip**: `Gross Order Sales (USD)`, `Total Fees (USD)`, `Fee Rate (%)`, `Net Profit (USD)`, `Profit Margin (%)`.
- **Charts**: `Total Fees Share by Country` pie chart + `Amazon vs Shopify: Sales, Fees & Profit (USD)` clustered column chart.
- **Country Summary Table**: `Country`, `Currency`, `Order Count`, `Units Sold`, `Total Sales USD`, `Selling Fees USD`, `FBA Fees USD`, `Other and Net Tax USD`, `Fee Rate Pct`, `Net Profit USD`, `Profit Margin Pct`, `Refund Rate Pct`.
- **Bottom Filter Bar**: `Country`, `Fulfillment Type`, `Transaction Status`.

### 3. `Profit by Products` (`10` visuals)
- **KPI Strip**: `Total Units Sold`, `Total Orders`, `Total Refunds`, `Refund Rate (%)`.
- **Charts**: Green (`#22C55E`) `Top 10 Products by Net Profit (USD)` column chart + `Top 10 Products by Refund Count` bar chart.
- **SKU Breakdown Table**: `SKU`, `Product`, `Units Sold`, `Order Count`, `Refund Count`, `Refund Rate Pct`, `Total Sales USD`, `Selling Fees USD`, `FBA Fees USD`, `Net Profit USD`, `Profit Margin Pct`.
- **Bottom Filter Bar**: `Country`, `Fulfillment Type`.

### 4. `Settlements & Cashflow` (`11` visuals)
- **KPI Strip**: `Net Operating Profit (USD)`, `Bank Transfers (USD)`, `Deferred Amount (USD)`, `Refund Amount (USD)`.
- **Charts**: `Monthly Net Profit by Status (Released vs Deferred, USD)` clustered column chart + `Released vs Deferred Share (USD)` donut chart.
- **Settlement Summary Table**: All `234` biweekly windows (`Country`, `settlement id`, `Currency`, date-only `Period Start` & `Period End`, `Order Count`, `Net Profit USD`, `Bank Transfers USD`, `Deferred Amount USD`).
- **Bottom Filter Bar**: `Country`, `Fulfillment Type`, `Transaction Status`.

---

## Data Model (Star Schema)

```mermaid
erDiagram
    Dim_Date ||--o{ Transactions : "Date -> date/time"
    Dim_Products ||--o{ Transactions : "sku -> sku"
    Dim_Settlements ||--o{ Transactions : "settlement id -> settlement id"
    Fx_Rates ||--o{ Transactions : "Currency -> Currency"
```

All relationships are **active, single-direction (`1:*`)** filtering into the `Transactions` fact table, with `Dim_Date` marked as a Date table (`Month` sorted by `MonthNo`, `MonthYear` sorted by `MonthYearSort`).

---

## Data Preparation & Standardization Summary

All 16 raw Amazon marketplace reports were cleaned, anonymized, and unified before loading into Power BI:
1. **Removed Preamble & Extra Columns**: Stripped 9 boilerplate header rows from `United States.csv`, removed all columns after `Transaction Status` (e.g., `Transaction Release Date`), and dropped `order state`, `order postal`, `tax collection model`, and `account type`.
2. **Unified 21-Column Schema**: Consolidated country-specific tax/fee/giftwrap columns into `other` while verifying exact accounting balance (`sum(amounts) == total` across all `185,295` rows with `0` mismatches).
3. **Localized Header & Value Translation**: Translated multilingual column headers, dates (French, German, Italian, Spanish, Dutch, Polish, Swedish, Turkish, UK/US Excel short dates), `type` labels, and `Transaction Status` values into standardized English (`dd/mm/yyyy` dates, `Released` / `Deferred`).
4. **Numeric Formatting Cleanup**: Fixed `982` non-plain numeric cells (scientific notation like `-8.e-002`, Unicode minus `−` in Sweden, double-dot thousands separators in Germany/Turkiye, inner quotes, and thousands commas).
5. **Anonymization & Consistency**: Replaced `order id`s with unique random numbers, grouped `settlement id`s into `234` continuous `14`-day rolling windows per country, mapped `61` SKUs 1-to-1 to new random 10-digit SKUs and shortened `CLARK'S` descriptions, normalized `14` lowercase `marketplace` domains and Title Case `order city` values, filled `63` blank descriptions with `FBA Inventory Fee`, filled `2,091` blank quantities with `0`, and tagged `5,837` `N/A` fulfillment rows as `Shopify`.
6. **Power Query Filtering**: Filtered `[Extension] = ".csv"` on folder import to exclude non-CSV files (`images.jpg`), eliminating malformed binary rows.

---

## How to Open & Use

1. Download **`Global Sales Overview Dashboard.pbix`** from this folder.
2. Open it in **Power BI Desktop** (a recent version supporting PBIR v2.0.0 is recommended).
3. All data is embedded inside the `.pbix` `DataModel`, so no external CSV folder is required to view or interact with the dashboard.
4. *(Optional)* To update exchange rates, open **Transform data → `Fx_Rates`** and edit `RateToUSD`, then click **Close & Apply**.
5. *(Optional)* Use **View → Lock objects** inside Power BI Desktop to lock visual positions during presentation.
