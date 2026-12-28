# Azure Data Pipeline Project

Learning project: cleaning data with pandas and storing it in Azure Data Lake Storage Gen2.

## What I've done so far
- Created Azure Data Lake (ADLS Gen2) with a raw-data container
- Practiced pandas: filtering, sorting, removing duplicates, handling missing values

## Tech
Python, pandas, SQL, Azure Storage

## Project 1: Retail Sales Data Pipeline

**Problem:** Raw sales data had duplicates and missing values.

**Steps:**
1. Stored raw CSV in Azure Data Lake (raw-data/sales)
2. Inspected data quality with pandas (info, isnull, duplicated)
3. Cleaned: removed duplicates, dropped rows with missing product/city, filled missing quantity with median
4. Added a total column (quantity x price)
5. Saved cleaned CSV to Azure (raw-data/clean)
6. Answered business questions with groupby

**Findings:** Tea generated the highest revenue; Lahore had the highest sales.

**Notebook:** [retail_project.ipynb](retail_project.ipynb)

**Tech:** Python, pandas, Azure Data Lake Storage Gen2

## Project 2: SQL Analysis on Cleaned Sales Data

**Problem:** Cleaned sales data needed to be queried like a real database.

**Steps:**
1. Loaded the cleaned CSV (from Project 1) into a SQLite database
2. Wrote SQL queries to answer business questions:
   - Total sales
   - Revenue by product (GROUP BY, ORDER BY)
   - Revenue by city
   - Orders above 1000 (WHERE)
   - Average order value per product (AVG)
3. Verified SQL results match the pandas groupby results from Project 1

**Notebook:** [sql_project.ipynb](sql_project.ipynb)

**Tech:** Python, pandas, SQLite, SQL

## Project 3: Reading Data Directly from Azure Data Lake

**Problem:** Data was moved manually between laptop and cloud.

**Steps:**
1. Connected Python (pandas + adlfs) to Azure Data Lake Storage Gen2
2. Read the cleaned CSV directly from raw-data/clean using an abfs:// path
3. Kept credentials out of the code before publishing

**Notebook:** [azure_project.ipynb](azure_project.ipynb)

**Tech:** Python, pandas, adlfs, Azure Data Lake Storage Gen2

## Project 4: Petrol Pump Data Pipeline (Raw → Clean → Analysis)

**Problem:** Petrol pump sales data (2000+ entries) had duplicates, missing values and impossible entries (negative / 500-liter fills).

**Steps:**
1. Generated 3 months of synthetic petrol pump data with Python
2. Stored raw data in Azure Data Lake (raw-data/petrol/raw)
3. Cleaned with pandas: removed duplicates, filtered invalid liters, filled missing payment/vehicle values with "Unknown", fixed date type
4. Added data quality checks (assert) for duplicates, invalid liters and nulls
5. Stored clean data in Azure Data Lake (raw-data/petrol/clean)
6. Answered business questions: best day, best month, cash vs online, bikes vs cars vs trucks

**Notebook:** [petrol_project.ipynb](https://github.com/mateen-kashif/azure-data-pipeline-project/blob/main/petrol_project.ipynb)

**Tech:** Python, pandas, numpy, Azure Data Lake Storage Gen2

> **Note:** Projects 1-4 used an Azure free subscription that has since expired, so the cloud storage is no longer live. The code, outputs and results are available in the notebooks.

## Next steps
- Learn Azure concepts through Microsoft Learn (DP-900)
- Practice PySpark on Databricks Free Edition
- Build a pipeline with Python and Airflow
- Load clean petrol data into a SQL database and build a Power BI dashboard
