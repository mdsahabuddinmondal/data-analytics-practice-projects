# 📱 Mobile Sales Analysis Dashboard | Microsoft Power BI

An interactive Power BI dashboard for analyzing mobile phone sales performance, customer behaviour, and purchasing trends across different brands, models, cities, and payment methods.

## 🖼️ Dashboard Preview

![Mobile Sales Analysis Dashboard](Dashboard-Preview.png)

## 📌 Project Overview

This is a **guided Power BI practice project** focused on analyzing mobile phone sales performance, customer behaviour, and purchasing trends using Microsoft Power BI.

The project explores different aspects of business performance, including brand-wise sales, mobile model performance, customer ratings, payment preferences, and geographical sales distribution.

The dashboard provides a visual overview of key business metrics and allows users to explore the data through interactive slicers.

This is my **first Power BI practice project**, recreated independently by following a tutorial from **Satish Dhawale (Founder of SkillCourse)** as part of my Data Analytics learning journey.

| Project Details | Information |
|---|---|
| **Project Name** | Mobile Sales Analysis |
| **Project Type** | Guided Practice Project |
| **Tool Used** | Microsoft Power BI |
| **Domain** | Sales Analytics |
| **Total Records** | 3,835 |
| **Total Columns** | 14 |
| **Number of Brands** | 5 |
| **Number of Cities** | 19 |
| **Time Period** | 2021–2024 |

## 🎯 Project Objectives

- Analyze overall mobile sales performance.
- Compare sales performance across different mobile brands.
- Identify top-performing mobile models.
- Understand customer payment preferences.
- Analyze monthly and day-wise sales trends.
- Explore city-wise sales distribution.
- Evaluate customer ratings and purchasing behaviour.

## 📊 Dashboard Features

### 1. Key Performance Indicators (KPIs)

- Total Sales
- Total Quantity Sold
- Total Transactions
- Average Unit Price

### 2. Sales Performance Analysis

- Brand-wise Sales Comparison
- Mobile Model-wise Sales Analysis
- Monthly Quantity Trends
- Day-wise Sales Performance

### 3. Customer & Payment Analysis

- Customer Rating Analysis
- Payment Method Distribution
- Customer Purchasing Preferences

### 4. Geographical Analysis

- City-wise Sales Distribution using Map Visualization
- Comparison of Sales Performance across 19 Cities

### 5. Interactive Filters (Slicers)

The dashboard includes five interactive slicers:

- Month
- Brand
- Mobile Model
- Payment Method
- Day Name

These slicers allow users to filter the dashboard and explore sales performance from different perspectives.

## 🧮 DAX Measures

The following DAX measures were created to calculate the dashboard's key performance indicators.

**1. Total Sales**

```dax
Total_sales =
SUMX(
    'Sales Data',
    'Sales Data'[Units Sold] *
    'Sales Data'[Price Per Unit]
)
```

**2. Total Quantity**

```dax
Total_quantity =
SUM('Sales Data'[Units Sold])
```

**3. Total Transactions**

```dax
Total_transaction =
COUNTROWS('Sales Data')
```

**4. Average Unit Price**

```dax
Average =
AVERAGE('Sales Data'[Price Per Unit])
```

## 📂 Dataset Overview

The dataset contains mobile phone transaction records with information about products, sales, customers, and payment methods.

| Dataset Attribute | Details |
|---|---|
| Total Records | 3,835 |
| Total Columns | 14 |
| Number of Brands | 5 |
| Number of Cities | 19 |
| Date Range | 2021–2024 |

**Dataset Source:** Provided by Satish Dhawale as part of the SkillCourse Power BI tutorial.

## 🛠️ Tools & Technologies

- Microsoft Power BI
- Microsoft Excel
- DAX (Data Analysis Expressions)
- Data Analysis
- Data Visualization
- Interactive Dashboard Design

## 📚 Key Learnings

Through this practice project, I gained hands-on experience in:

- Developing interactive dashboards in Power BI.
- Creating DAX measures for business KPIs.
- Working with different data visualization techniques.
- Analyzing sales and customer-related data.
- Implementing slicers and interactive filters.
- Presenting information through data visualization and storytelling.

## 📁 Project Files

| File / Folder | Description |
|---|---|
| [Mobile-Sales-Analysis.pbix](Mobile-Sales-Analysis.pbix) | Power BI project file containing the data model, DAX measures, and interactive dashboard. |
| [Dashboard-Preview.png](Dashboard-Preview.png) | Dashboard preview image. |

## 🎓 Credits & Acknowledgement

This is a guided practice project created as part of my Data Analytics learning journey.

Special thanks to **[Satish Dhawale](https://www.linkedin.com/in/satish-dhawale/)**, Founder of SkillCourse, for providing the tutorial and guidance that helped me complete this practice project.

This dashboard was recreated independently by following the tutorial as part of my ongoing journey towards becoming a Data Analyst.

---

**Thanks for visiting! Feel free to explore the project. 😊**
