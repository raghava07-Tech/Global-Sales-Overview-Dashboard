# Page-by-Page Dashboard Summary

A visual walkthrough of all 4 pages in **`Global Sales Overview Dashboard.pbix`**, explaining what each chart shows and the main takeaways.

---

## Page 1: Sales Overview

This is the main landing page. It gives a quick snapshot of revenue, profit, order volume, top products, and sales by country.

### Visuals on this page

![Sales and Profit Trend](./images/page1_sales_profit_trend.png)

1. **Sales Trend (Line Chart):** Plots monthly net product sales against the previous month. Peak months are **January ($345.9K)** and **November ($371.8K)**; December covers transactions through Dec 15 ($244.3K).
2. **Profit Trend (Line Chart):** Plots monthly net operating profit (excluding bank transfers and debt rows) against the previous month. Profit peaked in **January ($201.5K)** and **March ($186.2K)**.

![Top 10 Products by Sales](./images/page1_top10_products.png)

3. **Top 10 Products by Sales (Horizontal Bar Chart / Table in Power BI):** Ranks the highest-grossing products in USD. `Cutting Board Oil 12oz` leads at **$680.5K**, nearly double the runner-up `Finishing Kit` (**$374.5K**).
4. **Sales by Country Map *(in Power BI)*:** Dark world map showing pie bubbles split by `Amazon` vs `Shopify`, sized by sales, with yellow country labels and a `Fulfillment Type` dropdown in the corner.
5. **KPI Cards & Navigation:** Dynamic title banner, `Sales MoM Growth (%)`, `Total Sales`, `Profit MoM Growth (%)`, `Net Profit`, `Total Orders` (176,032), `Units Sold` (180,046), and vertical page navigation tabs.

---

## Page 2: Profit Overview

This page looks at marketplace fee costs, channel profitability (`Amazon` vs `Shopify`), and results across all 16 country reports.

### Visuals on this page

![Fees Share by Country and Channel Comparison](./images/page2_fees_pie_and_channel.png)

1. **Total Marketplace Fees Share by Country (Pie Chart):** Shows how fees are concentrated by market. The **United States** makes up **85.6%** ($1.52M net), **Canada** is **12.2%** ($215.1K), the **United Kingdom** is **1.4%** ($25.5K), and the other 11 active markets total **0.8%** ($13.4K).
2. **Amazon vs Shopify (Clustered Column Chart):** Compares sales, fees, and profit side by side. **Amazon** generates all **$3.35M** in product sales and **$2.05M** in profit. **Shopify** holds non-order rows (inventory fees, adjustments, transfers, debt) that were originally blank/`N/A` (**-$560.4K** net impact).
3. **KPI Cards:** `Gross Order Sales` ($3.42M), `Total Fees` (-$1.77M), `Fee Rate` (51.71%), `Net Profit` ($1.49M), and `Profit Margin` (44.45%).
4. **Country Summary Table & Filters:** Full table of orders, units, sales, fees, profit, margin, and refund rate for every market, paired with bottom slicers for `Country`, `Fulfillment Type`, and `Transaction Status`.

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

## Page 3: Profit by Products

This page compares product profitability and return counts across all 61 SKUs.

### Visuals on this page

![Top 10 Products by Net Profit and Refund Count](./images/page3_top10_profit_and_refunds.png)

1. **Top 10 Products by Net Profit (Column Chart):** Highlights the biggest profit drivers in green. `Cutting Board Oil 12oz` brings in **$335.6K** (49.3% margin), while `Finishing Kit` (**$271.5K**, 72.5% margin) and `Oil & Wax Kit (2 Pack)` (**$249.7K**, 67.8% margin) earn almost as much with far stronger margins.
2. **Top 10 Products by Refund Count (Horizontal Bar Chart):** Flags the most frequently returned items. `Cutting Board Oil 12oz` leads with **839 refunds** (driven by high order volume), followed by `Oil & Wax Kit (2 Pack)` (204) and `Mineral Oil 8oz (Unscented)` (201).
3. **KPI Cards:** `Total Units Sold` (180,046), `Total Orders` (176,032), `Total Refunds` (3,425), and `Refund Rate` (1.95%).
4. **SKU Breakdown Table & Filters:** Full product-level table with units, orders, refunds, sales, selling fees, FBA fees, profit, and margin, plus bottom slicers for `Country` and `Fulfillment Type`.

---

## Page 4: Settlements & Cashflow

This page tracks how operating profit moves through biweekly (14-day) settlement cycles and compares released funds with deferred balances.

### Visuals on this page

![Monthly Net Profit by Status and Released vs Deferred Share](./images/page4_settlements_and_status.png)

1. **Monthly Net Profit by Status (Column Chart):** Separates **Released** vs **Deferred** profit by month. January through November are fully released, while **December** holds most of the deferred balance because the latest settlement window is still open.
2. **Released vs Deferred Share (Donut Chart):** Overall, **94.1% ($1.40M)** of operating profit is released and **5.9% ($88.0K)** is deferred.
3. **KPI Cards:** `Net Operating Profit` ($1.49M), `Bank Transfers` (-$1.43M), `Deferred Amount` ($87.98K), and `Refund Amount`.
4. **Settlement Window Table & Filters:** Lists all **234 biweekly settlement windows** by country and currency with date-only `Period Start` and `Period End` columns, plus bottom slicers for `Country`, `Fulfillment Type`, and `Transaction Status`.
