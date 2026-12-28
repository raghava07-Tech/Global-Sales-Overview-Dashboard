# Dashboard Page-by-Page Summary

Detailed breakdown of every page, KPI card, chart, table, slicer, and key insight inside **`Global Sales Overview Dashboard.pbix`** (`4` pages · `46` visuals · `1920 × 1080` Dark Slate theme).

---

## Page 1: `Sales Overview` (`13` Visuals)

**Purpose:** Executive snapshot of top-line revenue, operating profit momentum, top-selling products, and global sales distribution across `Amazon` and `Shopify`.

| Region | Visual Type | Title / Metric | Fields Used | Purpose / Insight |
| :--- | :--- | :--- | :--- | :--- |
| Top Banner | `card` | Dynamic Title Banner | `_Measures[Dashboard Title]` | Displays active country filter, fulfillment filter, and selected date range (`01 Jan 2026` – `15 Dec 2026`). |
| Top-Left KPI 1 | `card` | `Sales MoM Growth (%)` | `_Measures[Sales MoM Pct]` | Tracks month-over-month sales percentage change (`#38BDF8`). |
| Top-Left KPI 2 | `card` | `Total Sales (USD)` | `_Measures[Total Sales USD]` | Net product sales normalized to USD (`$3,353,069.52` full period). |
| Top-Left Chart | `lineChart` | `Sales Trend (Current vs Previous Month USD)` | `Dim_Date[MonthYear]`, `Total Sales USD`, `Sales Previous Month USD` | Highlights seasonal peaks in **January (`$345.9K`)** and **November (`$371.8K`)**. |
| Top-Right KPI 1 | `card` | `Profit MoM Growth (%)` | `_Measures[Profit MoM Pct]` | Tracks month-over-month operating profit percentage change (`#22C55E`). |
| Top-Right KPI 2 | `card` | `Net Profit (USD)` | `_Measures[Net Profit USD]` | Net operating proceeds excluding `Transfer` & `Debt` (`$1,490,574.99` full period). |
| Top-Right Chart | `lineChart` | `Profit Trend (Current vs Previous Month USD)` | `Dim_Date[MonthYear]`, `Net Profit USD`, `Profit Previous Month USD` | Compares monthly profit momentum against prior month. |
| Bottom-Left Nav | `pageNavigator` | `Pages` | Auto-generated tabs | Vertical navigation between all 4 dashboard pages. |
| Bottom-Left KPI 1 | `card` | `Total Orders` | `_Measures[Order Count]` | Total `Order` rows (`176,032`). |
| Bottom-Left KPI 2 | `card` | `Units Sold` | `_Measures[Units Sold]` | Total units ordered (`180,046`). |
| Bottom-Middle | `tableEx` | `Top 10 Products by Sales (USD)` | `Dim_Products[description]`, `Total Sales USD`, `Sales MoM Pct`, `Sales Trend Arrow` | Top 10 SKUs filtered via Top N (`CLARK'S Cutting Board Oil 12oz` leads at `$680,532.83`). |
| Bottom-Right | `map` | `Sales by Country (Pie = Amazon vs Shopify)` | `Transactions[Country]`, `Transactions[fulfillment]`, `Total Sales USD` | Dark world map with clickable country pie bubbles and `#FDE047` country labels on `#0F172A` pills. |
| Map Corner | `slicer` | `Fulfillment Type` | `Transactions[fulfillment]` | Dropdown slicer placed at the top-right corner of the map (`Amazon` / `Shopify`). |

---

## Page 2: `Profit Overview` (`12` Visuals)

**Purpose:** Deep dive into marketplace fees, channel economics (`Amazon` vs. `Shopify`), and country-level profitability.

| Region | Visual Type | Title / Metric | Fields Used | Purpose / Insight |
| :--- | :--- | :--- | :--- | :--- |
| Header | `textbox` | `Profit & Fee Overview (USD Normalized)` | Static title | Page title banner. |
| KPI 1 | `card` | `Gross Order Sales (USD)` | `_Measures[Gross Order Sales USD]` | Full-period gross order revenue (`$3,423,154.32`). |
| KPI 2 | `card` | `Total Fees (USD)` | `_Measures[Total Marketplace Fees USD]` | Combined selling, FBA, and other transaction fees (`-$1,770,263.29`). |
| KPI 3 | `card` | `Fee Rate (%)` | `_Measures[Fee Rate Pct]` | Fees as % of gross order sales (`51.71%`). |
| KPI 4 | `card` | `Net Profit (USD)` | `_Measures[Net Profit USD]` | Net operating profit (`$1,490,574.99`). |
| KPI 5 | `card` | `Profit Margin (%)` | `_Measures[Profit Margin Pct]` | Net profit as % of net sales (`44.45%`). |
| Middle-Left | `pieChart` | `Total Fees Share by Country (Pie Chart, USD)` | `Transactions[Country]`, `Total Marketplace Fees USD` | Shows fee concentration led by United States (`-$1,516,197.21`) and Canada (`-$215,120.15`). |
| Middle-Right | `clusteredColumnChart` | `Amazon vs Shopify: Sales, Fees & Profit (USD)` | `Transactions[fulfillment]`, `Total Sales USD`, `Total Marketplace Fees USD`, `Net Profit USD` | Separates fulfilled orders (`Amazon`) from non-order fees/adjustments (`Shopify`). |
| Bottom Table | `tableEx` | `Country Profitability & Fee Summary (USD)` | `Country`, `Currency`, `Order Count`, `Units Sold`, `Total Sales USD`, `Selling Fees USD`, `FBA Fees USD`, `Other and Net Tax USD`, `Fee Rate Pct`, `Net Profit USD`, `Profit Margin Pct`, `Refund Rate Pct` | Full 14-market profitability matrix. Highlights **Canada (`54.0%` margin)** vs. **UK (`28.9%`)** and **Turkiye (`-136.1%`)**. |
| Bottom Slicers | `3× slicer` | `Country`, `Fulfillment Type`, `Transaction Status` | `Transactions[Country]`, `Transactions[fulfillment]`, `Transactions[Transaction Status]` | Bottom filter bar. |

