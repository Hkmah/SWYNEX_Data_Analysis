# Online Retail Data Analysis and Business Insights

## 1. Executive Summary

This project presents an end-to-end data analytics process carried out as the final project of the SWYNEX Technologies Data Analyst Internship.

Using the UCI Online Retail dataset, I analysed transactional data to investigate sales performance, customer purchasing behaviour, product performance, and geographic revenue distribution.

The project followed three major stages: data cleaning and preparation using Microsoft Excel, exploratory data analysis using Python, and interactive dashboard development using Power BI.

The analysis identified important business patterns, including revenue concentration in the United Kingdom, monthly sales trends, customer revenue contributions, and transaction irregularities. These findings were translated into an interactive dashboard to support the monitoring and interpretation of business performance.

## 2. Business Problem Statement

Retail businesses generate large volumes of transactional data through daily sales activities. However, raw transaction records do not automatically provide meaningful information about business performance.

Without proper data preparation and analysis, it can be difficult to understand revenue trends, identify high-performing products, recognise valuable customers, and evaluate geographic sales performance.

This project addresses the need to transform raw retail transaction data into useful business insights.

The analysis focuses on answering the following questions:

- What is the retailer's overall sales performance?
- How does revenue change over time?
- Which countries contribute the most to revenue?
- Which products generate the highest revenue and sales volume?
- Which customers contribute most to identified customer revenue?
- What transaction patterns and irregularities can be observed?

## 3. Project Objectives

The objectives of this project were to:

- Clean and prepare the raw dataset for analysis.
- Identify and investigate missing values, duplicates, and unusual records.
- Explore sales, customer, product, and geographic performance.
- Identify trends, patterns, and potential business concerns.
- Develop an interactive dashboard for communicating key performance indicators.
- Translate analytical findings into practical business recommendations.

## 4. Dataset Description

**Dataset:** Online Retail

**Source:** UCI Machine Learning Repository

**Period Covered:** 1 December 2010 – 9 December 2011

**Original Records:** 541,909

**Records After Duplicate Removal:** 536,641

The dataset contains transactional records from a UK-based online retail business.

### Dataset Variables

| Column | Description |
|---|---|
| InvoiceNo | Unique invoice identifier |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Number of units purchased |
| InvoiceDate | Date and time of transaction |
| UnitPrice | Price per unit |
| CustomerID | Customer identification number |
| Country | Customer's country |

Additional analytical fields, including transaction classification and revenue, were created during the analysis.

## 5. Data Cleaning and Preparation

**Tool: Microsoft Excel**

The initial dataset was examined to understand its structure, quality, and potential issues before analysis.

The preparation process involved:

- Identifying and removing 5,268 duplicate records.
- Investigating missing values, particularly in the CustomerID and Description columns.
- Reviewing inconsistent product descriptions.
- Examining unusual numerical values, including negative and zero quantities and unit prices.
- Assessing transaction records that required further investigation.

Missing customer identifiers were not replaced with fabricated values, as doing so could introduce inaccurate customer information.

The prepared dataset contained 536,641 records and was used for subsequent exploratory analysis.

[View the Data Cleaning and Preparation Documentation](../SWYNEX_Data_Cleaning_Preparation/README.md)

## 6. Exploratory Data Analysis

**Tools: Python, Pandas, NumPy, Matplotlib and Seaborn**

Exploratory data analysis was conducted to investigate the dataset and identify patterns relevant to the business problem.

The analysis covered:

**Sales Performance**
- Revenue generated from regular transactions.
- Monthly revenue trends.
- Monthly order volume.
- Geographic revenue distribution.

**Product Performance**
- Products generating the highest revenue.
- Products with the highest quantities sold.
- Product-level sales patterns.

**Customer Analysis**
- Revenue contribution by identified customers.
- Customer concentration among the highest-revenue customers.

**Transaction Analysis**
- Classification of regular transactions, cancellations, other negative transactions, and accounting adjustments.
- Investigation of negative quantities and unusual transaction values.
- Examination of the difference between regular transaction revenue and net transaction value.

Revenue was calculated using:

`Revenue = Quantity × UnitPrice`

Transaction records were classified to distinguish regular sales from cancellations and other non-standard transactions.

[View the Exploratory Data Analysis Documentation](../SWYNEX_Exploratory_Data_Analysis/README.md)

## 7. Key Findings

The analysis produced the following findings:

### Revenue Performance

- Regular transactions generated approximately **£10.63 million** in revenue.
- Net transaction value after accounting for the analysed transaction adjustments was approximately **£9.73 million**.
- The difference between regular transaction revenue and net transaction value was approximately **£905,041.79**.

### Geographic Performance

- The United Kingdom generated approximately **£8.99 million** in revenue.
- It was the largest revenue-generating country in the dataset, accounting for approximately 84.6% of regular transaction revenue.

### Monthly Performance

- November 2011 recorded the highest monthly regular transaction revenue, at approximately **£1.50 million**.
- Revenue increased considerably during September, October, and November 2011.

### Customer Performance

- The top 10 identified customers generated approximately **£1.54 million**.
- This represented approximately **14.46%** of regular transaction revenue.

### Transaction Patterns

