# Madhav E-commerce Sales Dashboard (Power BI)

An interactive Power BI dashboard analysing a year of e-commerce sales for an Indian online store, built to answer one question: **where does the business make money, and where does it lose it?**

![Dashboard overview](dashboard-overview.png)

*Filtered view (Qtr 2):*

![Qtr 2 view](dashboard-qtr2-filtered.png)

## Key numbers (2018)

| Metric | Value |
|---|---|
| Orders | 500 (1,500 line items) |
| Total sales | ₹4,37,771 |
| Total profit | ₹36,963 |
| Profit margin | 8.4% |
| Quantity sold | 5,615 units |
| Average order value (AOV) | ₹875.5 |

## Data model

Two tables from a public e-commerce dataset, related **one-to-many** on `Order ID` (single-direction filter):

| Table | Role | Rows | Columns |
|---|---|---|---|
| `Orders.csv` | Order header (date, customer, location) | 500 | Order ID, Order Date, CustomerName, State, City |
| `Details.csv` | Line items (fact table) | 1,500 | Order ID, Amount, Profit, Quantity, Category, Sub-Category, PaymentMode |

## DAX measures

All visuals use explicit measures rather than implicit column sums:

```DAX
Total Sales         = SUM(Details[Amount])
Total Profit        = SUM(Details[Profit])
Quantity Sold       = SUM(Details[Quantity])
Total Orders        = DISTINCTCOUNT(Details[Order ID])
Profit Margin %     = DIVIDE([Total Profit], [Total Sales])
Average Order Value = DIVIDE(SUM(Details[Amount]), DISTINCTCOUNT(Details[Order ID]), 0)
```

**Why `DISTINCTCOUNT`:** each order has several line items, so counting rows would give 1,500 instead of 500 and understate AOV (₹291.8 instead of ₹875.5).

**Correction made during review:** an early calculated column labelled "AOV" computed `Amount ÷ Quantity` per row. That is unit price, not order value. I removed it and kept AOV as a measure, because it must respond to filters such as the selected quarter (Qtr 2 AOV = ₹829.3).

## What the dashboard shows

- **KPI cards:** Total Sales, Quantity Sold, Total Profit, Average Order Value
- **Sales by State** and **Sales by Customer** (top-N bar charts)
- **Quantity by Category** and **Quantity by Payment Mode** (donuts)
- **Profit by Month**, with loss months highlighted through conditional formatting
- **Profit by Sub-Category**
- **Slicers:** quarter buttons and a state dropdown that filter every visual

## Key insights

1. **Thin margin, driven by loss-making items.** Profit is only 8.4% of sales. 529 of 1,500 line items (35%) lose money, together **₹38K**, which cancels about half of the ₹75K earned on profitable lines.
2. **Five sub-categories lose money overall:** Furnishings, Electronic Games, Kurti, Skirt and Leggings. Phones (4.0% margin) and Chairs (4.8%) are barely profitable.
3. **Printers and Bookcases lead profit** (₹8.6K and ₹6.5K, with 14.5% and 11.5% margins).
4. **Seasonality:** January–March and November are strong (November has a 21% margin). **May, July, September and December are loss-making.** Q2 turned ₹87K of sales into only ₹882 profit.
5. **Clothing is 63% of units but only 33% of sales**: high volume, low value per item.
6. **COD is 44% of units sold.** Credit-card sales have the best margin (14.5%) and UPI the lowest (4.8%).
7. **Maharashtra and Madhya Pradesh are 44% of sales**, while Rajasthan and Andhra Pradesh are loss-making.

## Recommendations

- **Review pricing and discounts** on the five loss-making sub-categories and on Phones and Chairs.
- **Investigate the loss months** (May, July, September, December) for discounting or returns, and plan stock and marketing around the strong November season.
- **Promote high-margin products** (Printers, Bookcases, Accessories) and bundle them with high-volume clothing.
- **Encourage prepaid payments** (for example, a small prepaid discount) to reduce COD dependence and its return and failed-delivery risk.
- **Check costs in loss-making states** (Rajasthan, Andhra Pradesh) before expanding there.

## Limitations

- One year of data, so there's no year-over-year comparison.
- No cost breakdown, so losses can't be attributed to discounts, shipping or returns.
- One row (B-25933) reports profit equal to sale amount (100% margin). I flagged it as a likely data-quality issue.

## Tools

Power BI Desktop · Power Query · DAX · data modelling

## Files

- `Madhav_Ecommerce_Dashboard.pbix`: Power BI report (open with Power BI Desktop)
- `Orders.csv`, `Details.csv`: source data
- `dashboard-overview.png`, `dashboard-qtr2-filtered.png`: screenshots

## Author

Goutam Choudhary · [GitHub](https://github.com/Goutamchoudhary907) · [LinkedIn](https://linkedin.com/in/goutamchoudhary)
