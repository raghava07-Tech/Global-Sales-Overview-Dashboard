# Page-by-Page Dashboard Summary

Detailed walkthrough of all 4 pages inside **`Global Sales Overview Dashboard.pbix`** (and the live interactive web dashboard at [raghava07-tech.github.io/Global-Sales-Overview-Dashboard](https://raghava07-tech.github.io/Global-Sales-Overview-Dashboard/)). Every chart matches the exact **Dark Marketplace Analytics** theme (`#161B33` canvas, `#1E2547` cards, `#2E3866` borders, `#4DA6FF` blue, `#28C76F` green, `#FF9F43` orange).

---

## Page 1: Sales Overview (13 Visuals)

Gives executives a single-screen snapshot of revenue, operating profit momentum, order volume, top-selling SKUs, and country sales across `Amazon` and `Shopify`.

![Page 1 Layout Preview](./images/overview_page1.png)

![Sales and Profit Trend](./images/page1_sales_profit_trend.png)

### Visual-by-visual breakdown
1. **Dynamic Title Banner (`card`):** Updates automatically with the selected country, fulfillment channel, and date range (`01 Jan 2026 – 15 Dec 2026`).
2. **KPI Cards (`4× card` top row + `2× card` bottom-left):**
   - `Sales MoM Growth (%)` — compares November full-month sales vs. October (**+51.3%**).
   - `Total Sales (USD)` — net product sales (**$3,353,069.52** full period).
   - `Profit MoM Growth (%)` — compares November operating profit vs. October (**+47.8%**).
   - `Net Profit (USD)` — operating profit excluding `Transfer` & `Debt` (**$1,490,574.99**).
   - `Total Orders` (**176,032**) and `Units Sold` (**180,046**).
3. **Sales Trend (`lineChart`):** Solid blue line for monthly sales vs. dashed line for prior month. Shows peak demand in **January ($345.9K)** and **November ($371.8K)**, with steady volume around $241K–$307K in between.
4. **Profit Trend (`lineChart`):** Solid green line for monthly operating profit vs. dashed prior month. Highest profit occurred in **January ($201.5K)** and **March ($186.2K)** before stabilizing at **$83K–$122K/month** from May onward.
5. **Page Navigator (`pageNavigator`):** Vertical buttons on the bottom-left switching between all 4 report pages.

![Top 10 Products by Sales](./images/page1_top10_products.png)

6. **Top 10 Products by Sales (`tableEx` in PBIX / Bar Chart preview):** Ranked by net product sales in USD with MoM % change and `▲`/`▼` trend arrows. `Cutting Board Oil 12oz` leads at **$680.5K** (almost double the next product, `Finishing Kit` at **$374.5K**).
7. **Sales by Country Map (`map`) + Fulfillment Dropdown (`slicer`):** World map displaying country bubbles split by `Amazon` vs `Shopify`, sized by sales, with yellow country labels and a corner `Fulfillment Type` dropdown. Clicking a country filters the rest of the page.

---

## Page 2: Profit Overview (12 Visuals)

Breaks down marketplace fee costs, compares `Amazon` vs `Shopify` economics, and presents country-by-country profitability across all 16 reports.

![Page 2 Layout Preview](./images/overview_page2.png)

### Visual-by-visual breakdown
1. **KPI Strip (`5× card`):** `Gross Order Sales` (**$3.42M**), `Total Fees` (**-$1.77M**), `Fee Rate` (**51.71%**), `Net Profit` (**$1.49M**), and `Profit Margin` (**44.45%**).
2. **Total Fees Share by Country (`pieChart`):** Shows where marketplace fees are concentrated.
   - **United States:** $1.52M net (**85.6%**)
   - **Canada:** $215.1K (**12.2%**)
   - **United Kingdom:** $25.5K (**1.4%**)
   - **Other 11 active markets:** $13.4K (**0.8%**)
3. **Amazon vs Shopify (`clusteredColumnChart`):** Compares `Total Sales`, `Total Fees (abs)`, and `Net Profit` by channel. **Amazon** accounts for **$3.35M** in sales, **$1.30M** in fees, and **$2.05M** in profit. **Shopify** holds non-order rows (inventory fees, adjustments, transfers, debt) originally labeled `N/A` (**-$560.4K** net impact).
4. **Country Profitability & Fee Summary (`tableEx`):** Full 16-country matrix with currency, orders, units, sales, selling fees, FBA fees, other/tax, fee rate %, net profit, margin %, and refund %. Highlights **Canada's 54.0% margin** vs. **UK's 28.9%** and **Turkiye's -136.1%**.
5. **Bottom Filter Bar (`3× slicer`):** `Country`, `Fulfillment Type`, and `Transaction Status`.

| Country | Currency | Orders | Units | Net Sales (USD) | Fees (USD) | Net Profit (USD) | Margin | Refunds |
| :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| United States | USD | 150,286 | 153,574 | $2,898,803.60 | -$1,516,197.21 | $1,256,209.08 | 43.3% | 2,826 |
| Canada | CAD | 21,948 | 22,540 | $394,192.71 | -$215,120.15 | $212,862.16 | 54.0% | 532 |
| United Kingdom | GBP | 2,402 | 2,454 | $35,814.14 | -$25,503.28 | $10,367.44 | 28.9% | 33 |
| Germany | EUR | 965 | 1,012 | $15,979.53 | -$8,536.29 | $7,716.06 | 48.3% | 20 |
| France | EUR | 151 | 159 | $2,973.94 | -$1,864.81 | $1,148.88 | 38.6% | 0 |
| Spain | EUR | 124 | 127 | $2,267.00 | -$1,287.39 | $1,013.32 | 44.7% | 6 |
| Mexico | MXN | 32 | 43 | $1,000.25 | -$528.21 | $380.34 | 38.0% | 0 |
| Italy | EUR | 37 | 37 | $737.07 | -$371.92 | $376.21 | 51.0% | 2 |
| Netherlands | EUR | 20 | 20 | $427.54 | -$131.25 | $297.33 | 69.5% | 0 |
| Belgium | EUR | 22 | 24 | $334.62 | -$129.05 | $210.46 | 62.9% | 1 |
| Sweden | SEK | 11 | 13 | $216.05 | -$86.61 | $129.44 | 59.9% | 0 |
| Turkiye | TRY | 22 | 31 | $177.21 | -$466.66 | -$241.15 | -136.1% | 4 |
| Poland | PLN | 11 | 11 | $115.83 | -$29.21 | $86.62 | 74.8% | 0 |
| Saudi Arabia | SAR | 1 | 1 | $30.04 | -$11.25 | $18.78 | 62.5% | 1 |
| Brazil *(header-only)* | BRL | 0 | 0 | $0.00 | $0.00 | $0.00 | — | 0 |
| Ireland *(header-only)* | EUR | 0 | 0 | $0.00 | $0.00 | $0.00 | — | 0 |

---

## Page 3: Profit by Products (10 Visuals)

Evaluates SKU-level earnings, margins, and refund counts across all 61 anonymized products.

![Top 10 Products by Net Profit and Refund Count](./images/page3_top10_profit_and_refunds.png)

### Visual-by-visual breakdown
1. **KPI Strip (`4× card`):** `Total Units Sold` (**180,046**), `Total Orders` (**176,032**), `Total Refunds` (**3,425**), and `Refund Rate` (**1.95%**).
2. **Top 10 Products by Net Profit (`clusteredColumnChart`):** Green vertical bars ranking the highest-earning SKUs. `Cutting Board Oil 12oz` earns **$335.6K** (49.3% margin), while `Finishing Kit` (**$271.5K**, 72.5% margin) and `Oil & Wax Kit (2 Pack)` (**$249.7K**, 67.8% margin) generate strong profit with far higher margins.
3. **Top 10 Products by Refund Count (`clusteredBarChart`):** Orange horizontal bars highlighting the most refunded items. `Cutting Board Oil 12oz` leads with **839 refunds** due to high sales volume, followed by `Oil & Wax Kit (2 Pack)` (**204**) and `Mineral Oil 8oz (Unscented)` (**201**).
4. **SKU Profitability & Refund Breakdown (`tableEx`):** Full 61-SKU table showing SKU ID, description, units, orders, refunds, refund %, sales, selling fees, FBA fees, net profit, and margin %.
5. **Bottom Filter Bar (`2× slicer`):** `Country` and `Fulfillment Type`.

---

## Page 4: Settlements & Cashflow (11 Visuals)

Reconciles operating profit with biweekly (14-day) bank payouts and monitors how much balance is still pending release.

![Monthly Net Profit by Status and Released vs Deferred Share](./images/page4_settlements_and_status.png)

### Visual-by-visual breakdown
1. **KPI Strip (`4× card`):** `Net Operating Profit` (**$1.49M**), `Bank Transfers` (**-$1.43M**), `Deferred Amount` (**$87.98K**), and `Refund Amount`.
2. **Monthly Net Profit by Status (`clusteredColumnChart`):** Side-by-side green (`Released`) and orange (`Deferred`) bars for each month. Months Jan–Nov are completely released, while **December** holds most of the deferred balance because the latest settlement cycle is still open.
3. **Released vs Deferred Share (`donutChart`):** Shows **94.1% ($1.40M)** released vs. **5.9% ($88.0K)** deferred across 6,619 rows.
4. **Settlement Window Summary (`tableEx`):** Lists all **234 biweekly settlement windows** by country and currency with clean date-only `Period Start` and `Period End` columns, order count, net profit, bank transfers, and deferred amount.
5. **Bottom Filter Bar (`3× slicer`):** `Country`, `Fulfillment Type`, and `Transaction Status`.
