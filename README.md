# sales-performance-analytics
Interactive executive BI dashbord and reporting engine for sales performance analytics.
# Enterprise Sales Intelligence Dashboard

An interactive, production-ready executive BI dashboard and reporting engine built with a zero-server footprint using Tailwind CSS, Chart.js, and an optimized CSV engine.

To launch the system, open the main interface file **`sales performance analytics.html`** in any modern web browser.

---

## 📊 Platform Formula Reference

Use these matching formulas to sync data rules across other parts of your enterprise tech stack:

### 1. Total Revenue
* **Python (Pandas):** `total_revenue = df['Total_Sales'].sum()`
* **Power BI (DAX):** `Total Revenue = SUM(Sales[Total_Sales])`
* **SQL:** `SELECT SUM(Total_Sales) FROM Sales;`
* **Excel:** `=SUM(K:K)` *(Assumes Total_Sales is in Column K)*

### 2. Net Profit Margin
* **Python (Pandas):** `margin = (df['Profit'].sum() / df['Total_Sales'].sum()) * 100`
* **Power BI (DAX):** `Net Profit Margin = DIVIDE(SUM(Sales[Profit]), SUM(Sales[Total_Sales]), 0)`
* **SQL:** `SELECT (SUM(Profit) / SUM(Total_Sales)) * 100 FROM Sales;`
* **Excel:** `=SUM(N:N)/SUM(K:K)` *(Assumes Profit is in Col N and Total_Sales is in Col K; format as %)*

### 3. Average Order Value (AOV)
* **Python (Pandas):** `aov = df['Total_Sales'].mean()`
* **Power BI (DAX):** `AOV = DIVIDE(SUM(Sales[Total_Sales]), DISTINCTCOUNT(Sales[Order_ID]), 0)`
* **SQL:** `SELECT AVG(Total_Sales) FROM Sales;`
* **Excel:** `=AVERAGE(K:K)`

---

## 🗺️ CSV Schema Requirements

If uploading a custom dataset into `sales performance analytics.html`, format your CSV file with these exact column headers:

| Column Name | Type | Example |
| :--- | :--- | :--- |
| `Order_ID` | String | `1001` |
| `Order_Date` | Date (`YYYY-MM-DD`) | `2026-01-15` |
| `Customer_Name` | String | `Acme Corp` |
| `City` | String | `New York` |
| `Region` | String | `East` |
| `Product_Category` | String | `Technology` |
| `Product_Name` | String | `Cloud Server Pro` |
| `Sales_Rep` | String | `Alice` |
| `Units_Sold` | Integer | `5` |
| `Unit_Price` | Decimal | `500` |
| `Total_Sales` | Decimal | `2500` |
| `Payment_Method` | String | `Credit Card` |
| `Discount_%` | Decimal | `10` |
| `Profit` | Decimal | `600` |

---

This dashboard was created with AI to incorporate optimal frontend and data patterns:

Pre-Aggregated Matrix: To maximize client-side speed, AI pre-compiled a complex database of transactions into optimized JavaScript objects (FULL) for lag-free chart loads.

Interactive State Engine: AI structured an instant filtering pipeline (applyFilters) that dynamically recalibrates core KPIs, cross-calculates margins, and re-renders active chart views on the fly.

Modern UI Layout: Built using modern dark-theme best practices, responsive grid distributions, and micro-interactions powered by CSS Grid and Flexbox.
