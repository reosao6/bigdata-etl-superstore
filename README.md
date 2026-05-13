# Big Data ETL Pipeline Project - Superstore Sales Analysis

## Project Overview
This project addresses the business problem of efficiently processing and analyzing large retail sales data from multiple sources. Retail datasets often contain missing values, inconsistent formats, and large transaction records that are difficult to manage using traditional processing methods.
To solve this, the project implements a complete ETL (Extract, Transform, Load) pipeline using PySpark for distributed data processing and DuckDB for analytical storage and querying.
The project uses three datasets:
Superstore Sales Dataset (CSV) — Main dataset containing sales, profit, customer, and product information.
Titanic Dataset (Parquet) — Used to demonstrate handling of Parquet file formats in big data processing.
Region Priority Table — A custom PySpark table used for data enrichment and joins.
The ETL pipeline performs data cleaning, date formatting, transformation, and dataset integration before loading the processed data into DuckDB. The final data is visualized in a Power BI dashboard to analyze sales trends, profit performance, and category-wise sales insights.
The project demonstrates key big data engineering concepts such as distributed processing, multi-source integration, scalable ETL workflows, and business intelligence reporting.

## Architecture
Source 1 (CSV) + Source 2 (Parquet) + Source 3 (Table)
↓
PySpark (ETL + Cleaning)
↓
DuckDB (analytics.db)
↓
BI Dashboard
text

## Data Sources
- **Source 1**: Superstore Sales Dataset (CSV) — 9,994 rows  
- **Source 2**: Titanic Dataset (Parquet) — 891 rows  
- **Source 3**: Region Priority Table (created in PySpark)


## Technologies Used
- PySpark (Distributed Processing)
- DuckDB (Analytical Database)
- Python + Pandas (Cleaning)
- Kaggle Notebook (Execution)

## Data Sources
- **Source 1**: Superstore Sales Dataset (CSV) - 9,994 rows
- **Source 2**: Titanic Dataset (Parquet) - 891 rows
- **Source 3**: Region Priority Table (created in PySpark) - 4 rows

## Group Members & Contributions

| Member Name       ID       | Primary Contributions                              |
|--------------------------  |----------------------------------------------------|
| Mahlet Tekle     1601955   | Project Lead, PySpark ETL Script, Data Transformation|
| Tedros Kassahun  1601650   | DuckDB Setup & Loading, View Creation             |
| Wendesen Teshome 1501521   | Data Cleaning & Date Handling, Error Fixing       |
| Bezawit Nigatu   1601999   | Third Data Source Integration & Joining           |
| Haymanot Asrat   1601248   | Pipeline Testing & Optimization                   |
| Lamesegn Adane   1601853   | Documentation (README) & GitHub Management        |
| Hamza Endashaw   1601233   | BI Dashboard (Power BI/Tableau) & Screenshots    |

## How to Run the Pipeline

1. Clone this repository
2. Open the notebook in Kaggle
3. Run all cells
4. `analytics.db` will be generated in `/kaggle/working/`

## Features Implemented
- Used **3 distinct data sources** (including required Parquet file)
- Data cleaning for dirty columns (Sales, Profit, Order Date)
- Analytical View (`monthly_performance`) in DuckDB
- Scalable PySpark transformations

## BI Dashboard

**Tool Used**: Microsoft Power BI Desktop

**Key Visuals Included**:
- KPI Cards: Total Sales (3.41M), Total Profit (594.73K), Total Orders (5K), Avg Profit Margin
- Line Chart: Monthly Sales & Profit Trend (2014-2017)
- Bar Chart: Sales by Category
- Interactive Slicers: Year, Region, Category, Segment

**Main Insights**:
- Technology category generates the highest sales.
- Sales showed a significant drop after 2016.
- Consistent profit margins across years.

![Superstore Sales Dashboard]
<img width="1920" height="1080" alt="SSD" src="https://github.com/user-attachments/assets/16037125-a734-4073-909c-6c43b2504456" />


![Monthly Trend]
<img width="1920" height="1080" alt="MT" src="https://github.com/user-attachments/assets/3b865ced-64e9-45d7-b33d-7f370a2262f9" />

![Sales by Category]
<img width="1920" height="1080" alt="SC" src="https://github.com/user-attachments/assets/9b7a9f4a-627b-42ac-ba34-eccf0cb7154d" />

![With Filters]
<img width="1920" height="1080" alt="filters" src="https://github.com/user-attachments/assets/812795b2-b6b7-41ae-9747-a709d51d218f" />
