# 🛍️ Nykaa Customer Retention & Acquisition Analysis | Power BI

An interactive Power BI dashboard for analyzing customer acquisition, repeat purchases, customer retention, and marketing performance using a sample Nykaa business dataset.

## 🖼️ Dashboard Preview

![Nykaa Customer Retention & Acquisition Dashboard](Dashboard-Preview.png)

## 📌 Project Overview

This is a **guided Power BI practice project** focused on understanding customer acquisition and retention patterns using a sample Nykaa business dataset.

The main business problem is to understand why some newly acquired customers return for repeat purchases while others do not.

The analysis explores different aspects of customer behavior, including acquisition channels, welcome offers, product categories, and Customer Acquisition Cost (CAC).

The project examines three key business hypotheses to understand how marketing channels, discount strategies, and product categories relate to customer retention.

An interactive dashboard was developed to present the key metrics and business findings, allowing users to explore the data through slicers and filters.

## 🎯 Business Objectives

The project focuses on answering three important business questions:

### H1: Do influencers bring one-time buyers?

- Compare repeat customer rates across acquisition channels.
- Evaluate Instagram Influencer performance against Google Ads, Organic, and Referral.
- Understand how acquisition channels relate to customer retention.

### H2: Does 40% off bring one-time buyers?

- Compare repeat customer rates across different welcome offers.
- Analyze the impact of 40% Off, 20% Off, and No Offer.
- Understand whether higher discounts are associated with lower repeat purchase rates.

### H3: Do skincare buyers come back more?

- Compare first and repeat orders across product categories.
- Identify categories with higher repeat order shares.
- Understand customer purchasing patterns across different categories.

## 📊 Dashboard Features

### 1. Key Performance Indicators (KPIs)

The dashboard tracks five important business metrics:

- **Total Sales:** ₹2.18M
- **New Customers:** 2K
- **Repeat Customers:** 603
- **Repeat Rate:** 30.15%
- **Customer Acquisition Cost (CAC):** ₹298.73

### 2. Customer Retention Analysis

The dashboard includes the following visualizations:

- Repeat Rate by Acquisition Channel
- Repeat Rate by Welcome Offer
- First Order vs Repeat Order by Product Category
- CAC by Acquisition Channel

### 3. Interactive Filters (Slicers)

The dashboard includes three interactive slicers:

- City
- Brand
- Order Date

These filters allow users to explore customer and order performance across different cities, product brands, and order dates.

## 📈 Key Business Insights

### 1. Acquisition Channel Performance

- Referral recorded the highest repeat customer rate at **39.93%**.
- Organic followed with a repeat rate of **34.96%**.
- Instagram Influencer recorded **30.65%**, higher than Google Ads at **21.03%**.

**Observation:** Instagram Influencer customers had a higher repeat rate than Google Ads customers. Therefore, the hypothesis that influencer marketing mainly brings one-time buyers was not supported by the observed data.

### 2. Welcome Offer Analysis

- No Offer customers recorded the highest repeat rate at **45.62%**.
- Customers receiving a 20% discount recorded **33.57%**.
- Customers receiving a 40% discount recorded the lowest repeat rate at **15.48%**.

**Observation:** Customers who received higher welcome discounts showed lower repeat rates. This suggests that offering larger discounts does not necessarily lead to better customer retention.

### 3. Product Category Analysis

The share of repeat orders within each product category was:

| Product Category | Repeat Order Share |
|---|---:|
| Skincare | 48.5% |
| Haircare | 46.0% |
| Bath & Body | 29.7% |
| Makeup | 15.8% |
| Fragrance | 11.6% |

**Observation:** Skincare and Haircare recorded the highest repeat order shares, while Makeup and Fragrance recorded comparatively lower shares.

### 4. Customer Acquisition Cost (CAC)

| Acquisition Channel | CAC |
|---|---:|
| Instagram Influencer | ₹423.73 |
| Google Ads | ₹382.76 |
| Referral | ₹150.00 |
| Organic | ₹73.35 |

**Observation:** Organic had the lowest customer acquisition cost, while Instagram Influencer had the highest.

## 📂 Dataset Information

The project uses four CSV files:

| Dataset | Description |
|---|---|
| [Orders.csv](Dataset/Orders.csv) | Contains order details, order dates, customer IDs, product IDs, quantities, discounts, and order types. |
| [Customers.csv](Dataset/Customers.csv) | Contains customer information, city, city tier, age group, acquisition channel, and welcome offer details. |
| [Products.csv](Dataset/Products.csv) | Contains product names, brands, categories, and product prices. |
| [Channels.csv](Dataset/Channels.csv) | Contains acquisition channel information, marketing expenditure, and channel types. |

**Dataset Overview:**

- Total Customers: 2,000
- Total Orders: 3,028
- Total Products: 29
- Acquisition Channels: 4
- Product Categories: 5

*Note: This project uses a sample dataset for practice and learning purposes. It is not actual internal Nykaa business data.*

## 🛠️ Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Cleaning
- Data Modeling
- Data Visualization
- Interactive Dashboard Design

## 📚 Key Learnings

Through this practice project, I gained hands-on experience in:

- Importing and working with multiple datasets in Power BI.
- Cleaning and transforming data using Power Query.
- Creating relationships between multiple tables.
- Developing DAX measures for business KPIs.
- Analyzing customer acquisition and retention patterns.
- Comparing marketing channels based on CAC and repeat rates.
- Evaluating customer behavior across different welcome offers.
- Building interactive dashboards using slicers and visualizations.
- Converting business questions into data-driven insights.

## 📁 Project Files

| File / Folder | Description |
|---|---|
| [Nykaa-Customer-Analysis.pbix](Nykaa-Customer-Analysis.pbix) | Complete Power BI report containing the data model, calculations, visualizations, and interactive dashboard. |
| [Dataset](Dataset/) | Folder containing all four CSV datasets. |
| [Dashboard-Preview.png](Dashboard-Preview.png) | Dashboard preview image. |

## 🎓 Credits & Acknowledgement

This is a guided practice project created as part of my Data Analytics learning journey.

Special thanks to **[Ayushi Jain](https://www.linkedin.com/in/ayushijain14/)** and **[WsCube Tech](https://www.linkedin.com/company/wscubetechindia/)** for providing the tutorial, business case study, and practical guidance throughout this project.

---

**Thanks for visiting! Feel free to explore the project. 😊**
