# 🛍️ Retail Sales Analysis | SQL

## 📌 Project Overview

This project focuses on analyzing retail sales data using SQL to explore sales performance, customer purchasing behavior, product categories, and transaction trends.

Using PostgreSQL, I performed data cleaning and analysis on retail sales data to extract meaningful business insights and answer important business questions.

> **Project Type:** Guided Practice Project  
> **Tool:** PostgreSQL  
> **Query Tool:** pgAdmin 4  
> **Domain:** Retail Sales Analytics

## 🎯 Project Objectives

- Analyze overall retail sales performance.
- Calculate total sales revenue across product categories.
- Understand customer purchasing behavior.
- Identify top customers based on total sales.
- Analyze monthly sales trends and identify the best-selling month.
- Explore gender-wise and category-wise transactions.
- Analyze sales distribution across different time shifts.

## 🗂️ Dataset Overview

This project uses a retail sales dataset containing transaction details, customer information, product categories, and sales amounts.

| Dataset Attribute | Details |
|---|---|
| Total Records | 1,997 |
| Total Columns | 11 |
| Dataset Format | CSV |
| Domain | Retail Sales |

**Dataset File:**

- [retail_sales.csv](Dataset/retail_sales.csv)

## 🛠️ Tools & Technologies

- PostgreSQL
- pgAdmin 4
- SQL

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
- BETWEEN
- LIMIT
- CTE (Common Table Expression)
- Window Functions (RANK)
- EXTRACT
- CASE WHEN

## 📊 Business Questions & Analysis

The following analyses were performed to explore different aspects of retail sales:

1. **Daily Sales Analysis** – Retrieve all sales transactions made on November 5, 2022.
2. **Clothing Sales Analysis** – Identify clothing transactions with quantities greater than 2 during November 2022.
3. **Category-wise Sales Analysis** – Calculate total sales revenue and transaction counts for each product category.
4. **Customer Age Analysis** – Calculate the average age of customers purchasing Beauty products.
5. **High-value Transactions** – Identify transactions with total sales exceeding 1000.
6. **Gender-wise Transaction Analysis** – Calculate transaction counts by gender and product category.
7. **Monthly Sales Analysis** – Calculate monthly sales and identify the best-selling month for each year using CTE and RANK().
8. **Top 5 Customer Analysis** – Identify the top five customers based on total sales.
9. **Unique Customer Analysis** – Calculate the number of unique customers in each product category.
10. **Sales by Time Shift** – Categorize transactions into Morning, Afternoon, and Evening shifts.

## 📸 Project Screenshots

The following screenshots showcase the dataset, data cleaning process, SQL queries, and analysis results.

### 1. Table Creation & Dataset Preview

![Table Creation and Dataset Preview](Screenshots/01-Table-Creation-and-Dataset-Preview.webp)

### 2. Data Cleaning

![Data Cleaning](Screenshots/02-Data-Cleaning.webp)

### 3. Category-wise Sales Analysis

![Category-wise Sales Analysis](Screenshots/03-Category-wise-Sales-Analysis.webp)

### 4. Gender-wise Transactions

![Gender-wise Transactions](Screenshots/04-Gender-wise-Transactions.webp)

### 5. Monthly Sales Analysis

![Monthly Sales Analysis](Screenshots/05-Monthly-Sales-Analysis.webp)

### 6. Top 5 Customers Analysis

![Top 5 Customers Analysis](Screenshots/06-Top-5-Customers-Analysis.webp)

### 7. Sales by Time Shift

![Sales by Time Shift](Screenshots/07-Sales-by-Time-Shift.webp)

## 📁 Project Structure

```text
02-Retail-Sales-Analysis/
│
├── Dataset/
│   └── retail_sales.csv
│
├── Screenshots/
│   ├── 01-Table-Creation-and-Dataset-Preview.webp
│   ├── 02-Data-Cleaning.webp
│   ├── 03-Category-wise-Sales-Analysis.webp
│   ├── 04-Gender-wise-Transactions.webp
│   ├── 05-Monthly-Sales-Analysis.webp
│   ├── 06-Top-5-Customers-Analysis.webp
│   └── 07-Sales-by-Time-Shift.webp
│
├── Retail Sales Analysis.sql
└── README.md
```

## 📚 SQL Query File

All SQL queries used in this project are available here:

[Retail Sales Analysis.sql](Retail%20Sales%20Analysis.sql)

## 🎓 Key Learnings

- Practiced data cleaning using SQL.
- Improved understanding of aggregate functions and GROUP BY.
- Learned to use CTEs and window functions for monthly sales analysis.
- Gained practical experience in analyzing customer purchasing behavior.
- Practiced solving business-related questions using PostgreSQL.

## 🙏 Acknowledgements

This project was completed as a guided practice project as part of my ongoing Data Analytics learning journey.

---

⭐ **SQL Practice Project | Data Analytics Learning Journey**
