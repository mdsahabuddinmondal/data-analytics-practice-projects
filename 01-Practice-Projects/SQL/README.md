# 🛍️ Retail Sales Analysis | SQL

## 📌 Project Overview

This project focuses on analyzing retail sales data using SQL to explore sales performance, customer purchasing behavior, product categories, and transaction trends.

Using PostgreSQL, I performed data cleaning and analysis to answer 10 business-related questions and extract meaningful insights from retail sales data.

> **Project Type:** Guided Practice Project  
> **Tool:** PostgreSQL (pgAdmin 4)  
> **Language:** SQL  
> **Domain:** Retail Sales Analytics

## 🎯 Project Objectives

- Create a structured table to store retail sales data.
- Identify and handle NULL values.
- Standardize gender values for consistency.
- Analyze sales performance across product categories.
- Understand customer purchasing behavior.
- Identify top customers based on total sales.
- Analyze monthly sales trends.
- Explore transaction patterns across different time shifts.

## 🗂️ Dataset Overview

The project uses a retail sales dataset containing transaction-level information about customers, products, and sales.

| Attribute | Details |
|---|---|
| Dataset Name | Retail Sales Dataset |
| Total Records | 1,997 |
| Total Columns | 11 |
| File Format | CSV |
| Database | PostgreSQL |

**Dataset File:** [Download Raw Data.csv](Raw%20Data.csv)

### Dataset Columns

- Transaction ID
- Sale Date
- Sale Time
- Customer ID
- Gender
- Age
- Category
- Price Per Unit
- Quantity
- COGS
- Total Sale

## 🛠️ Tools & Technologies

- PostgreSQL
- pgAdmin 4
- SQL
- GitHub

## 🧹 Data Cleaning

The following data cleaning operations were performed:

- Checked records containing NULL values.
- Removed records containing NULL values.
- Standardized gender values by replacing 'M' with 'Male' and 'F' with 'Female'.
- Verified the cleaned dataset.

## 💡 SQL Concepts & Skills Used

- CREATE TABLE
- SELECT
- WHERE
- UPDATE
- DELETE
- DISTINCT
- ORDER BY
- GROUP BY
- Aggregate Functions (SUM, AVG, COUNT)
- ROUND
- LIMIT
- Common Table Expressions (CTE)
- Window Functions (RANK)
- EXTRACT
- CASE WHEN

## 📊 Business Questions & Analysis

A total of 10 business questions were explored:

1. **Daily Sales Analysis:** Retrieve all transactions made on November 5, 2022.
2. **Clothing Sales Analysis:** Find clothing transactions with quantities greater than 2 during November 2022.
3. **Category-wise Sales Analysis:** Calculate total sales revenue and transaction counts for each product category.
4. **Customer Age Analysis:** Calculate the average age of customers purchasing products from the Beauty category.
5. **High-value Transactions:** Retrieve transactions where total sales exceeded 1000.
6. **Gender-wise Transaction Analysis:** Calculate transaction counts by gender and product category.
7. **Monthly Sales Analysis:** Identify the best-selling month in each year using CTE and RANK().
8. **Top 5 Customers:** Identify the five customers with the highest total sales.
9. **Unique Customer Analysis:** Calculate unique customers for each product category.
10. **Sales by Time Shift:** Categorize transactions into Morning, Afternoon, and Evening shifts.

## 📸 Project Screenshots

### 1. Table Creation & Dataset Preview

![Table Creation and Dataset Preview](Screenshots/01-Table-Creation-and-Dataset-Preview.png)

### 2. Data Cleaning

![Data Cleaning](Screenshots/02-Data-Cleaning.png)

### 3. Category-wise Sales Analysis

![Category-wise Sales Analysis](Screenshots/03-Category-wise-Sales-Analysis.png)

### 4. Gender-wise Transaction Analysis

![Gender-wise Transactions](Screenshots/04-Gender-wise-Transactions.png)

### 5. Monthly Sales Analysis

![Monthly Sales Analysis](Screenshots/05-Monthly-Sales-Analysis.png)

### 6. Top 5 Customers Analysis

![Top 5 Customers Analysis](Screenshots/06-Top-5-Customers-Analysis.png)

### 7. Sales by Time Shift

![Sales by Time Shift](Screenshots/07-Sales-by-Time-Shift.png)

## 📁 Project Structure

```text
02-Retail-Sales-Analysis/
│
├── Screenshots/
│   ├── 01-Table-Creation-and-Dataset-Preview.png
│   ├── 02-Data-Cleaning.png
│   ├── 03-Category-wise-Sales-Analysis.png
│   ├── 04-Gender-wise-Transactions.png
│   ├── 05-Monthly-Sales-Analysis.png
│   ├── 06-Top-5-Customers-Analysis.png
│   └── 07-Sales-by-Time-Shift.png
│
├── Raw Data.csv
└── README.md
```

## 🎓 Key Learnings

- Improved practical understanding of PostgreSQL.
- Gained experience in data cleaning using SQL.
- Practiced aggregate functions and grouping techniques.
- Learned to use CTEs and window functions for monthly sales analysis.
- Improved problem-solving skills through business-related SQL queries.
- Gained experience in analyzing customer purchasing behavior and sales trends.

## 🙏 Acknowledgements

Special thanks to **[Shakthi Sharma](https://www.linkedin.com/in/shakthi-sharma/), Trainer at SkillCourse**, for providing the tutorial and guidance that helped me complete this guided practice project.

This project was completed as part of my ongoing Data Analytics learning journey.

---

⭐ **SQL Practice Project | Data Analytics Learning Journey**
