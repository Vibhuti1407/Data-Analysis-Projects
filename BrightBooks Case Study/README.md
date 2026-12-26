# BrightBooks Sales Performance & Analytics Dashboard (Power BI)

A clean, decision-ready Power BI dashboard built to transform a raw, uncleaned two-year export from BrightBooks' legacy order system into trustworthy executive insights. This project showcases end-to-end data cleaning in Power Query, Star Schema modeling, DAX analytics, and answer-first dashboard design.

## 📊 Live Dashboard Preview
<img width="1698" height="955" alt="image" src="https://github.com/user-attachments/assets/8f36a27a-8eb9-4619-9204-87b76bb8d590" />


---

## 🎯 Business Objective
BrightBooks has been selling books online for two years, with decisions largely driven by gut feel. his project audits and repairs the raw system export to deliver reliable answers on:
* **True business size:** Total sales, cost, profit, profit margin, orders, and active buyers (out of 40 customers on file).
* **Revenue drivers:** Top genres, broad group performance (*Fiction, Non-Fiction, Kids*), and bestselling books.
* **Customer profile:** Spending patterns across income groups and geographic distribution.
* **Seasonality & trends:** How sales accumulate through the year and whether growth is driven by **more orders** or **bigger baskets (AOV)**.
* **Target performance:** Actual sales vs. annual genre targets for **2022** and **2023**.

---

## 🛠️ Tech Stack & Skills Showcased
* **Business Intelligence:** Power BI Desktop
* **Data Cleaning (ETL):** Power Query (fixing text-formatted amounts, removing stray/empty rows and duplicates, reshaping `Targets.csv` from wide to long format)
* **Data Modeling:** Star Schema architecture (Fact, Dimension, and reshaped Target tables)
* **Calculations:** DAX (KPIs, % of Total Share, Ranking, Time-based Trends, Average Order Value, Actual vs. Target Variance)
* **UI/UX Design:** Clean, answer-first executive layout with scannable visuals and clear visual hierarchy

---

## 🗂️ Data Model Structure
The project transforms 6 raw CSV files into a clean **Star Schema** for accurate filtering and aggregation. As a core data-quality check, the cleaned `FactSales` table contains **exactly 236 valid rows**.

* **Fact Table:**
  * `FactSales` (Cleaned transactional sales data: 236 verified rows)
* **Target Table:**
  * `Targets` (Unpivoted/reshaped from `Targets.csv` to compare 2022 & 2023 actuals vs. targets by genre)
* **Dimension Tables:**
  * `DimDate` (Dedicated calendar table for time-based analysis and seasonality)
  * `DimBook` (Book catalog and individual title details)
  * `DimGenre` (Genre definitions and broad category rollups: *Fiction, Non-Fiction, Kids*)
  * `DimCustomer` (Customer demographics, income brackets, and location for the 40 customers on file)

---

## 🧪 Key DAX Formulas Implemented

*(Replace or adjust table/column names below to match your exact Power BI model.)*

### 1. Profit Margin %
Calculates true profitability relative to verified total sales.
```dax
Profit Margin % = 
DIVIDE(
    [Total Profit], 
    [Total Sales], 
    0
)
```

### 2. Average Order Value (AOV)
Measures whether revenue growth comes from bigger baskets or higher order volume.
```dax
Average Order Value = 
DIVIDE(
    [Total Sales], 
    [Total Orders], 
    0
)
```

### 3. Genre Share of Total Sales %
Shows whether BrightBooks is overly dependent on a single genre.
```dax
Genre Sales Share % = 
DIVIDE(
    [Total Sales], 
    CALCULATE([Total Sales], ALL('DimGenre')), 
    0
)
```

### 4. Actual vs. Target Variance
Compares verified sales against the reshaped `Targets` table.
```dax
Sales vs Target = 
[Total Sales] - [Total Target]
```

---

## 📈 Key Dashboard Features Built
* **Verified Data Pipeline:** Cleaned raw export anomalies (text-stored numbers, blank/stray rows, and duplicate records) and validated the 236-row `FactSales` integrity check before trusting any KPI.
* **Answer-First Executive Summary:** High-level KPI cards highlighting true Sales, Cost, Profit, Profit Margin, Total Orders, and Active Customers.
* **Genre & Category Breakdown:** Visualizes revenue concentration by individual genre and broad rollups (*Fiction, Non-Fiction, Kids*), alongside top-selling book rankings.
* **Customer Segmentation:** Groups customers into logical income bands and maps geographic distribution to identify high-value segments.
* **Seasonality & AOV Trend Analysis:** Tracks monthly sales buildup alongside order volume and Average Order Value over time.
* **Actual vs. Target Tracking:** Clean variance visuals comparing 2022 and 2023 genre performance against founder targets.

---

## 💡 Core Insights Uncovered
*(Fill in your exact numbers from `Brightbooks.pbix` before publishing.)*
* **True Business Size:** Total verified sales of `[Insert Amount]`, profit of `[Insert Amount]` (`[Insert %]` margin) across `[Insert #]` orders and `[Insert #]` active buyers.
* **Genre Concentration:** `[Top Genre]` leads revenue with `[Insert %]` of total sales; `[Top Broad Group]` dominates overall volume.
* **Customer & Growth Drivers:** `[Summarize whether higher-income customers spend more, top city/country, and whether growth is driven by more orders or higher AOV.]`
* **Target Performance:** Beat targets in `[Insert Genres/Year]` and missed in `[Insert Genres/Year]`.

---

## 📌 Executive Recommendation
* **We found:** `[Your 1-line core discovery from the data]`
* **It matters because:** `[Your 1-line business impact]`
* **Next we should:** `[Your 1-line concrete action for Farah Qureshi]`

---

## 🚀 How to View This Project
1. Clone or download this repository.
2. Open `Brightbooks.pbix` in **Power BI Desktop**.
3. Explore the **Power Query Editor** to inspect the data-cleaning steps and reshaped target table.
4. Review the **Model View** and interactive report pages.
