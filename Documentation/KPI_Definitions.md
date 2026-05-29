#  KPI Definitions – Financial Analysis Project

## 💰 Total Revenue
Represents total income generated from sales.

Total Revenue = SUM(financials[Revenue])

## 📦 Total Sales

Represents total gross sales before deductions.

Total Sales = SUM(financials[Gross Sales])

## 📉 Total Profit

Represents final profit after subtracting costs.

Total Profit = SUM(financials[Net Profit])

## 💸 Total COGS

Cost of Goods Sold represents direct production cost.

Total COGS = SUM(financials[COGS])

## 📊 Revenue LY (Last Year)

Compares revenue with same period last year.

Revenue LY =
CALCULATE(
    [Total Revenue],
    SAMEPERIODLASTYEAR(DateTable[Date])
)

## 📈 Revenue YoY %

Shows year-over-year growth percentage.

Revenue YoY % =
DIVIDE(
    [Total Revenue] - [Revenue LY],
    [Revenue LY]
)

## Purpose of KPIs

These KPIs help in:

Understanding business performance
Comparing yearly growth
Identifying strong and weak areas