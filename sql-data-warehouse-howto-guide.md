# How to Build a SQL Data Warehouse From Scratch
### A step-by-step guide based on "SQL Data Warehouse from Scratch" (Data with Baraa)

Source video: https://www.youtube.com/watch?v=9GVqKuTVANE
Official repo (reference if you get stuck): https://github.com/DataWithBaraa/sql-data-warehouse-project

This project builds a SQL Server data warehouse using **Medallion Architecture** (Bronze → Silver → Gold), ingesting CRM + ERP CSV exports, cleaning them, and modeling them into a star schema for analytics.

---

## Step 0: Understand the Concepts First

Before touching SQL, get clear on three ideas (video: 02:50–20:29):

- **Data Warehouse** — a central repository that consolidates data from multiple source systems for reporting and analytics (as opposed to operational databases used for day-to-day transactions).
- **ETL (Extract, Transform, Load)** — the process of pulling data out of source systems, cleaning/reshaping it, and loading it into the warehouse.
- **Medallion Architecture** — a 3-layer pattern for organizing the warehouse:
  - **Bronze** = raw data, untouched, loaded as-is from source files
  - **Silver** = cleaned, standardized, deduplicated, business-rule-applied data
  - **Gold** = business-ready data modeled into a star schema (facts + dimensions) for BI tools

---

## Step 1: Gather Your Tools and Materials

1. Install **SQL Server Express** (free) — https://www.microsoft.com/en-us/sql-server/sql-server-downloads
2. Install **SQL Server Management Studio (SSMS)** — GUI for running queries and managing the DB
3. Create a **GitHub** account/repo to version-control your scripts
4. Install or sign up for **draw.io** — for architecture/data flow diagrams
5. Get a **Notion** account and grab the free project template (used to plan/track the project like a real sprint)
6. Download the **sample datasets** (CRM + ERP CSV files) from the official repo's `datasets/` folder

---

## Step 2: Plan the Project Like a Real Data Engineer

(video: 23:14–34:10)

1. Set up a Notion board with phases: Requirements → Design → Build Bronze → Build Silver → Build Gold → Document
2. Write a short **requirements doc** answering:
   - What are the data sources? (here: CRM system + ERP system, delivered as CSVs)
   - What's the scope? (latest snapshot only — no historical tracking needed)
   - What quality issues need resolving before analysis?
   - Who are the end users / what questions should the warehouse answer? (customer behavior, product performance, sales trends)

---

## Step 3: Design the Architecture

(video: 34:10–56:00)

