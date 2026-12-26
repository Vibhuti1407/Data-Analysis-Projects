# VoltEdge Electronics - Performance Review Dashboard (Power BI)

A clean, executive-ready Power BI dashboard designed to transform a messy three-year transactional export (2022–2024) from VoltEdge Electronics into actionable sales and profitability insights. This project showcases end-to-end Power Query data cleaning, Star Schema modeling, DAX time-intelligence calculations, and finding-led dashboard design.

## 📊 Live Dashboard Preview
<img width="1729" height="970" alt="image" src="https://github.com/user-attachments/assets/29de46f8-3b8b-4436-a015-0d3f14acd4dd" />


---

## 🎯 Business Objective
VoltEdge Electronics sells laptops, phones, audio, cameras, and accessories through its online website and five city retail stores. Prepared for the management team, this year-end performance review dashboard covers **2022–2024** (in USD `$`) to provide immediate clarity on:
* **Overall Performance:** Total sales, profit, profit margin, and order volume across all channels.
* **Category & Product Mix:** Which categories drive revenue (e.g., Laptops' share of total sales) and high-value order lines (`> $1,500`).
* **Year-over-Year Growth:** Annual sales comparisons (2022, 2023, 2024), YoY growth %, and identifying the strongest growth year.
* **Regional & Seasonal Trends:** Monthly sales patterns by year and interactive regional performance slicing.

---

## 🛠️ Tech Stack & Skills Showcased
* **Business Intelligence:** Power BI Desktop
* **Data Cleaning (ETL):** Power Query (removing junk header rows, promoting headers, standardizing mixed casing, trimming whitespace, fixing data types, deduplicating records, and imputing blank `SalesAmount` values)
* **Data Modeling:** Star Schema architecture with a dedicated, marked Date table
* **Calculations:** Advanced DAX (Time Intelligence, `CALCULATE` + `FILTER`, `% of Total`, Profitability & AOV metrics)
* **UI/UX Design:** One-page executive layout with interactive slicing and **finding-led visual titles**

---

## 🗂️ Data Model Structure
The project transforms 6 raw CSV files into a clean **Star Schema** for optimal filtering performance and accurate aggregations:

* **Fact Table:**
  * `Sales` (One row per order line: order number, date, product, customer, store, quantity, price, cost, and sales amount — deduplicated with no blank amounts)
* **Dimension Tables:**
  * `Date` (Full 2022–2024 calendar table, marked as the official Date Table for time intelligence)
  * `Product` (Products, subcategories, unit cost/price, and mapped `CategoryName`)
  * `Category` (Category key and category name, linked to `Product`)
  * `Customer` (Deduplicated customer records with standardized segment, region, and gender)
  * `Store` (Store city, region, and sales channel: *Online / Retail*)

---

## 🧪 Key DAX Formulas Implemented
### 1. Line Profit 
Calculates profit per order line before aggregating to totals.
```dax
Line Profit = 
'Sales'[SalesAmount] - ('Sales'[Order Quantity] * 'Sales'[UnitCost])
```

### 2. Core KPIs 
```dax
Total Sales = SUM('Sales'[SalesAmount])

Total Profit = SUM('Sales'[Line Profit])

Total Orders = DISTINCTCOUNT('Sales'[OrderNumber])

Profit Margin % = DIVIDE([Total Profit], [Total Sales])

Average Order Value = DIVIDE([Total Sales], [Total Orders])
```

### 3. Big Order Sales (> $1,500)
Isolates revenue generated from high-value order lines using `CALCULATE` and `FILTER`.
```dax
Big Order Sales = 
CALCULATE(
    [Total Sales],
    FILTER('Sales', 'Sales'[SalesAmount] > 1500)
)
```

### 4. Laptops' Share of Total Sales %
Calculates the percentage contribution of Laptops against all product categories.
```dax
Laptops Share of Total Sales = 
DIVIDE(
    CALCULATE(
        [Total Sales], 
        'Product'[Subcategory] = "Laptops"), 
        CALCULATE(
            [Total Sales], 
            ALL('Product')
        )
)
```

### 5. Time Intelligence 
Shifts context back one year to evaluate annual growth across 2022–2024 (2022 displays blank as no 2021 data exists).
```dax
Sales Last Year = 
CALCULATE(
    [Total Sales], 
    SAMEPERIODLASTYEAR('Date'[Date])
)

Sales YoY % = 
DIVIDE(
    [Total Sales] - [Sales Last Year], 
    [Sales Last Year]
)
```

---

## 📈 Key Dashboard Features Built
* **Verified Data Cleaning Pipeline:** Removed 2 junk header lines in `Product`, standardized mixed casing across `Subcategory`, `Segment`, and `Region`, trimmed extra spaces from `ProductName`, enforced strict data types, removed duplicates in `Sales` and `Customer`, and filled blank `SalesAmount` cells with `Order Quantity * UnitPrice`.
* **Executive KPI Cards:** Scannable top-level cards displaying **Total Sales**, **Total Profit**, **Profit Margin %**, and **Total Orders**.
* **Finding-Led Titles:** Every visual uses a clear, insight-driven headline rather than generic labels (e.g., *"Laptops drive two-thirds of sales"* instead of *"Sales by Category"*).
* **Multi-Dimensional Trend Visuals:**
  * Column chart for **Sales by Year** (2022–2024)
  * Sorted bar chart for **Sales by Category**
  * Line chart for **Monthly Sales** with one line per year
  * Annual **YoY % Matrix** comparing 2022, 2023, and 2024
* **Interactive Region Slicer:** Cross-filters every visual on the page seamlessly for regional deep dives.

---

## 💡 Core Insights Uncovered

* **Overall Business Size:** Total sales of `$7.80M` and profit of `$2.93M` (`37.53%` margin) across `5.97K` distinct orders (2022–2024).
* **Strongest Growth Year:** `2024` grew the most, achieving `29.81%` YoY sales growth.
* **Category Leadership:** Laptops generate `66%` of total revenue, leading all product categories.
* **High-Value Orders:** Order lines above `$1,500` contribute `$4.99M` in Big Order Sales, with an overall Average Order Value of `$1.31K`.

---

## 🚀 How to View This Project
1. Clone or download this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. Explore the **Power Query Editor** to review the data-cleaning transformations.
4. Check the **Model View** to inspect the Star Schema relationships and marked `DimDate` table.
5. Interact with the **Region slicer** and **Performance Review** report page.

---
*Note: VoltEdge Electronics is a fictional company created for teaching and portfolio demonstration. All data is synthetic. Amounts are in USD (`$`).*
