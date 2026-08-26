# PR. Final Project - Data Intelligence Dashboard

## Project Overview

This project is an Excel-based Data Intelligence Dashboard designed to analyze customer transaction data and convert the results into meaningful business insights.

The project uses Microsoft Excel to perform data cleaning, formula-based analysis, customer analysis, sales analysis, statistical analysis, visualization, and interactive dashboard creation.

The workbook contains more than 200 customer transaction records and includes information about transactions, customers, products, categories, payment methods, regions, customer segments, customer tenure, and revenue.

---

## Objective

The main objective of this project is to create a complete sales and customer analysis solution using Excel.

The project focuses on:

- Analyzing customer transactions
- Identifying high-value customers
- Finding frequently purchased products
- Analyzing revenue by region
- Analyzing customer segments
- Performing date and time analysis
- Performing What-If Analysis
- Performing Linear Regression
- Creating charts and visualizations
- Building an interactive dashboard
- Presenting insights through data storytelling

---

## Dataset

The main dataset is stored in the `Final Project Dataset` sheet.

The dataset contains transaction-level information including:

| Column | Description |
|---|---|
| Transaction_ID | Unique identifier for each transaction |
| Date | Transaction date |
| Customer_ID | Unique customer identifier |
| Customer_Name | Customer name |
| Product_ID | Unique product identifier |
| Product_Name | Purchased product |
| Category | Product category |
| Quantity | Number of units purchased |
| Unit_Price | Price per unit |
| Payment_Method | Payment method used |
| Region | Customer region |
| Customer_Segment | Customer segment |
| Customer_Since | Customer registration/joining date |
| Total_Amount | Total transaction value |

The dataset contains products from categories such as Electronics, Appliances, and Furniture. :contentReference[oaicite:1]{index=1}

---

## Workbook Structure

The project is organized into multiple sections/sheets for data analysis and reporting.

### Final Project Dataset

Contains the original transaction-level dataset used for the analysis.

### Date_Time_Functions

Used to practice and apply date and time functions to the transaction data.

The sheet includes fields such as:

- Today
- Current Timestamp
- Customer Age
- Customer Tenure

The functions implemented include:

- `TODAY()`
- `NOW()`
- `DATEDIF()`
- `EOMONTH()` :contentReference[oaicite:2]{index=2}

### Dashboard

Contains the final Data Intelligence Dashboard.

The dashboard includes:

- Total Revenue
- Transactions
- Customers
- Average Transaction
- Dashboard filters
- Top 5 Customers
- Revenue analysis
- Storytelling insights

The dashboard also includes Region and Customer Segment filters. :contentReference[oaicite:3]{index=3}

### Project Instructions

Contains the requirements and objectives for the project, including the required Excel functions, analysis techniques, visualizations, and dashboard components. :contentReference[oaicite:4]{index=4}

---

# Excel Functions Used

## Date and Time Functions

The project uses the following date and time functions:

```excel
TODAY()
NOW()
DATEDIF()
EOMONTH()
