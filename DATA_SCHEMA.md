# Data Schema & Power Query Reference

All 16 country CSV files (`185,295` total rows, UTF-8 with BOM) share the exact same **21-column schema**.

## Standardized `Transactions` Fact Table (`21` Columns)

| # | Column Name | Power BI Type | Description |
| :---: | :--- | :--- | :--- |
| 1 | `date/time` | `Date` (`en-GB`) | Transaction date in `dd/mm/yyyy` (`2026-01-01` – `2026-12-15`) |
| 2 | `settlement id` | `Text` | Anonymized 11-digit ID grouping 14-day rolling windows per country (`234` total) |
| 3 | `type` | `Text` | Standardized English transaction type (`Order`, `Refund`, `Adjustment`, `Transfer`, `Debt`, etc.) |
| 4 | `order id` | `Text` | Anonymized unique random order ID (`XXX-XXXXXXX-XXXXXXX`, blank on non-order rows) |
| 5 | `sku` | `Text` | Anonymized 10-digit SKU mapped strictly 1-to-1 to original SKUs (`61` unique) |
| 6 | `description` | `Text` | Shortened English product title (`CLARK'S ...`) or operational fee/transfer description |
| 7 | `quantity` | `Whole Number` | Units ordered/adjusted (`0` for non-item fee/transfer/debt rows) |
| 8 | `marketplace` | `Text` | Lowercase base Amazon domain (`14` domains) |
| 9 | `fulfillment` | `Text` | Channel tag (`Amazon` for fulfilled rows, `Shopify` for former `N/A` non-order rows) |
| 10 | `order city` | `Text` | Title-cased city name (`0` mixed-case collisions; empty for non-order rows) |
| 11 | `Country` | `Text` | Market country (`14` active + `Brazil` & `Ireland` header-only) |
| 12 | `Currency` | `Text` | ISO 4217 local currency code (`10` total) |
| 13 | `product sales` | `Decimal / Fixed Decimal` | Product sales amount in local currency |
| 14 | `shipping credits` | `Decimal / Fixed Decimal` | Shipping credits in local currency |
| 15 | `promotional rebates` | `Decimal / Fixed Decimal` | Promotional rebates in local currency |
| 16 | `selling fees` | `Decimal / Fixed Decimal` | Referral and selling fees in local currency |
| 17 | `fba fees` | `Decimal / Fixed Decimal` | Fulfillment by Amazon fees in local currency |
| 18 | `other transaction fees` | `Decimal / Fixed Decimal` | Other transaction fees in local currency |
| 19 | `other` | `Decimal / Fixed Decimal` | Catch-all column containing original `other` + folded country-specific tax/giftwrap/regulatory columns |
| 20 | `total` | `Decimal / Fixed Decimal` | Exact row total (`product sales` + `shipping credits` + `promotional rebates` + `selling fees` + `fba fees` + `other transaction fees` + `other`) |
| 21 | `Transaction Status` | `Text` | `Released` (`178,676` rows) or `Deferred` (`6,619` rows) |

---

## `Fx_Rates` Placeholder Exchange Rates

| Currency | RateToUSD | Symbol |
| :--- | ---: | :--- |
| `USD` | `1.0000` | `$` |
| `CAD` | `0.7200` | `C$` |
| `EUR` | `1.0800` | `€` |
| `GBP` | `1.2700` | `£` |
| `MXN` | `0.0500` | `MX$` |
| `PLN` | `0.2500` | `zł` |
| `SEK` | `0.0950` | `kr` |
| `TRY` | `0.0290` | `₺` |
| `SAR` | `0.2666` | `SAR` |
| `BRL` | `0.1750` | `R$` |

---

## Power Query Dimension Tables (M Code)

### `Dim_Products` (`61` rows)
```powerquery
let
    Source = Transactions,
    KeepCols = Table.SelectColumns(Source, {"sku", "description"}),
    CleanSKU = Table.TransformColumnTypes(KeepCols, {{"sku", type text}, {"description", type text}}),
    RemoveBlanks = Table.SelectRows(CleanSKU, each [sku] <> null and [sku] <> ""),
    UniqueSKUs = Table.Distinct(RemoveBlanks, {"sku"})
in
    UniqueSKUs
```

### `Dim_Settlements` (`234` rows)
```powerquery
let
    Source = Transactions,
    KeepCols = Table.SelectColumns(Source, {"settlement id", "Country", "Currency", "date/time"}),
    Grouped = Table.Group(
        KeepCols,
        {"settlement id", "Country", "Currency"},
        {
            {"Period Start", each List.Min([#"date/time"]), type date},
            {"Period End", each List.Max([#"date/time"]), type date}
        }
    ),
    UniqueSetts = Table.Distinct(Grouped, {"settlement id"})
in
    UniqueSetts
```

### Folder Import Filter (Excludes Non-CSV Files)
```powerquery
= Table.SelectRows(Source, each [Attributes]?[Hidden]? <> true and Text.Lower([Extension]) = ".csv")
```
