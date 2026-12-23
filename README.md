# Sales Dashboard 2024-2025 (Power BI)

An interactive Power BI dashboard that tracks revenue, profit and orders for a retail business across four regions of India. This is my first Power BI project, built to practise the full workflow: cleaning data, modelling it, writing DAX measures and designing a report.

![Sales dashboard](images/dashboard.png)

> The data is made up for practice. All amounts are in Indian rupees (₹).

## Questions the dashboard answers

- How much revenue and profit did the business make?
- Which months are the strongest and weakest?
- Which product categories and regions bring in the most revenue?

## Key insights

| Measure | Value |
|---|---|
| Total revenue | ₹24.12M |
| Profit | ₹5.19M (21.5% of revenue) |
| Orders | 1,345 |

- **Sales peak in October to December.** These three months bring in about 35% of revenue across the two years. November is the best month (₹3.30M) and April is the weakest (₹1.39M).
- **Electronics leads on revenue but has the lowest margin.** It makes up 78% of revenue at a 19% profit margin. Office Supplies is only 7% of revenue but has a 39% margin.
- **Two laptops bring in 58% of all revenue**, so the business depends heavily on them.
- **South is the largest region** with 34% of revenue, and West is the smallest with 14%.
- **Revenue was flat but profit grew.** From 2024 to 2025 revenue slipped 0.6%, while profit rose 4.3%.

## Data

[`data/Sales_Data.xlsx`](data/Sales_Data.xlsx) has three sheets:

| Sheet | Rows | Contents |
|---|---|---|
| Sales | 1,359 | Order ID, date, customer, product, quantity, discount, channel |
| Products | 12 | Product name, category, sub-category, unit price, unit cost |
| Customers | 60 | Customer name, segment, city, region |

## How I built it

### 1. Cleaned the data in Power Query

- Promoted the first row to headers and set the column types
- Removed 6 duplicate orders
- Removed 8 orders with no quantity
- Trimmed extra spaces from customer names
- Fixed inconsistent capital letters in City and Region (for example, "south" to "South")

This left 1,345 clean orders.

### 2. Built a star schema

Sales is the fact table in the middle, with three dimension tables around it. Each relationship is one-to-many.

```mermaid
erDiagram
    Products ||--o{ Sales : ProductID
    Customers ||--o{ Sales : CustomerID
    Date ||--o{ Sales : "Date = OrderDate"
```

The Date table is made with DAX:

```dax
Date = CALENDAR(DATE(2024,1,1), DATE(2025,12,31))
Year = YEAR('Date'[Date])
Month = FORMAT('Date'[Date], "MMM")
MonthNo = MONTH('Date'[Date])
```

`Month` is sorted by `MonthNo` so that the months run from January to December.

### 3. Wrote DAX measures

```dax
Total Revenue =
SUMX(Sales, Sales[Quantity] * RELATED(Products[UnitPrice]) * (1 - Sales[Discount]))

Total Cost =
SUMX(Sales, Sales[Quantity] * RELATED(Products[UnitCost]))

Profit = [Total Revenue] - [Total Cost]

Total Orders = DISTINCTCOUNT(Sales[OrderID])
```

### 4. Designed the report

- Cards for total revenue, profit and total orders
- Line chart of revenue by month
- Bar chart of revenue by category
- Donut chart of revenue by region
- Year and Region slicers that filter every visual

## Open it yourself

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free, Windows only).
2. Download [`Sales Dashboard Project.pbix`](Sales%20Dashboard%20Project.pbix) and open it. If you only want a quick look, there is also a [PDF version](Sales%20Dashboard%20Project.pdf).
3. To refresh the data, go to **Transform data > Data source settings** and point it to your copy of `Sales_Data.xlsx`.

## Tools

Power BI Desktop, Power Query, DAX, Excel
