# Azure AdventureWorks Data Pipeline

End-to-end data engineering pipeline built on Microsoft Azure using the **Medallion Architecture (Bronze → Silver → Gold)** to ingest raw AdventureWorks CSV files, transform them with PySpark, serve them through Synapse Serverless SQL, and visualize them in Power BI.

## Architecture

![Azure Data Engineering Architecture](screenshots/arch.png)

## Pipeline Workflow

1. **Bronze Layer (Raw):** Azure Data Factory ingests raw AdventureWorks CSV files (sales, customer, and territory data) and lands them unchanged in Azure Data Lake Storage Gen2.
2. **Silver Layer (Cleaned):** Azure Databricks (PySpark) reads wildcard CSVs (`AdventureWorks_Sales*`), cleans data, casts schemas, removes duplicates, and writes optimized **Parquet** files to the `silver` container.
3. **Gold Layer (Serving):** Azure Synapse Serverless SQL queries Silver Parquet files via `OPENROWSET` views (`gold.sales`) and materializes external tables (`gold.extsales`) using **CETAS**, backed by the `source_gold` external data source (`https://<account>.dfs.core.windows.net/gold`).
4. **Reporting (BI):** Power BI Desktop connects directly to the Synapse Serverless SQL endpoint to surface sales KPIs, yearly trends, and order breakdowns.

## Tech Stack

* **Ingestion:** Azure Data Factory (ADF)
* **Storage:** Azure Data Lake Storage Gen2 (ADLS Gen2)
* **Transformation:** Azure Databricks & PySpark
* **Serving & Warehousing:** Azure Synapse Analytics (Serverless SQL, `OPENROWSET`, CETAS)
* **Visualization:** Power BI Desktop

## Key Implementation Details

* **ADLS Gen2 Connectivity Fix:** Resolved a Synapse `Bad or inaccessible location` error during CETAS execution by recreating `source_gold` with the `https://<account>.dfs.core.windows.net/gold` endpoint instead of `.blob.`, paired with database-scoped credentials.
* **Storage Optimization:** Converted raw CSV files in Bronze to columnar **Parquet** format in Silver and Gold for faster querying and reduced scan overhead.
* **Analytics-Ready Serving:** Exposed `gold.extsales` directly to Power BI Desktop to decouple reporting from raw ingestion storage.

## Screenshots

### ADF Pipeline
![ADF Pipeline Creation](screenshots/Screenshot 2026-12-23 110652.png)
![ADF Pipeline Creation inside](screenshots/adf2.png)
![ADF Pipeline execution ](screenshots/adf3.png)

### Pipeline Execution
![Pipeline Execution](screenshots/pipeline-execution.png)

### ADLS Gen2 Storage
![ADLS Gen2 Storage](screenshots/adl1.png)

### Bronze Layer
![Bronze Layer](screenshots/adlbronze.png)

### Silver Layer
![Silver Layer Transformations with Databricks](screenshots/silver_layer.png)
![Silver Layer](screenshots/adlsilver.png)
### Gold Layer
![Gold Layer](screenshots/gold.png)
![Gold Layer SQL SCRIPTS](screenshots/synapse1.png)
### Power BI Dashboard
![Power BI Dashboard](screenshots/BI_dashboard.png)

## Future Enhancements

* Add automated data quality checks between Bronze and Silver.
* Replace full loads with incremental ingestion.
* Configure ADF pipeline alerting, error handling, and CI/CD for notebooks and SQL scripts.
