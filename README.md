
# Global Superstore | End-to-End Data Analysis

## Project Overview

An end-to-end data analysis project completed as part of my Data Analysis Internship at Primeor Solutions.

The project transforms raw retail data into actionable business insights using Microsoft Excel, SQL Server, and Power BI, covering sales performance, profitability, customer behavior, and operational efficiency.

## Project Objectives

- Clean and validate raw retail data.
- Analyze sales and profitability across markets, regions, and product categories.
- Identify top-performing products and customers.
- Evaluate discount strategies and shipping performance.
- Build an interactive dashboard to support business decisions.
- Provide actionable, data-driven recommendations.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning and exploratory analysis |
| Power Query | Data transformation and feature engineering |
| SQL Server | Data validation and business analysis |
| Power BI | Data modeling and interactive visualization |
| DAX | KPI calculations and time intelligence |

## Project Workflow

Raw Data → Data Cleaning → Feature Engineering → Excel Analysis → SQL Analysis → Data Modeling → Power BI Dashboard → Business Recommendations

## Dataset Overview

- **Records:** 51,271 cleaned sales records
- **Period:** 2011–2014
- **Markets:** 7
- **Regions:** 13
- **Product Categories:** 3
- **Sub-Categories:** 17
- **Identified Customer Names:** 795
- **Distinct Product Keys:** 10,766

## 1. Data Cleaning & Preparation

Data preparation was performed using Excel Power Query.

Key activities included:

- Removing exact duplicate records.
- Standardizing data types and date formats.
- Cleaning and trimming text values.
- Recovering 59 missing customer names using a validated composite-key lookup.
- Handling missing values without introducing unsupported assumptions.
- Validating numerical and categorical fields.
- Creating calculated columns for deeper analysis.

### Feature Engineering

- Days to Ship
- Profit Margin
- Profit Category
- Shipping Cost Ratio
- Sales per Unit
- Discount Category
- Order Month
- Order Quarter
- Order Day Name

## 2. Excel Analysis

Exploratory data analysis was conducted using PivotTables, PivotCharts, and calculated KPIs.

The analysis covered:

- Overall sales and profitability.
- Top 5 products by sales.
- Bottom 5 products by profit.
- Regional sales performance.
- Category profitability.
- Customer segment distribution.
- Monthly sales trends.

## 3. SQL Business Analysis

SQL Server was used to validate the cleaned dataset and answer ten business questions:

1. Top 10 profitable products.
2. Top 10 customers by sales.
3. Region-wise total sales.
4. Category-wise average profit.
5. Category with the highest average discount.
6. Orders with negative profit.
7. Monthly sales trends.
8. Market-wise revenue analysis.
9. Top-performing sub-categories.
10. Shipping mode usage.

SQL techniques included aggregate functions, GROUP BY, HAVING, CASE expressions, subqueries, date functions, and data validation queries.

## 4. Power BI Data Modeling

A star schema was developed to support efficient and consistent analysis.

### Fact Table

- Fact_Sales

### Dimension Tables

- Dim_Date
- Dim_Product
- Dim_Customer
- Dim_Geography

The model uses one-to-many relationships, single-direction filtering, and composite keys to address inconsistencies in the source data.

## 5. DAX & Time Intelligence

Key measures include:

- Total Sales
- Total Profit
- Total Orders
- Total Quantity
- Total Customers
- Total Products
- Average Discount
- Profit Margin
- Average Order Value
- Total Shipping Cost
- Previous Year Sales
- Previous Year Profit
- Sales YoY Growth %
- Profit YoY Growth %
- Sales YTD
- Profit YTD

## 6. Interactive Power BI Dashboard

The dashboard consists of three interconnected pages.

### Executive Overview

Provides a high-level summary of business performance, including key KPIs, monthly sales trends, market performance, and category profitability.

![Executive Overview](Screenshots/Executive_Overview.png)

### Sales Analysis

Explores sales growth, regional performance, category performance, customer segments, and year-over-year comparisons.

![Sales Analysis](Screenshots/Sales_Analysis.png)

### Products & Customers Analysis

Identifies top-performing products and customers, sub-category profitability, and segment-level sales and profit performance.

![Products and Customers](Screenshots/Products_Customers.png)

### Dashboard Features

- Interactive slicers
- Synchronized filters across pages
- Page navigation
- Dynamic KPIs
- Conditional formatting
- Top N filtering
- Custom tooltips
- Consistent dashboard design

## 7. Key Business Insights

| Metric | Result |
|---|---:|
| Total Sales | $12.64M |
| Total Profit | $1.47M |
| Profit Margin | 11.61% |
| Average Discount | 14.29% |
| Total Quantity | 178K |
| Average Order Value | $490.78 |
| Total Shipping Cost | $1.35M |
| Sales Growth in 2014 | 26.13% |

### Key Findings

- APAC and EU contribute approximately 51.6% of total revenue.
- Central is the highest-performing region by sales.
- Technology generates the highest total profit.
- Furniture has the highest average discount and the lowest total profit among the three categories.
- Consumer is the largest customer segment by revenue.
- Copiers is the most profitable product sub-category.
- Standard Class is the most frequently used shipping mode.

## 8. Business Recommendations

- Prioritize high-performing markets and profitable product categories.
- Review discount and pricing strategies within the Furniture category.
- Investigate loss-making orders to identify profitability drivers.
- Strengthen customer retention and loyalty initiatives.
- Use historical sales trends to support demand forecasting.
- Evaluate shipping costs and operational efficiency.

## 9. Data Quality & Limitations

- 14 missing profit values were retained as null rather than replaced with estimated values.
- 20 unresolved customer names were classified as Unknown.
- Unknown customers were excluded from identified-customer counts and customer rankings.
- Composite product keys were used because some product IDs were associated with multiple product names.
- Customer counts represent distinct identified names rather than independently verified individuals.
- Profit-based metrics reflect available profit records.
- Recommendations are based on historical descriptive analysis and require further validation before implementation.

## Repository Structure

    Global-Superstore-Data-Analysis/
    ├── Data/
    ├── Excel/
    ├── SQL/
    ├── Power BI/
    ├── Reports/
    ├── Screenshots/
    └── README.md

## Final Business Report

[Business Insights Report (PDF)](Reports/Business_Insights_Report.pdf)

## Conclusion

This project demonstrates the complete data analysis lifecycle, from raw data preparation and validation to interactive reporting and actionable business recommendations.

It highlights my ability to combine Excel, SQL, and Power BI to transform complex datasets into meaningful business insights.

