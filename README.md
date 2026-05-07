# Zepto Data Intelligence: Quick-Commerce Analysis 🛒

An exploratory data analysis (EDA) project focusing on the "Quick-Commerce" grocery sector. This project involves cleaning raw transactional data, correcting currency scaling issues, and extracting market insights using MySQL.

## 📊 Project Overview
This project analyzes item pricing, discounts, and category distribution for Zepto. The primary goal was to transform raw, unformatted data into a clean, queryable database to understand how pricing strategies vary across different grocery segments.

## 🛠️ Tech Stack
* **Database:** MySQL (Workbench)
* **Language:** SQL
* **Tools:** Data Scaling, Data Cleaning, Aggregation

## 🧼 Key Data Cleaning Steps
To ensure data accuracy, the following transformations were performed:
1.  **Decimal Correction:** Scaled `mrp` and `discountedSellingPrice` by dividing by 100 to fix raw data formatting.
2.  **Outlier Removal:** Identified and removed products with invalid pricing ($0$ MRP).
3.  **Schema Optimization:** Segregated project-specific tables to prevent database overlap.
4.  **Deduplication:** Utilized `DISTINCT` logic to identify unique product offerings across categories.

## 📈 Analysis & Insights
The SQL scripts included in this repo answer key business questions:
* **Pricing Strategy:** Which categories offer the highest average discount?
* **Inventory Depth:** Distribution of unique products per sub-category.
* **Value Analysis:** Identifying high-ticket vs. budget-friendly grocery items.

## 📂 Repository Structure
* `/scripts`: Contains the `.sql` files for table creation and cleaning.
* `/data`: The original and cleaned `.csv` datasets.
* `queries.sql`: Advanced analysis queries (Joins, CTEs, Aggregations).

---
*Developed as part of a Data Science exploration into Market Intelligence.*
