# SQL Data Warehouse:(SQL Server)

This project is a **SQL Server data warehouse** that brings together **CRM + ERP** source files into a clean **Bronze → Silver → Gold** architecture.  
It loads raw CSVs into **Bronze**, applies standardization + cleansing into **Silver**, and exposes an analytics-ready **Star Schema** in **Gold** via views (dimensions + fact).

---

## Features

- **Bronze → Silver → Gold Flow**
  - **Bronze:** raw ingest from CSV (minimal/no transformation)
  - **Silver:** cleaned + standardized tables (type casting, trimming, mapping codes)
  - **Gold:** business-ready **Star Schema** (views)

- **Automated Loads (Stored Procedures)**
  - `EXEC bronze.load_bronze;` loads all source CSVs into Bronze
  - `EXEC silver.load_silver;` transforms Bronze → Silver with repeatable logic

- **Gold Star Schema (Views)**
  - `gold.dim_customers`
  - `gold.dim_products`
  - `gold.fact_sales`

- **Data Quality Checks**
  - Post-load validation scripts for Silver & Gold in `tests/`

---

## Repository Structure

- `datasets/`
  - `source_crm/` → `cust_info.csv`, `prd_info.csv`, `sales_details.csv`
  - `source_erp/` → `CUST_AZ12.csv`, `LOC_A101.csv`, `PX_CAT_G1V2.csv`
- `scripts/`
  - `init_database.sql`
  - `bronze/ddl_bronze.sql`, `bronze/proc_load_bronze.sql`
  - `silver/ddl_silver.sql`, `silver/proc_load_silver.sql`
  - `gold/ddl_gold.sql`
- `tests/`
  - `quality_checks_silver.sql`
  - `quality_checks_gold.sql`

---

## Prerequisites

- **Microsoft SQL Server** (Developer/Express is fine for learning)
- **SSMS** (SQL Server Management Studio)
- **CSV files downloaded locally**
  - By default, the procedure expects files under:

  `C:\sql\dwh_project\datasets\`

  If your files are elsewhere, update the file paths inside:
  - `scripts/bronze/proc_load_bronze.sql`

> Note: Windows file paths are used in the stored procedure.
---

## Installation / Setup

### 1) Place the datasets in the expected folder
Copy the `datasets/` folder to:

`C:\sql\dwh_project\datasets\`

So the structure looks like:

- `C:\sql\dwh_project\datasets\source_crm\cust_info.csv`
- `C:\sql\dwh_project\datasets\source_crm\prd_info.csv`
- `C:\sql\dwh_project\datasets\source_crm\sales_details.csv`
- `C:\sql\dwh_project\datasets\source_erp\loc_a101.csv`
- `C:\sql\dwh_project\datasets\source_erp\cust_az12.csv`
- `C:\sql\dwh_project\datasets\source_erp\px_cat_g1v2.csv`

> Your repo ships ERP files with uppercase names (e.g., `LOC_A101.csv`).  
> The procedure references lowercase filenames (e.g., `loc_a101.csv`).  
> Windows this usually works fine in these differences

### 2) Create the Database + Schemas
Run:

- `scripts/init_database.sql`

This creates (and recreates) a database named **DataWarehouse** and the schemas:
- `bronze`
- `silver`
- `gold`

This script drops and recreates the database if it already exists.

---

## The Pipeline 

### Step 1 — Create Bronze tables
Run:

- `scripts/bronze/ddl_bronze.sql`

Creates Bronze raw tables:
- `bronze.crm_cust_info`
- `bronze.crm_prd_info`
- `bronze.crm_sales_details`
- `bronze.erp_loc_a101`
- `bronze.erp_cust_az12`
- `bronze.erp_px_cat_g1v2`

### Step 2 — Load Bronze from CSV (Source → Bronze)
Run:

- `scripts/bronze/proc_load_bronze.sql`

Then execute:

```sql
EXEC bronze.load_bronze;
```
This procedure:
- truncates Bronze tables
- bulk loads CSV files into Bronze using `BULK INSERT`

---

### Step 3 — Create Silver tables

Run:
- `scripts/silver/ddl_silver.sql`

Creates the same table set in Silver:
- `silver.crm_cust_info`
- `silver.crm_prd_info`
- `silver.crm_sales_details`
- `silver.erp_loc_a101`
- `silver.erp_cust_az12`
- `silver.erp_px_cat_g1v2`


### Step 4 — Transform + Load Silver (Bronze → Silver)

Run:
- `scripts/silver/proc_load_silver.sql`

Then execute:

```sql
EXEC silver.load_silver;
```

This procedure:
- truncates Silver tables
- inserts cleansed/standardized data from Bronze into Silver


### Step 5 — Create Gold Views (Star Schema)

Run:
- `scripts/gold/ddl_gold.sql`

Creates analytics-ready views:
- `gold.dim_customers`
  - joins CRM customer info with ERP customer + location for enrichment
  - provides surrogate `customer_key`
- `gold.dim_products`
  - enriches product info with category lookups and normalizes product attributes
  - provides surrogate `product_key`
- `gold.fact_sales`
  - combines sales details with customer/product keys for reporting

---

## Data Quality Checks

After loading Silver & Gold, run:
- `tests/quality_checks_silver.sql`
- `tests/quality_checks_gold.sql`

These include checks like:
- null/duplicate keys
- unwanted spaces
- standardization consistency
- invalid date ranges
- relationship consistency between related fields

---

## Notes / Tips

- If `BULK INSERT` fails, the most common causes are:
  - file path mismatch
  - SQL Server service account permissions to read the folder
  - server configuration restrictions on bulk operations

---

Happy building 🙂
