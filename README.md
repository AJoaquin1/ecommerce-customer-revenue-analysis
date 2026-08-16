# E-Commerce Customer & Revenue Analysis

An end-to-end e-commerce analytics project using **Python and Excel** to analyze 60,000 synthetic Shopify-style orders across a three-year period (2023–2025).

The objective of this project was to transform transactional sales data into actionable insights related to revenue growth, customer retention, product performance, purchasing behavior, and market opportunities.

## Project Overview

The analysis covers:

- Revenue trends and year-over-year growth
- Average Order Value (AOV)
- New and returning customer behavior
- Customer value
- Repeat-purchase rate
- Customer cohort analysis
- Lapsed customer identification
- Product revenue and unit sales
- Product combination / market basket analysis
- Geographic sales performance
- Discount usage
- Customer concentration
- B2B vs. consumer purchasing patterns

## Dataset

The project uses a synthetic Shopify-style e-commerce dataset created for portfolio demonstration purposes.

- 60,000 orders
- 17,831 unique customers
- 2023–2025 transaction history
- Order-level and product-level data
- Customer segmentation
- Geographic information
- Discount information

No real customer or company information is included.

## Key Findings

- Total revenue reached **$5.15M** across the analysis period.
- Revenue increased from **$1.45M in 2023 to $2.02M in 2025**.
- Revenue grew **16.6% YoY in 2024** and **19.6% YoY in 2025**.
- Average Order Value was approximately **$85.86**.
- **74.7%** of customers made multiple purchases.
- Average observed revenue per customer was approximately **$289**.
- **3,500 customers (19.63%)** were identified as lapsed.
- The **TrailPup Harness** generated the highest product revenue.
- The **Reusable Lint Roller** led unit sales among the Top 5 products.
- Business customers generated approximately **$196 AOV**, compared with **$70 for consumers**.
- California, Texas, and Florida were the strongest geographic markets by revenue.

## Business Recommendations

The analysis identified several potential opportunities:

1. Strengthen retention and win-back campaigns for previously engaged customers.
2. Test product bundles and cross-selling based on frequently purchased product combinations.
3. Explore dedicated B2B offers and volume incentives due to significantly higher B2B order values.
4. Prioritize products, customer segments, and geographic markets contributing most to revenue growth.
5. Continue monitoring customer cohorts to better understand repurchase timing and retention behavior.

## Tools & Technologies

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Jupyter Notebook**
- **Microsoft Excel**
- **Canva**

## Repository Structure

    ecommerce-customer-revenue-analysis/
    │
    ├── README.md
    ├── Ecommerce_Customer_Revenue_Analysis.ipynb
    │
    ├── data/
    │   ├── ecommerce_orders_FINAL.csv
    │   ├── ecommerce_order_items_FINAL.csv
    │   └── ecommerce_customers_FINAL.csv
    │
    ├── deliverables/
    │   └── Ecommerce_Customer_Revenue_Analysis.xlsx
    │
    └── images/
        ├── executive-summary.png
        ├── excel-dashboard.png
        └── cohort-analysis.png

## Analysis Workflow

The project follows a typical analytics workflow:

**Raw Data → Data Validation & Cleaning → Exploratory Analysis → KPI Calculation → Customer & Product Analysis → Visualization → Business Recommendations**

The Python notebook contains the technical analysis, while the Excel workbook provides a business-friendly analytical deliverable and dashboard.

## Portfolio Note

This project was developed as a portfolio case study to demonstrate an end-to-end e-commerce analytics workflow. The dataset is entirely synthetic, while the analytical methods and business reporting process are representative of the approach that could be applied to real-world e-commerce data.