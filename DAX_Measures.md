# DAX Measures Reference (`_Measures` & `Dim_Date`)

All monetary measures normalize local currency amounts to **USD** using `RELATED(Fx_Rates[RateToUSD])`. Measure names intentionally avoid special characters (`&`, `%`) for clean compatibility in Power BI Desktop.

---

## Calculated Table: `Dim_Date`

```dax
Dim_Date =
VAR BaseCal = CALENDAR(DATE(2026, 1, 1), DATE(2026, 12, 31))
RETURN
ADDCOLUMNS(
    BaseCal,
    "Year", YEAR([Date]),
    "Quarter", "Q" & QUARTER([Date]),
    "MonthNo", MONTH([Date]),
    "Month", FORMAT([Date], "mmm"),
    "MonthYear", FORMAT([Date], "mmm yyyy"),
    "MonthYearSort", YEAR([Date]) * 100 + MONTH([Date]),
    "WeekNo", WEEKNUM([Date], 2),
    "DayOfMonth", DAY([Date]),
    "SettlementBucket", QUOTIENT(DATEDIFF(DATE(2026, 1, 1), [Date], DAY), 14) + 1
)
```

Sort `Month` by `MonthNo`, sort `MonthYear` by `MonthYearSort`, and mark `Dim_Date` as a **Date table** on `[Date]`.

---

## Financial Measures (Format: Currency `$`, 2 decimals)

```dax
Total Sales USD =
SUMX(Transactions, Transactions[product sales] * RELATED(Fx_Rates[RateToUSD]))

Gross Order Sales USD =
CALCULATE([Total Sales USD], Transactions[type] = "Order")

Shipping Credits USD =
SUMX(Transactions, Transactions[shipping credits] * RELATED(Fx_Rates[RateToUSD]))

Promotional Rebates USD =
SUMX(Transactions, Transactions[promotional rebates] * RELATED(Fx_Rates[RateToUSD]))

Selling Fees USD =
SUMX(Transactions, Transactions[selling fees] * RELATED(Fx_Rates[RateToUSD]))

FBA Fees USD =
SUMX(Transactions, Transactions[fba fees] * RELATED(Fx_Rates[RateToUSD]))

Other Transaction Fees USD =
SUMX(Transactions, Transactions[other transaction fees] * RELATED(Fx_Rates[RateToUSD]))

Other and Net Tax USD =
SUMX(Transactions, Transactions[other] * RELATED(Fx_Rates[RateToUSD]))

Total Marketplace Fees USD =
[Selling Fees USD] + [FBA Fees USD] + [Other Transaction Fees USD]

Net Profit USD =
CALCULATE(
    SUMX(Transactions, Transactions[total] * RELATED(Fx_Rates[RateToUSD])),
    NOT Transactions[type] IN {"Transfer", "Debt"}
)

Bank Transfers USD =
CALCULATE(
    SUMX(Transactions, Transactions[total] * RELATED(Fx_Rates[RateToUSD])),
    Transactions[type] = "Transfer"
)

Refund Amount USD =
CALCULATE([Total Sales USD], Transactions[type] = "Refund")

Deferred Amount USD =
CALCULATE([Net Profit USD], Transactions[Transaction Status] = "Deferred")

Amazon Sales USD =
CALCULATE([Total Sales USD], Transactions[fulfillment] = "Amazon")

Shopify Sales USD =
CALCULATE([Total Sales USD], Transactions[fulfillment] = "Shopify")
```

---

## Counts & Percentage Ratios

```dax
Units Sold =
CALCULATE(SUM(Transactions[quantity]), Transactions[type] = "Order")

Order Count =
CALCULATE(COUNTROWS(Transactions), Transactions[type] = "Order")

Refund Count =
CALCULATE(COUNTROWS(Transactions), Transactions[type] = "Refund")

Profit Margin Pct =
DIVIDE([Net Profit USD], [Total Sales USD], 0)

Fee Rate Pct =
DIVIDE(ABS([Total Marketplace Fees USD]), [Gross Order Sales USD], 0)

Refund Rate Pct =
DIVIDE([Refund Count], [Order Count], 0)
```

---

## Month-over-Month (`MoM`) & Dynamic Title Measures

```dax
Sales Previous Month USD =
CALCULATE([Total Sales USD], DATEADD(Dim_Date[Date], -1, MONTH))

Sales MoM Diff USD =
[Total Sales USD] - [Sales Previous Month USD]

Sales MoM Pct =
DIVIDE([Sales MoM Diff USD], [Sales Previous Month USD], BLANK())

Profit Previous Month USD =
CALCULATE([Net Profit USD], DATEADD(Dim_Date[Date], -1, MONTH))

Profit MoM Diff USD =
[Net Profit USD] - [Profit Previous Month USD]

Profit MoM Pct =
DIVIDE([Profit MoM Diff USD], [Profit Previous Month USD], BLANK())

Sales Trend Arrow =
IF([Sales MoM Pct] >= 0, "▲", "▼")

Profit Trend Arrow =
IF([Profit MoM Pct] >= 0, "▲", "▼")

Period Start =
MIN(Transactions[date/time])

Period End =
MAX(Transactions[date/time])

Dashboard Title =
"Sales Overview - "
& IF(ISFILTERED(Transactions[Country]), CONCATENATEX(VALUES(Transactions[Country]), Transactions[Country], ", "), "All 16 Countries")
& " ("
& IF(ISFILTERED(Transactions[fulfillment]), SELECTEDVALUE(Transactions[fulfillment], "Multiple Channels"), "Amazon and Shopify")
& ") from "
& FORMAT(MIN(Dim_Date[Date]), "dd mmm yyyy")
& " to "
& FORMAT(MAX(Dim_Date[Date]), "dd mmm yyyy")
```