- The dataset contained 3,836 unique cancellation invoice identifiers.
- These records highlighted the importance of distinguishing regular sales from cancellations and other non-standard transactions when evaluating business performance.

## 8. Interactive Dashboard Development

**Tool: Microsoft Power BI**

An interactive two-page dashboard was developed to present the results of the analysis and make important business metrics easier to explore.

### Page 1: Sales Performance Overview

This page provides an overview of the retailer's sales performance.

**Key Performance Indicators:**
- Total Revenue
- Total Orders
- Total Products
- Total Customers
- Cancellation Invoice Ratio

**Visualisations:**
- Monthly Revenue Trend
- Monthly Order Volume
- Top 10 Countries by Revenue

### Page 2: Product and Customer Analysis

This page focuses on product performance and customer revenue contribution.

**Visualisations:**
- Top 10 Products by Revenue
- Top 10 Products by Quantity Sold
- Top 10 Customers by Revenue

**Interactive Features:**
- Country slicers.
- Date-range slicers.
- Interactive charts that respond to user selections.
- Visual-level filters for focusing on regular transactions and actual products.

### Dashboard Preview

**Sales Performance Overview**

![Sales Performance Overview](../SWYNEX-Interactive-Dashboard/Sales_Performance_Overview.png)

**Product and Customer Analysis**

![Product and Customer Analysis](../SWYNEX-Interactive-Dashboard/Product_Customer_Analysis.png)

[View the Power BI Dashboard Documentation](../SWYNEX-Interactive-Dashboard/README.md)

## 9. Business Insights and Recommendations

The findings provide several areas the retailer could investigate to improve business understanding and decision-making.

| Finding | Business Implication | Recommendation |
|---|---|---|
| The UK accounts for approximately 84.6% of revenue. | Revenue is highly concentrated in one geographic market. | Explore opportunities to grow sales in other existing markets while maintaining the UK customer base. |
| November recorded the highest monthly revenue. | Sales activity may be influenced by seasonal demand or promotional periods. | Investigate seasonal purchasing patterns and plan inventory and marketing activities accordingly. |
| The top 10 identified customers contribute 14.46% of revenue. | A relatively small group of customers accounts for a meaningful share of identified customer revenue. | Consider customer retention and loyalty initiatives for high-value customers. |
| Cancellation invoice identifiers are present in the dataset. | Cancellations affect the interpretation of sales performance. | Monitor cancellation patterns and investigate their possible causes. |
| Product revenue and quantity rankings differ. | High sales volume does not necessarily translate into the highest revenue. | Evaluate product pricing, sales volume, and revenue together when making product decisions. |

These recommendations are based on observed patterns in the dataset. Further investigation would be needed to establish the underlying causes of these patterns.

## 10. Limitations of the Analysis

The following limitations should be considered when interpreting the results:

- **Missing Customer IDs:** Some transactions did not contain customer identifiers. Consequently, customer-level analysis applies only to records with available customer information.
- **Incomplete December 2011 Data:** The dataset ends on 9 December 2011, meaning December does not represent a complete month.
- **Historical Dataset:** The data covers 2010–2011 and may not reflect current retail market conditions.
- **Transaction Classification:** Negative quantities and cancellation invoice identifiers were examined separately to avoid treating all non-standard transactions as ordinary sales.
- **Business Context:** The dataset does not explain the reasons behind sales fluctuations, cancellations, or customer purchasing decisions.

## 11. Tools and Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Data cleaning and preparation |
| Python | Exploratory data analysis |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations and transaction classification |
| Matplotlib | Data visualisation |
| Seaborn | Statistical data visualisation |
| Power BI | Interactive dashboard development |
| DAX | Dashboard calculations and measures |

## 12. Project Structure

The complete internship work is organised into the following project folders:

```text
SWYNEX_Data_Analysis/
├── Online Retail Cleaned.xlsx
├── Online Retail.xlsx
├── README.md
│
├── SWYNEX_Data_Cleaning_Preparation/
│   └── README.md
│
├── SWYNEX_Exploratory_Data_Analysis/
│   └── README.md
│
├── SWYNEX-Interactive-Dashboard/
│   ├── README.md
│   ├── Sales_Performance_Overview.png
│   └── Product_Customer_Analysis.png
│
└── SWYNEX_Final_Analytics_Project/
    └── README.md
```

## 13. Conclusion

This project demonstrates the application of an end-to-end data analytics workflow, from preparing raw transactional data to exploring business patterns and presenting findings through an interactive dashboard.

Working through the different stages strengthened my practical understanding of data cleaning, exploratory analysis, data visualisation, and business insight communication.

More importantly, the project reinforced the value of approaching data analysis as a process of understanding business problems, investigating available evidence, and communicating findings that can inform decision-making.

## 14. Project Resources

- [Task 1 – Data Cleaning and Preparation](../SWYNEX_Data_Cleaning_Preparation/README.md)
- [Task 2 – Exploratory Data Analysis](../SWYNEX_Exploratory_Data_Analysis/README.md)
- [Task 3 – Interactive Power BI Dashboard](../SWYNEX-Interactive-Dashboard/README.md)

**Organisation:** SWYNEX Technologies  
**Programme:** Data Analyst Internship  
**Project:** Final Data Analytics Project
