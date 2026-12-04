### Sales and Customer Data Analytics 
## Data Analytics Portfolio - Excel, SQL & Power BI

Welcome to my Data Analytics portfolio. This repo contains my projects on Sales and Customer data analysis, using Excel, SQL and PowerBI to clean data, find insights, and build dashboards.

# Tools Used

- Power BI Desktop - Data Cleaning + Dashboards Visualization
- PDF files - Original source data
- Microsoft Excel - Excel formulas + PivotTables for Summary
- Excel Formulas - SUMIFS, COUNTIFS, AVERAGEIF
- PostgreSQL - Data querying and analysis

# Excel Work

- Excel - Cleaned PDF data, fixed dates, removed duplicates
- PivotTables - Summarized revenue by Month, Region, Plan, Category
- Formulas - SUMIFS, COUNTIFS, AVERAGEIF for revenue
- Validation - Checked totals in Excel before SQL & Power BI visualization

# SQL WORK

- Imported cleaned data from Excel into PostgreSQL
- PostgreSQL - Queried cleaned sales and customer data:
- Total Revenue by Region, Year and Month
- Top 3 Customers by revenue
- Most profitable products & subscription category
- Monthly Trends
  
## Power BI Dashboards - Subscription & Sales Performance
Power BI Dashboards built from PDF source data; I cleaned the data, built the visuals, and added key insights for decision making.

# Dashboards
# 1. Subscription Performance Dashboard
File: ![Subscription Dashboard](subscription-dashboard.png)

**Key Insight:**
East has 0 cancellations| Basic subscription drives 33M revenue| South, North & West drive 45% plan cancellations.

**What the dashboard shows:**

- Total Cancellations: 4800
- Average Revenue: 365.35
- Revenue by Plan: Basic plan generates the highest at 33M
- Cancellations by Region: East has 0, South / North / West share the rest.
- Cancellations by Plan: Basic has the highest cancellation count.
- Revenue Trend: Revenue remained stable from January to December, with a slight drop for October.

**Business Insight:**
The Basic plan generates the most revenue but also has the highest cancellation. 
The East region shows strong customer loyalty for the Basic plan with zero cancellations.

## 2. Sales Performance Dashboard
File: ![Sales Dashboard](sales-dashboard.png)

**Key Insight:**
February is peak month with 2.8M revenue| South drives 44% of revenue| Hats & Shoes are top sellers

**What the Dashboard shows:**

- Total Revenue: 10.6M
- Total Sales Count: 50,000 (12,500 per region, 7500 per product)
- Sales by Month: February is the peak with 2.8M, other months are between 400k - 2.2M
- Revenue by Region: South 374K (44%), North 187K (22%), West 167K (19%), East 121K (14%)
- Top Products: Hats and Shoes lead sales followed by Jacket, T-Shirt, Gloves, Pants, and Socks.
- Top Customers: Top 5 customers range between 27.9k - 29.3k, showing close performance.

**Business Insight:** 
February is the best month for marketing campaigns. The South region drives the business, while Hat and Shoes are the products to prioritize for restocking.

# Data Source & Cleaning  
**Source: 2 PDF files- Customer Data and Sales Data** 

- Loaded PDF data into Power BI 
- Removed duplicates and blank rows
- Fixed date formats and revenue / Sales number formats
- Validated totals against the original PDF files  

# Folder Structure
- Excel - Excel cleaning and PivotTables files
- SQL - SQL query files
- Images - Dashboard pictures
- README - This file

# How To Use
- Power BI - Open Power BI to view dashboards
- Excel - Open Excel file to see cleaned data and PivotTables
- SQL - Run SQL files in PostgreSQL with the dataset.

# About Me
I'm a Data Analyst who turns messy data into clear decisions using Excel, SQL and Power BI.
