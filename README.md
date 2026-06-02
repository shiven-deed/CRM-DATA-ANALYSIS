# CRM Sales Data Harmonization & ETL Pipeline

## Project Objective
Harmonized a fragmented CRM database consisting of five distinct CSV files into a single, clean master dataset for downstream analysis. The goal was to resolve data entry inconsistencies, handle missing values, and engineer business-critical features regarding sales performance.

## Tech Stack
* **Python** (Pandas, NumPy)
* **Environment:** Jupyter Notebook

## Data Cleaning & Transformation Process
* Exploratory Data Analysis (EDA) & Sanitization: Systematically identified and corrected data entry errors (e.g., spelling inconsistencies in sector names, mismatched product casing) and deduced business logic for expected nulls based on sales deal_stage before any merges occurred (see Data_Cleaning_and_EDA.ipynb).
* **Relational Merging:** Consolidated `CL_sales_pipeline.csv` with `CL_products.csv`, `CL_sales_teams.csv`, and `CL_accounts.csv` using a series of sequential left joins.
* **Text Standardization:** Identified and resolved foreign key mismatches caused by inconsistent data entry by applying string formatting to the `account` column (e.g., standardizing "Xx-zobam" to "Xx-Zobam" to ensure accurate merging).
* **Null Handling:** Systematically mapped remaining missing values in categorical and numerical columns (such as `sector`, `revenue`, `employees`, and `subsidiary_of`) to an "UNKNOWN" label to maintain dataset integrity without dropping valuable pipeline records.


## Feature Engineering
Created two new business metrics to enable immediate performance analysis:
* **`discount(%)`**: Calculated the percentage discount applied to each closed deal by comparing the product's base `sales_price` against the final `close_value`.
* **`sales_cycle`**: Converted datetime objects to calculate the total number of days between the initial `engage_date` and the final `close_date`.

## Business Value
The resulting `Master_df.csv` provides a unified, ready-to-query view of the sales pipeline, linking individual sales agents and their regional managers to specific product sales, account demographics, and deal lifecycles. This clean data structure is immediately ready for BI dashboard integration or machine learning applications.
