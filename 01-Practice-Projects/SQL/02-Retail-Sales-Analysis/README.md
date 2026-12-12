# 🛍️ Retail Sales Analysis | SQL

## 📌 Project Overview

This project focuses on analyzing retail sales data using SQL in PostgreSQL. The main objective was to clean the dataset, perform data analysis, and extract meaningful business insights by answering different business-related questions.

This is a Guided Practice Project completed as part of my journey towards becoming a Data Analyst.

## 🛠️ Project Details

- **Project Type:** Guided Practice Project
- **Tool:** PostgreSQL (pgAdmin 4)
- **Language:** SQL
- **Domain:** Retail Sales Analytics
- **Dataset:** Retail Sales Data
- **Total Records:** 1,997 (after cleaning)
- **Status:** Completed

## 🎯 Project Objectives

The main objectives of this project were:

- Create a table and import retail sales data.
- Clean the dataset by handling NULL values.
- Standardize inconsistent gender values.
- Analyze sales performance across different product categories.
- Identify customer purchasing patterns.
- Analyze monthly sales trends.
- Identify top customers based on total sales.
- Understand sales distribution across different time shifts.

## 📂 Dataset Information

The project uses a retail sales dataset containing transaction-level information.

**Dataset File:**  [Raw Data.csv](https://github.com/mdsahabuddinmondal/data-analytics-practice-projects/blob/main/01-Practice-Projects/SQL/02-Retail-Sales-Analysis/Raw%20Data.csv)

**Key Columns:**

| Column Name | Description |
|---|---|
| transaction_id | Unique transaction ID |
| sale_date | Date of the transaction |
| sale_time | Time of the transaction |
| customer_id | Unique customer ID |
| gender | Customer gender |
| age | Customer age |
| category | Product category |
| price_per_unit | Price per unit |
| quantity | Number of units purchased |
| cogs | Cost of goods sold |
| total_sale | Total sales amount |

## 🧹 Data Cleaning

Before performing the analysis, I carried out the following data-cleaning steps:

- Checked the dataset for missing (NULL) values.
- Removed records containing NULL values.
- Standardized gender values by replacing 'M' with 'Male' and 'F' with 'Female'.
- Verified the cleaned dataset.

After cleaning, the dataset contained **1,997 records**.

## 📊 SQL Analysis & Business Questions

I used SQL queries to answer the following 10 business questions:

**Q1.** Retrieve all records from the retail sales dataset.

**Q2.** Retrieve all transactions made by customers who purchased products from the Clothing category with a quantity greater than 4 in November 2022.

**Q3.** Calculate the total sales revenue and the total number of transactions for each product category.

**Q4.** Find the average age of customers who purchased products from the Beauty category.

**Q5.** Retrieve all transactions where total sales exceeded 1,000.

**Q6.** Calculate the total number of transactions made by each gender in each product category.

**Q7.** Calculate total monthly sales for each year and identify the best-selling month in each year.

**Q8.** Identify the top 5 customers based on their highest total sales.

**Q9.** Calculate the number of unique customers who purchased products from each category.

**Q10.** Categorize transactions into Morning, Afternoon, and Evening shifts and count the orders in each shift.

## 💡 Key SQL Concepts Used

Throughout this project, I practiced and applied the following SQL concepts:

- CREATE TABLE
- SELECT
- WHERE
- DELETE
- UPDATE
- IS NULL
- GROUP BY
- ORDER BY
- HAVING
- LIMIT
- DISTINCT
- COUNT()
- COUNT(DISTINCT)
- SUM()
- AVG()
- ROUND()
- CASE WHEN
- EXTRACT()
- Common Table Expressions (CTE)
- RANK() Window Function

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

## 📈 Key Findings

Based on the SQL analysis:

- **Electronics** generated the highest total sales revenue among the three product categories, with 313,810.
- **Clothing** recorded the highest number of transactions, with 701 orders.
- December was the best-selling month in both 2022 and 2023.
- Evening transactions recorded the highest order volume, with 1,062 orders.
- The dataset contains 1,997 records after data cleaning.

## 🙏 Acknowledgements

Special thanks to **[Shakthi Sharma](https://www.linkedin.com/in/shakthi-sharma/), Trainer at SkillCourse**, for providing the tutorial and guidance that helped me complete this guided practice project.

I completed this project by following the tutorial and practicing the SQL queries independently to improve my understanding of data cleaning and data analysis.

---

**Thanks for visiting! Feel free to explore the project. 😊**
