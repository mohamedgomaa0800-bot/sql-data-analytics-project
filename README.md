# SQL Data Analytics Project

## 📖 Overview
This project demonstrates end-to-end SQL Data Analytics, from exploring the Data Warehouse to generating business insights.

The analysis is built on top of the Gold Layer (Star Schema) from the Data Warehouse project, which contains clean, business-ready Dimensions and Facts:
- gold.dim_customers
- gold.dim_products
- gold.fact_sales

> This project is based on the SQL Data Analytics course by Data With Baraa.

## 🏛️ Data Architecture
![Data Architecture](docs/01_data_architecture.png)

## 🔄 Data Flow
![Data Flow](docs/02_data_flow.png)

## ⭐ Data Model
![Data Model](docs/03_data_model.png)

## 🔍 EDA - Exploratory Data Analysis
![EDA](docs/04_EDA.png)

## 📈 Advanced Analysis
![Advanced Analysis](docs/05_Advanced_Analysis.png)

## 🎯 Business Questions
This project answers key business questions like:
- What are the overall sales trends over time?
- Which products and categories generate the most revenue?
- Who are our best customers?
- How do customers behave over time? (New vs Returning)
- Which products should we focus on?

## 🛠️ Tools Used
- SQL Server (T-SQL)
- SQL Server Management Studio (SSMS)
- GitHub for version control

## 📂 Repository Structure
- 01_datasets/
- 02_docs/
- 03_scripts/
    - 00_init_database.sql
    - 01_database_exploration.sql
    - 02_dimensions_exploration.sql
    - 03_date_range_exploration.sql
    - 04_measures_exploration.sql
    - 05_magnitude_analysis.sql
    - 06_ranking_analysis.sql
    - 07_change_over_time_analysis.sql
    - 08_cumulative_analysis.sql
    - 09_performance_analysis.sql
    - 10_data_segmentation.sql
    - 11_part_to_whole_analysis.sql
    - 12_report_customers.sql
    - 13_report_products.sql
- README.md
- LICENSE

## 📊 Key Analyses
1. Change Over Time: Sales trends by Year and Month.
2. Cumulative Analysis: Running total of sales and moving average.
3. Performance Analysis: Year-over-Year comparison for products.
4. Part-to-Whole Analysis: Category contribution to total sales.
5. Data Segmentation: Grouping products by cost and customers by behaviour.
6. Customer Report: Full 360 view for each customer.
7. Product Report: Full 360 view for each product.

## 🚀 How to Use
1. First, build the Data Warehouse from this repo: sql-data-warehouse-project
2. Then, run the scripts in the 03_scripts/ folder in order, using SSMS.

## 👨‍💻 Author
Mohamed Gomaa

## 🙏 Credits
Based on the course by Data With Baraa.
