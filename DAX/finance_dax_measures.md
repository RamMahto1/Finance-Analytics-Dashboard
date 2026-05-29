# 📐 Financial DAX Measures – Power BI Project

---

## 📊 1. Core KPI Measures

Total Revenue = SUM(financials[Revenue])

Total Sales = SUM(financials[Gross Sales])

Total Profit = SUM(financials[Net Profit])

Total COGS = SUM(financials[COGS])


## 📅 2. Time Intelligence Measures

### Revenue Last Year (LY)


Revenue LY =
CALCULATE(
    [Total Revenue],
    SAMEPERIODLASTYEAR(DateTable[Date])
)


### Profit Last Year (LY)


Profit LY =
CALCULATE(
    [Total Profit],
    SAMEPERIODLASTYEAR(DateTable[Date])
)


### Sales Last Year (LY)


Sales LY =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(DateTable[Date])
)


## 📈 3. Growth Analysis Measures

### Revenue Year-over-Year %


Revenue YoY % =
DIVIDE(
    [Total Revenue] - [Revenue LY],
    [Revenue LY]
)


### Profit Year-over-Year %


Profit YoY % =
DIVIDE(
    [Total Profit] - [Profit LY],
    [Profit LY]
)


## 🌍 4. Country-Level Analysis (Practice Measures)


USA Revenue =
CALCULATE(
    [Total Revenue],
    financials[Country] = "United States of America"
)



Canada Revenue =
CALCULATE(
    [Total Revenue],
    financials[Country] = "Canada"
)



Germany Revenue =
CALCULATE(
    [Total Revenue],
    financials[Country] = "Germany"
)

France Revenue =
CALCULATE(
    [Total Revenue],
    financials[Country] = "France"
)


## 🧠 5. Notes (Important Concept)

* All measures are **dynamic and filter-context based**
* Time Intelligence requires a proper **Date Table relationship**
* CALCULATE modifies filter context before aggregation
* One measure works across all countries and segments automatically

---

## 📌 End of File

This project demonstrates:

* Data modeling in Power BI
* DAX calculations for business KPIs
* Time Intelligence (YoY analysis)
* Filter context understanding
* Business reporting structure



