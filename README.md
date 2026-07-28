# Customer_Ecommerce_analysis1
End-to-End Customer Shopping Behavior Analysis: From Python EDA and MySQL querying to an interactive Power BI dashboard tracking sales, customer segments, and discount impact.
# 🛒 Customer Shopping Behavior Data Analytics Project

## 📌 Overview
This project presents an end-to-end data analytics workflow analyzing customer purchasing patterns and demographic trends. The goal is to uncover business insights regarding customer segments, purchasing habits, discount impacts, and product popularities to support data-driven decision-making.

---

## 📊 Dataset
* **Dataset Name:** `customer_shopping_behavior.csv`
* **Description:** Contains customer demographics, transaction details, purchased items, category information, age groups, purchase amounts, and discount applications.

---

## 🛠️ Tools & Technologies
* **Python (Pandas, NumPy):** Data loading, Exploratory Data Analysis (EDA), binning (`pd.qcut`), and data cleaning.
* **MySQL:** Relational database storage, data querying, CTEs, window functions (`DENSE_RANK`), and aggregation logic.
* **Power BI:** Interactive dashboard creation, DAX measures, data modeling, and business visualization.
* **Gamma:** Presentation generation for executive reporting.

---

## 🚀 Step-by-Step Implementation

### Step 1: Data Loading & EDA (Python)
* Loaded `customer_shopping_behavior.csv` into Jupyter Notebook using **Pandas**.
* Inspected summary statistics, missing values, and data types.
* Created age groups (`Young Adult`, `Adult`, `Middle-aged`, `Senior`) using quantile binning (`pd.qcut`).

### Step 2: Database Connection & SQL Queries (MySQL)
* Created database `customer_behavior` and connected Python to MySQL via `sqlalchemy` and `pymysql`.
* Exported the cleaned DataFrame into a MySQL table.
* Executed business queries, including:
  * Comparing average purchase amounts across shipping types.
  * Ranking top 3 most purchased products within each category using `DENSE_RANK()` and CTEs.
  * Customer segmentation based on prior order history.

### Step 3: Interactive Dashboarding (Power BI)
* Connected Power BI Desktop directly to the MySQL database.
* Designed dynamic visuals tracking revenue, discount effectiveness, category breakdowns, and customer demographics.

### Step 4: Presentation & Reporting
* Compiled key findings, charts, and recommendations into a presentation deck created using **Gamma**.

---

## 📈 Dashboard Highlights
* **Key Metrics (KPIs):** Total Revenue, Average Order Value, Customer Count, and Discount Usage Rate.
* **Visual Insights:**
  * Sales & purchase frequency breakdown by age group and category.
  * Top-performing items ranked per product category.
  * Analysis of average order value comparing standard vs. express shipping.

---

## 💡 Key Results & Business Insights
1. **Age Group Segmentation:** Quantile analysis revealed distinct spending behaviors across age brackets, highlighting top revenue drivers.
2. **Category Performance:** Product ranking identified top-performing items in each category, aiding inventory optimization.
3. **Discount Effectiveness:** Evaluated the actual volume of purchases driven by discounts versus non-discounted sales.

---

## 💻 How to Run This Project

### 1. Python / EDA Setup
```bash
pip install pandas sqlalchemy pymysql
