# Madhav E-commerce Sales Dashboard (Power BI)

An interactive Power BI dashboard analyzing e-commerce sales across Indian states, product categories, payment modes and months.

![Dashboard overview](dashboard-overview.png)

*Filtered view (Qtr 2):*

![Qtr 2 view](dashboard-qtr2-filtered.png)

## Key numbers (full year, 2018)

| Metric | Value |
|---|---|
| Orders | 500 |
| Line items | 1,500 |
| Total sales | ₹438K |
| Total profit | ₹37K |
| Quantity sold | 5,615 units |
| Average order value (AOV) | ₹875.5 |

## What the dashboard shows
- **KPI cards:** Total Sales, Quantity Sold, Total Profit, Average Order Value
- **Sales by State** and **Sales by Customer** (bar charts)
- **Quantity by Category** and **Quantity by Payment Mode** (donut charts)
- **Profit by Month** (positive and negative months shown in different colors)
- **Profit by Sub-Category**
- **Slicers:** quarter buttons (Qtr 1–4) and a state dropdown, so every visual and card updates together

## Data
Two related tables joined on `Order ID` (one order to many line items):

| Table | Rows | Columns |
|---|---|---|
| `Orders.csv` | 500 | Order ID, Order Date, CustomerName, State, City |
| `Details.csv` | 1,500 | Order ID, Amount, Profit, Quantity, Category, Sub-Category, PaymentMode |

Source data is included in this repo: `Orders.csv` and `Details.csv`.

## Data-quality note: AOV
The dataset's `AOV` column was actually `Amount ÷ Quantity` (price per unit), so I replaced it with a measure: total sales ÷ distinct orders.

```DAX
AOV = DIVIDE(SUM(Details[Amount]), DISTINCTCOUNT(Orders[Order ID]), 0)
```

Result: **₹875.5 per order** (₹438K ÷ 500 orders).

## Key insights
- **Clothing dominates volume:** 63% of units sold, followed by Electronics (21%) and Furniture (17%).
- **Maharashtra is the top state** by sales (₹102.5K), ahead of Madhya Pradesh (₹87.5K).
- **Profit is uneven across the year:** May, July, September and December are loss-making months, while January–March and November are the strongest.
- **Printers and Bookcases** are the most profitable sub-categories (₹8.6K and ₹6.5K).
- **COD is the most-used payment mode** (44% of units), followed by UPI (21%).
- **Q2 is weak on profit:** ₹87K in sales produced only ₹882 in profit, because May was a large loss.

## Tools used
Power BI Desktop · Power Query · DAX · data modelling (two related tables)

## Files
- `Madhav_Ecommerce_Dashboard.pbix`: the Power BI report (open with Power BI Desktop)
- `Orders.csv`, `Details.csv`: source data
- `dashboard-overview.png`, `dashboard-qtr2-filtered.png`: screenshots

## Author
Goutam Choudhary · [GitHub](https://github.com/Goutamchoudhary907) · [LinkedIn](https://linkedin.com/in/goutamchoudhary)