1. Decide on the **Bronze/Silver/Gold** approach (vs. a single flat staging table) — layering gives you traceability and easier debugging.
2. Sketch the architecture in draw.io: source systems → Bronze tables → Silver tables → Gold star schema → BI/reporting tools.
3. Decide the **loading strategy** for each layer:
   - Bronze: full load, truncate-and-insert from CSV (since historization isn't required)
   - Silver: full load with transformation logic
   - Gold: views (not physical tables) modeled as a star schema

---

## Step 4: Initialize the Project

(video: 56:00–01:13:14)

1. **Define naming conventions** up front (e.g., `bronze.crm_cust_info`, `silver.crm_cust_info`, `gold.dim_customers`, `gold.fact_sales`) — write this down in a `naming-conventions.md` file so it stays consistent.
2. **Set up your Git repo** locally and remotely; create folders: `datasets/`, `docs/`, `scripts/bronze/`, `scripts/silver/`, `scripts/gold/`, `tests/`.
3. **Create the database and three schemas** in SQL Server:
   ```sql
   CREATE DATABASE DataWarehouse;
   USE DataWarehouse;
   CREATE SCHEMA bronze;
   CREATE SCHEMA silver;
   CREATE SCHEMA gold;
   ```
4. Commit this initial structure to Git.

---

## Step 5: Build the Bronze Layer (Raw Ingestion)

(video: 01:13:14–01:50:31)

1. **Analyze the source systems** — open each CRM/ERP CSV and note column names, data types, and obvious quality issues.
2. **Write DDL scripts** to create one Bronze table per source file, mirroring the source structure as closely as possible (no cleaning yet).
3. **Write load scripts** using `BULK INSERT` to load each CSV into its Bronze table.
4. **Wrap loading logic in a stored procedure** (e.g., `bronze.load_bronze`) that:
   - Truncates each Bronze table
   - Bulk-inserts fresh data from the CSVs
   - Prints row counts / load durations for basic logging
5. **Document the data flow** for this layer in a `data_flow.drawio` diagram (source file → Bronze table).

---

## Step 6: Build the Silver Layer (Clean & Standardize)

(video: 01:50:31–03:28:09) — this is the largest, most detail-heavy part of the project.

1. **Explore the Bronze data**: run `SELECT DISTINCT`, check for NULLs, duplicates, inconsistent casing, trailing spaces, and invalid dates.
2. **Create Silver DDLs** — same tables as Bronze, but with corrected data types and added audit columns (e.g., `dwh_create_date`).
3. **Clean and load each table** one at a time, applying rules such as:
   - **`crm_cust_info`** — dedupe by keeping the most recent record per customer, standardize gender/marital status codes, trim whitespace
   - **`crm_prd_info`** — split combined product key fields, derive start/end dates for product history, standardize category codes
   - **`crm_sales_details`** — convert text/integer date fields to proper `DATE` types, recalculate sales = quantity × price where the source value is wrong or missing
   - **`erp_cust_az12`** — fix birthdate values that are in the future, standardize gender values (e.g., "M"/"F"/"Male"/"Female" → one convention)
   - **`erp_loc_a101`** — standardize country codes/names (e.g., "DE" → "Germany", "US"/"USA" → "United States")
   - **`erp_px_cat_g1v2`** — basic cleansing and validation of category/subcategory text fields
4. **Wrap all transformations in a stored procedure** (`silver.load_silver`) that truncates and reloads each Silver table from Bronze with the cleaning rules applied.
5. **Document the data flow** for Silver (Bronze table → transformation → Silver table).

> Tip: Build and test the cleaning logic for one table at a time directly in SSMS before folding it into the stored procedure — it's much easier to debug a `SELECT` than a failing procedure.

---

## Step 7: Build the Gold Layer (Star Schema for Analytics)

(video: 03:28:09–04:21:45)

1. **Learn the modeling concepts first**:
   - **Star schema** — one central fact table surrounded by dimension tables (simpler, denormalized, faster for BI queries) vs. **Snowflake schema** (dimensions further normalized into sub-tables)
   - **Dimensions** — descriptive attributes (who, what, where) e.g., customers, products
   - **Facts** — measurable business events (what happened, how much) e.g., sales transactions
2. **Identify your business objects**: from the cleaned Silver data, decide what the Gold layer needs to answer — customer behavior, product performance, sales trends.
3. **Create `gold.dim_customers`** — combine CRM customer info with ERP demographic/location data into one clean, deduplicated dimension with a surrogate key.
4. **Create `gold.dim_products`** — combine CRM product info with ERP category data, filtering to current/active products, with a surrogate key.
5. **Create `gold.fact_sales`** — join `silver.crm_sales_details` to the new dimension surrogate keys (not the raw source keys) so the fact table links cleanly to `dim_customers` and `dim_products`.
6. Implement these as **SQL views** (not physical tables) so the Gold layer always reflects the latest Silver data without a separate load step.
7. **Build the full star schema diagram** in draw.io showing `fact_sales` in the center connected to `dim_customers` and `dim_products`.

---

## Step 8: Document and Wrap Up

(video: 04:13:58–04:21:45)

1. **Data catalog** — write a `data_catalog.md` describing every Gold table/view, its columns, data types, and business meaning (this is what you hand to analysts/stakeholders).
2. **Final data flow diagram** — one diagram showing the full pipeline: source CSVs → Bronze → Silver → Gold star schema.
3. **Push everything to GitHub** with a clear README, so the project is portfolio-ready.
4. (Optional next step, per the creator's follow-on courses) Run **exploratory and advanced SQL analysis** against the Gold layer to produce the actual business insights — that's covered in his separate "SQL Data Analytics" project/course.

---

## Quick Reference: Folder Structure to Replicate

```
data-warehouse-project/
├── datasets/                    # raw CRM + ERP CSVs
├── docs/
│   ├── naming-conventions.md
│   ├── data_catalog.md
│   ├── data_architecture.drawio
│   ├── data_flow.drawio
│   └── data_models.drawio       # star schema diagram
├── scripts/
│   ├── bronze/                  # DDL + load stored procedure
│   ├── silver/                  # DDL + cleaning/load stored procedure
│   └── gold/                    # view definitions for dims + fact
├── tests/                       # data quality checks
└── README.md
```

---

## If You Get Stuck

The creator (Baraa Khatib Salkini) publishes the finished version of this exact project on GitHub — use it as a reference, not a copy-paste source, so you actually retain the skills:
👉 https://github.com/DataWithBaraa/sql-data-warehouse-project
