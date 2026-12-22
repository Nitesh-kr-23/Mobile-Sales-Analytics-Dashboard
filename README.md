# Mobile-Sales-Analytics-Dashboard

An interactive Power BI dashboard analyzing mobile phone sales by brand, model, city, time, payment method and customer rating.

![Dashboard preview](dashboard.png)

## Objective
- Monitor overall mobile sales performance using key performance indicators.
- Identify top-performing brands, mobile models and cities.
- Analyze monthly and daily sales trends.
- Understand customer payment preferences and rating patterns.
- Explore geographical sales distribution to identify major revenue-generating markets.

## Dataset
| Item | Detail |
|---|---|
| Source format | Excel |
| Transactions | 3,835 |
| Period | 9 Oct 2021 to 8 Oct 2024 |
| Coverage | 5 brands, 15 models, 19 cities |

Columns include transaction ID, date, brand, model, units sold, price per unit, city, payment method, customer age and rating.

## Tools
Power BI Desktop, Power Query, DAX, Excel

## Data Preparation
- Set column data types in Power Query
- Combined day, month and year into a single date column
- Derived the day name from the date and removed redundant columns

## DAX Measures
```DAX
Total Sales = SUMX(Mobile_Sales_Data, Mobile_Sales_Data[Units Sold] * Mobile_Sales_Data[Price Per Unit])
Total Quantity = SUM(Mobile_Sales_Data[Units Sold])
Transactions = COUNTROWS(Mobile_Sales_Data)
Average = AVERAGE(Mobile_Sales_Data[Price Per Unit])
```

## Dashboard Features
- KPI cards for sales, quantity, transactions and average unit price
- Month and brand slicers
- Sales by city (map), model (top 5) and day of week
- Quantity trend by month
- Transactions by payment method, customer ratings and a brand summary table

## Key Insights
- Total sales are ₹76.9 crore from 19,150 units.
- Delhi and Mumbai contribute about 43% of sales.
- Apple leads the brands with about 21% of sales, though all five are fairly close.
- iPhone SE is the top model by sales.
- UPI is the most used payment method, at about 26% of transactions.
- About 61% of transactions are rated 4 or 5.

## How to Use
1. Clone or download this repository.
2. Open `Mobile_Sales.pbix` in Power BI Desktop.
3. Use the slicers to filter by month and brand.
