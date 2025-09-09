# **Superstore Sales Dashboard (Power BI & DAX)**

This project analyzes **Superstore sales performance** using **Power BI** and **DAX**. The dataset includes transactional data such as sales, profit, customers, and product categories, enabling deep insights into business performance.
<img width="958" height="527" alt="image" src="https://github.com/user-attachments/assets/f1cbc722-a91c-4611-92e8-1c2f7dbed7db" />

---

## Table of Contents

* [1. Data Analysis Workflow](#1-data-analysis-workflow)
* [2. Project Goal](#2-project-goal)
* [3. Dataset Source & Preparation](#3-dataset-source--preparation)
* [4. DAX Calculations (New Columns & Measures)](#4-dax-calculations-new-columns--measures)
* [5. Power BI Dashboard Visualizations](#5-power-bi-dashboard-visualizations)
* [6. Insights Q\&A](#6-insights-qa)
* [7. Technologies Used](#7-technologies-used)
* [8. Final Thoughts](#8-final-thoughts)

---

## **1. Data Analysis Workflow**

1. Import **Sample Superstore dataset** into Power BI.
2. Data cleaning and validation (dates, missing values, profit calculation).
3. Create calculated columns and measures with **DAX**.
4. Add **hierarchy (Category → Sub-Category)** for drill-down analysis.
5. Design KPIs for performance tracking.
6. Build an interactive dashboard with filters for year & category.

---

## **2. Project Goal**

To design an interactive **Sales Performance Dashboard** that helps identify trends in:

* **Sales growth** over time
* **Profitability by category & segment**
* **Top-performing customers & cities**
* **Regional performance**
* **Category vs. Sub-Category drill-down insights**

This helps managers make **data-driven decisions** to improve profitability and efficiency.

---

## **3. Dataset Source & Preparation**

* **Dataset:** Sample Superstore Data
* **Key Features Included:**

  * `Order Date`, `Ship Date`
  * `Customer Name`, `Segment`, `Region`
  * `Category`, `Sub-Category`, `Product Name`
  * `Sales`, `Quantity`, `Profit`

---

## **4. DAX Calculations (New Columns & Measures)**

### **New Column**

```DAX
Profit Status = 
IF('Sample - Superstore'[Profit] < 0, "Loss", "Profit")
```

### **Measures (KPIs)**

```DAX
Sales = SUM('Sample - Superstore'[Sales])

Profit = SUM('Sample - Superstore'[Profit])

Quantity = SUM('Sample - Superstore'[Total Quantity])

Average Order Value = 
DIVIDE(
    SUM('Sample - Superstore'[Sales]), 
    DISTINCTCOUNT('Sample - Superstore'[Order ID])
)

Profit Margin = 
DIVIDE(
    SUM('Sample - Superstore'[Profit]),
    SUM('Sample - Superstore'[Sales])
)
```

---

## **5. Power BI Dashboard Visualizations**

* **KPI Cards:**

  * Sales (2.3M)
  * Profit (286.4K)
  * Quantity (38K)
  * Average Order Value (458.6)

* **Line Chart:** Sales vs. Profit by Year

* **Bar Chart:** Top 5 Customers by Sales

* **Donut Chart:** Sales by Segment (Consumer, Corporate, Home Office)

* **Bar Chart:** Sales by Category (Technology, Furniture, Office Supplies)

* **Hierarchy Drill-Down (Category → Sub-Category):**

  * Allows drilling from high-level categories down to detailed sub-category performance.
  * Example: *Technology → Phones / Machines / Accessories / Copiers*.

* **Table:** Detailed breakdown of categories and sub-categories with sales values.

* **Map:** Top 10 Cities by Sales
<img width="958" height="540" alt="image" src="https://github.com/user-attachments/assets/2813332c-4116-419c-82cb-e3359db41d29" />


---

## **6. Insights Q\&A**

**Examples:**

* **Q:** Which category contributes most to sales?
  
  **A:** Technology leads with \~836K sales (\~36%).

* **Q:** Within Technology (the top category), which sub-category contributes most?
  
  
  **A:** Phones (\~330K) lead, followed by Machines (\~189K).

* **Q:** Who is the top customer by sales?
  
  **A:** Sean Miller with \~30K sales.

* **Q:** Which segment drives the largest revenue share?
  
  **A:** Consumer segment contributes \~50.6% (\~1.16M sales).

* **Q:** Which year shows the highest sales & profit growth?
  
  **A:** 2017 recorded the peak performance across both sales and profit.

* **Q:** Are there unprofitable products?
  
  **A:** Yes, items with **Profit Status = "Loss"** can be filtered to identify weak performers.

---

## **7. Technologies Used**

* **Power BI** – Data modeling, DAX measures, and dashboard design
* **DAX** – For calculated measures & KPIs
* **CSV/Excel** – Source data

---

## **8. Final Thoughts**

This project demonstrates how **Power BI + DAX** can turn raw sales transactions into actionable insights. The dashboard highlights profit drivers, loss-making products, and customer performance—helping businesses improve decision-making and profitability.
