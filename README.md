# Manufacturing Production & Quality Analytics

## End-to-End Data Engineering Project using Databricks

An end-to-end data engineering project that transforms manufacturing operational data into reliable, analytics-ready datasets. The solution integrates production, machine performance, quality inspection, and downtime data to support manufacturing analytics and business decision-making.

## Project Overview

Manufacturing companies collect large amounts of operational data from different factories, production lines, and machines. However, inconsistent records, duplicate entries, and missing values can make reporting unreliable.

This project addresses these challenges by building an automated data engineering pipeline using Databricks, following the Medallion Architecture.

The pipeline ingests raw CSV files, performs data cleansing and validation, generates analytical datasets, and delivers business insights through interactive AI/BI dashboards.

## Objectives

- Build an end-to-end manufacturing data engineering pipeline.
- Ingest and process four manufacturing CSV datasets.
- Implement data cleansing, standardization, and validation.
- Separate valid and rejected records with validation reasons.
- Develop Gold-layer analytical tables.
- Automate pipeline execution using Databricks Workflows.
- Build interactive dashboards for production, machine performance, quality, and downtime analysis.

## Technologies Used

- Databricks
- Python
- PySpark
- Delta Lake
- Lakeflow Spark Declarative Pipelines
- Auto Loader
- Databricks Workflows
- Databricks AI/BI Dashboards
- Medallion Architecture

## Data Sources

The project uses four CSV datasets:

| Dataset | Description |
|---|---|
| machines.csv | Machine and factory master data |
| production.csv | Production activities and output |
| quality_inspections.csv | Product inspection and defect records |
| machine_downtime.csv | Machine downtime events and reasons |

## Data Engineering Architecture

The pipeline follows the Medallion Architecture.

### Bronze Layer – Raw Data Ingestion

- Ingested four CSV files using Auto Loader.
- Preserved original source values.
- Added ingestion timestamps and source file metadata.
- Stored raw data in Delta streaming tables.

### Silver Layer – Data Cleansing & Validation

- Standardized text fields and converted data types.
- Validated identifiers, dates, quantities, and timestamps.
- Implemented duplicate detection and business rule validation.
- Created validated staging tables.
- Separated valid and rejected records with rejection reasons.

### Gold Layer – Manufacturing Analytics

Created four analytical tables:

- `gold_daily_production` – Daily production output, factory-wise production, and output versus ideal production.
- `gold_machine_performance` – Machine-level production, performance, and downtime metrics.
- `gold_quality_analysis` – Product quality, defective units, good units, and defect rates.
- `gold_downtime_analysis` – Downtime events, duration, reasons, and maintenance requirements.

## Pipeline Orchestration

Databricks Workflows orchestrates pipeline execution and supports post-pipeline validation.

The Lakeflow Spark Declarative Pipelines framework manages dependencies between Bronze, Silver, and Gold datasets.

## Dashboard & Business Insights

Developed a three-page Databricks AI/BI Dashboard.

**1. Production Overview**
- Total units produced and ideal production
- Daily production trends
- Factory-wise and product-wise production

**2. Machine Performance**
- Machine-wise production output
- Machine performance percentage
- Production line performance
- Machine-wise downtime

**3. Quality & Downtime Analysis**
- Total inspected, defective, and good units
- Defect rate analysis
- Defects by product and defect type
- Downtime by reason and machine

## Key Project Metrics

Based on the dashboard:

- Total Units Produced: 629.93K
- Total Ideal Units: 716.03K
- Output vs Ideal: 87.98%
- Total Production Runs: 1K
- Total Machines: 12
- Total Run Minutes: 431.93K
- Total Downtime Minutes: 18.1K
- Total Defective Units: 18.57K
- Total Good Units: 611.35K
- Defect Rate: 2.95%

## Key Learnings

- Building an end-to-end data engineering pipeline using Databricks.
- Implementing Medallion Architecture with Delta Lake.
- Working with PySpark for large-scale data transformations.
- Applying practical data quality and validation rules.
- Creating analytics-ready Gold datasets.
- Orchestrating pipeline execution using Databricks Workflows.
- Developing interactive manufacturing dashboards.

## Conclusion

This project demonstrates how manufacturing operational data can be transformed into reliable analytics-ready datasets through a structured data engineering pipeline. The resulting dashboards provide visibility into production output, machine performance, product quality, and downtime.
