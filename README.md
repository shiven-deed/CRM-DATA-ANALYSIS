# CRM Sales Data Harmonization & ETL Pipeline

## Project Objective
Harmonized a fragmented CRM database consisting of five distinct CSV files into a single, clean master dataset for downstream analysis[cite: 1]. The goal was to resolve data entry inconsistencies, handle missing values, and engineer business-critical features regarding sales performance.

## Tech Stack
* **Python** (Pandas, NumPy)[cite: 1]
* **Environment:** Jupyter Notebook[cite: 1]

## Data Cleaning & Transformation Process
* **Relational Merging:** Consolidated `CL_sales_pipeline.csv` with `CL_products.csv`, `CL_sales_teams.csv`, and `CL_accounts.csv` using a series of sequential left joins[cite: 1].
* **Text Standardization:** Identified and resolved foreign key mismatches caused by inconsistent data entry by applying string formatting to the `account` column (e.g., standardizing "Xx-zobam" to "Xx-Zobam" to ensure accurate merging)[cite: 1].
* **Null Handling:** Systematically mapped remaining missing values in categorical and numerical columns (such as `sector`, `revenue`, `employees`, and `subsidiary_of`) to an "UNKNOWN" label to maintain dataset integrity without dropping valuable pipeline records[cite: 1].

## Feature Engineering
Created two new business metrics to enable immediate performance analysis:
* **`discount(%)`**: Calculated the percentage discount applied to each closed deal by comparing the product's base `sales_price` against the final `close_value`[cite: 1].
* **`sales_cycle`**: Converted datetime objects to calculate the total number of days between the initial `engage_date` and the final `close_date`[cite: 1].

## Business Value
The resulting `Master_df.csv` provides a unified, ready-to-query view of the sales pipeline, linking individual sales agents and their regional managers to specific product sales, account demographics, and deal lifecycles[cite: 1]. This clean data structure is immediately ready for BI dashboard integration or machine learning applications.
