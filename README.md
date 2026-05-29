# 📊 Financial Analysis Dashboard – Power BI Project

## 📌 Project Overview

This project is a complete **Financial Performance Analysis Dashboard** built using Power BI.
It transforms raw financial data into meaningful business insights using **data modeling, DAX calculations, and time intelligence techniques**.

The goal of this project is to help businesses understand:

* Revenue performance
* Profit trends
* Sales performance
* Country-wise and segment-wise analysis
* Year-over-year growth insights

---

## 📁 Dataset Information

The dataset contains the following fields:

* Date
* Country
* Segment
* Product
* Units Sold
* Gross Sales
* Revenue
* Cost of Goods Sold (COGS)
* Net Profit

---

## 🧹 Data Preparation & Modeling

* Created a **Date Table using DAX (CALENDAR function)**
* Built relationships between Date Table and Fact Table
* Added calculated columns:

  * Month
  * Month Name
  * Year
  * Quarter
  * Day Name
* Ensured proper time intelligence structure for analysis

---

## 📐 DAX Measures Used

### 🔹 Core KPIs

* Total Revenue = SUM(Revenue)
* Total Sales = SUM(Gross Sales)
* Total Profit = SUM(Net Profit)
* Total COGS = SUM(COGS)

---

### 🔹 Time Intelligence Measures

* Revenue LY (Last Year)
* Profit LY (Last Year)
* Sales LY (Last Year)

Using:

* SAMEPERIODLASTYEAR()
* CALCULATE()

---

### 🔹 Analytical Measures

* Revenue by Country
* Profit by Country
* Sales by Country

Using:

* CALCULATE() with filters
* Filter context understanding

---

## 📊 Dashboard Features

The Power BI dashboard includes:

* KPI Cards (Revenue, Profit, Sales, COGS)
* Country-wise performance analysis
* Segment-wise breakdown
* Monthly trend analysis
* Year-over-Year comparison (LY metrics)
* Interactive filters and slicers

---

## 📈 Key Insights

From the analysis, we can identify:

* Top performing countries in revenue and profit
* Sales contribution by region
* Monthly performance trends
* Year-over-year growth comparison
* High and low-performing segments

---

## 🧠 Skills Demonstrated

This project demonstrates skills in:

* Power BI Data Modeling
* DAX (Data Analysis Expressions)
* Time Intelligence Functions
* Data Cleaning & Transformation
* Business KPI Development
* Dashboard Design & Visualization
* Analytical Thinking

---

## 🚀 Tools Used

* Power BI Desktop
* DAX (Data Analysis Expressions)
* Excel / CSV Dataset

---

## 📌 Project Outcome

This project demonstrates how raw financial data can be transformed into a **business intelligence dashboard** that supports decision-making.

It helps in understanding:

> “What happened, why it happened, and how performance is changing over time.”

---

## 👤 Author

**Ram**
Aspiring Data Analyst | Power BI | SQL | Python

---

## ⭐ Note

This is a learning and portfolio project built to strengthen real-world data analysis and business intelligence skills.