---

## Page 3: `Profit by Products` (`10` Visuals)

**Purpose:** SKU-level profitability, volume, and refund analysis across all `61` anonymized SKUs.

| Region | Visual Type | Title / Metric | Fields Used | Purpose / Insight |
| :--- | :--- | :--- | :--- | :--- |
| Header | `textbox` | `Product Portfolio & Refund Analysis` | Static title | Page title banner. |
| KPI 1 | `card` | `Total Units Sold` | `_Measures[Units Sold]` | `180,046` units sold. |
| KPI 2 | `card` | `Total Orders` | `_Measures[Order Count]` | `176,032` orders. |
| KPI 3 | `card` | `Total Refunds` | `_Measures[Refund Count]` | `3,425` refunds. |
| KPI 4 | `card` | `Refund Rate (%)` | `_Measures[Refund Rate Pct]` | `1.95%` overall refund rate. |
| Middle-Left | `clusteredColumnChart` | `Top 10 Products by Net Profit (USD)` | `Dim_Products[description]`, `Net Profit USD` | Green (`#22C55E`) vertical column chart, Top 10 filtered by profit. |
| Middle-Right | `clusteredBarChart` | `Top 10 Products by Refund Count` | `Dim_Products[description]`, `Refund Count` | Horizontal bar chart spotlighting highest-refund SKUs (`Cutting Board Oil 12oz`: `839`). |
| Bottom Table | `tableEx` | `SKU Profitability & Refund Breakdown (USD)` | `sku`, `description`, `Units Sold`, `Order Count`, `Refund Count`, `Refund Rate Pct`, `Total Sales USD`, `Selling Fees USD`, `FBA Fees USD`, `Net Profit USD`, `Profit Margin Pct` | Complete product-level P&L table (high-margin kits like `Complete Care Kit 6 Pack` achieve **`77.7%` margin**). |
| Bottom Slicers | `2× slicer` | `Country`, `Fulfillment Type` | `Transactions[Country]`, `Transactions[fulfillment]` | Bottom filter bar. |

---

## Page 4: `Settlements & Cashflow` (`11` Visuals)

**Purpose:** Cashflow tracking, biweekly (`14`-day) settlement reconciliation, bank payouts, and `Released` vs. `Deferred` balance monitoring.

| Region | Visual Type | Title / Metric | Fields Used | Purpose / Insight |
| :--- | :--- | :--- | :--- | :--- |
| Header | `textbox` | `14-Day Settlements & Cashflow` | Static title | Page title banner. |
| KPI 1 | `card` | `Net Operating Profit (USD)` | `_Measures[Net Profit USD]` | `$1,490,574.99`. |
| KPI 2 | `card` | `Bank Transfers (USD)` | `_Measures[Bank Transfers USD]` | `-$1,425,747.30` paid out via bank transfers. |
| KPI 3 | `card` | `Deferred Amount (USD)` | `_Measures[Deferred Amount USD]` | `$87,978.86` pending release (`6,619` rows). |
| KPI 4 | `card` | `Refund Amount (USD)` | `_Measures[Refund Amount USD]` | Total sales value of refund rows. |
| Middle-Left | `clusteredColumnChart` | `Monthly Net Profit by Status (Released vs Deferred, USD)` | `Dim_Date[MonthYear]`, `Transactions[Transaction Status]`, `Net Profit USD` | Monthly comparison of settled vs. pending funds. |
| Middle-Right | `donutChart` | `Released vs Deferred Share (USD)` | `Transactions[Transaction Status]`, `Net Profit USD` | Overall payout split (`$1.40M` Released vs. `$87.98K` Deferred). |
| Bottom Table | `tableEx` | `Settlement Window Summary (All 234 Biweekly Periods)` | `Dim_Settlements[Country]`, `settlement id`, `Currency`, date-only `Period Start` & `Period End`, `Order Count`, `Net Profit USD`, `Bank Transfers USD`, `Deferred Amount USD` | Reconciles every 14-day settlement cycle per country with clean date-only ranges. |
| Bottom Slicers | `3× slicer` | `Country`, `Fulfillment Type`, `Transaction Status` | `Transactions[Country]`, `Transactions[fulfillment]`, `Transactions[Transaction Status]` | Bottom filter bar. |
