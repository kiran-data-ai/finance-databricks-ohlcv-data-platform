# Finance – Databricks OHLCV Data Platform

An end-to-end financial market data platform built entirely within the **Databricks ecosystem**, using Databricks Free Edition. The project explores how Databricks can support the complete data lifecycle, from large-scale financial data ingestion and transformation to business intelligence, advanced analytics and AI-driven insights.

The platform uses Apache Spark, PySpark, Spark SQL, Delta Lake and native Databricks capabilities to process historical equity market data through a Medallion Lakehouse architecture.

---

## Project Overview

This project focuses on engineering and analysing large-scale financial market data, specifically 5-minute OHLCV (Open, High, Low, Close and Volume) equity trading records.

The objective is to build an integrated financial data platform that demonstrates the capabilities of Databricks across multiple areas:

- **Data Engineering:** Scalable ingestion, transformation and processing using Apache Spark and PySpark.
- **Lakehouse Architecture:** Bronze, Silver and Gold data layers using Delta Lake.
- **Data Quality:** Validation, deduplication, exception handling and data reconciliation.
- **Data Modelling:** Financial fact and dimension tables for analytical workloads.
- **Business Intelligence:** Interactive dashboards, reporting and visualisation.
- **Advanced Analytics:** Historical price analysis, trading volume patterns and market insights.
- **AI:** Exploration of Databricks AI capabilities for intelligent data analysis and natural-language interaction.

The intention is to demonstrate how a unified Databricks platform can support the journey from raw financial data to business-ready insights, without relying on separate data engineering, warehouse or analytics platforms.

## Technology Stack

| Area | Technologies |
|---|---|
| Data Platform | Databricks Free Edition |
| Data Processing | Apache Spark, PySpark |
| Data Querying | Spark SQL |
| Data Storage | Delta Lake |
| Data Architecture | Medallion Lakehouse (Bronze, Silver, Gold) |
| Data Ingestion | Spark DataFrame API, Auto Loader |
| Data Modelling | PySpark, Spark SQL, Delta tables |
| Data Quality | PySpark validation and automated checks |
| Orchestration | Databricks Workflows, where supported |
| Data Governance | Unity Catalog |
| Business Intelligence | Databricks SQL, dashboards |
| AI and Analytics | Native Databricks AI capabilities, where available |

**Platform approach:** Databricks is the central development and execution environment. Data ingestion, processing, storage, transformation, analytics and visualisation are implemented using Databricks capabilities.

The project does not depend on Snowflake, an external Spark cluster, Kafka, Airflow or a separate ETL platform.

## Source Dataset

The project uses the [Equities 5-Minute Stock Prices dataset](https://huggingface.co/datasets/fabhaus/equities_5m_stockprices) from Hugging Face.

The dataset contains historical equity market data across thousands of stock tickers, with 5-minute trading intervals.

| Dataset characteristic | Details |
|---|---|
| Data domain | Financial markets / Equities |
| Data type | OHLCV market data |
| Source format | JSONL |
| Trading interval | 5 minutes |
| Historical coverage | January 2024 – March 2026 |
| Approximate number of tickers | 13,300 |
| Approximate record count | 278.7 million |
| Approximate dataset size | 7 GB |

The primary focus is price and trading-volume data, rather than company fundamentals.

The dataset provides a realistic foundation for demonstrating large-scale data ingestion, Spark transformations, incremental processing and financial analytics.

---

## Architecture

The platform follows the Medallion Lakehouse Architecture, progressing from raw source data to cleansed, validated and business-ready analytical datasets.

### High-Level Architecture

```text
          EQUITY MARKET DATA
          5-Minute OHLCV JSONL
                   |
                   v
       DATABRICKS FREE EDITION
                   |
          UNITY CATALOG VOLUMES
                   |
                   v
          BRONZE LAYER
          Raw Data Ingestion
          Delta Tables
                   |
                   v
          SILVER LAYER
          Cleansing & Validation
          Deduplication
          Data Modelling
          Delta MERGE
                   |
                   v
           GOLD LAYER
          Business Aggregations
          Financial Analytics
          Analytical Data Products
                   |
          +--------+--------+
          |        |        |
          v        v        v
         BI       AI     ANALYTICS
      Dashboards  AI     Market Insights
      Reporting   Use    Price & Volume
                  Cases  Analysis
          |        |        |
          +--------+--------+
                   |
                   v
           FINANCIAL INSIGHTS
```

## Medallion Data Architecture

### 1. Bronze – Raw Data Ingestion

**Target table:** `bronze.raw_equities_5m`

The Bronze layer captures the original source data with minimal transformation.

Key implementation areas:

- Ingest JSONL files using PySpark.
- Define and enforce source schemas.
- Capture ingestion timestamps.
- Track source file information.
- Handle malformed and corrupt records.
- Store ingested data in Delta format.
- Support repeatable and incremental ingestion.

Example metadata columns:

- `_ingested_at`
- `_source_file`
- `_corrupt_record`

### 2. Silver – Cleansed and Validated Data

The Silver layer transforms raw market data into structured, validated and reliable datasets.

**Planned tables:**

| Table | Purpose |
|---|---|
| `silver.fact_intraday_bars` | Cleansed 5-minute equity trading records |
| `silver.dim_company_fundamentals` | Company reference and fundamental information |
| `silver.dim_macro_indicators` | Macroeconomic reference data |
| `silver.quarantine_bars` | Invalid and rejected trading records |

Key processing activities:

- Data type standardisation.
- Missing and invalid value handling.
- OHLC business-rule validation.
- Duplicate identification and removal.
- Timestamp and trading-date standardisation.
- Data quality rules and exception handling.
- Incremental processing and late-arriving data management.
- Delta Lake MERGE operations.
- Historical data management.

### 3. Gold – Business-Ready Data Products

The Gold layer provides aggregated and analytical datasets designed for reporting, financial analysis and downstream consumption.

**Planned tables:**

| Table | Purpose |
|---|---|
| `gold.daily_equity_summary` | Daily price and trading-volume summaries |
| `gold.intraday_volume_anomalies` | Identification of unusual intraday trading-volume patterns |

Example analytical metrics:

- Daily opening and closing prices.
- Daily high and low prices.
- Daily trading volume.
- Price changes and percentage movements.
- Intraday volume comparisons.
- Unusual trading-volume identification.
- Historical ticker-level performance.

---

## Databricks Platform Capabilities

Beyond traditional data engineering, the project aims to explore the wider Databricks ecosystem.

### Data Engineering

- Apache Spark and PySpark transformations.
- Spark DataFrame operations and Spark SQL.
- Batch and incremental data ingestion.
- Auto Loader and checkpoint management.
- Delta Lake transactions and MERGE.
- Medallion architecture implementation.
- Data quality and reconciliation.
- Spark performance optimisation.
- Pipeline orchestration and monitoring.

### Business Intelligence (BI)

Using Databricks SQL and its dashboard capabilities:

- Financial market data dashboards.
- Daily equity performance reporting.
- Trading volume analysis.
- Intraday market activity.
- Ticker-level comparisons.
- Historical price and volume trends.

### Advanced Analytics

Using Spark and analytical datasets:

- Historical price movement analysis.
- Daily and intraday trading patterns.
- Moving averages and rolling calculations.
- Trading volume trends.
- Volume anomaly detection.
- Statistical analysis across equity tickers.

### Artificial Intelligence (AI)

Explore relevant native Databricks AI capabilities as the project develops:

- AI-assisted data exploration.
- Natural-language interaction with analytical datasets.
- Intelligent financial data querying.
- AI-assisted interpretation of analytical results.
- Exploration of machine learning and predictive analytics capabilities.

AI capabilities will be explored using the features and compute resources available in Databricks Free Edition.

---

## Key Data Engineering Concepts

The project aims to demonstrate practical implementation of the following concepts:

| Category | Concepts |
|---|---|
| Ingestion | JSONL, batch ingestion, incremental ingestion, Auto Loader |
| Processing | PySpark, DataFrames, Spark SQL, window functions |
| Architecture | Medallion architecture, Lakehouse |
| Storage | Delta Lake, ACID transactions |
| Data Management | MERGE, deduplication, incremental updates |
| Data Quality | Validation, quarantine, reconciliation |
| Modelling | Fact tables, dimension tables, analytical modelling |
| Performance | Partitioning strategies, liquid clustering, OPTIMIZE |
| Orchestration | Databricks Workflows, task dependencies |
| Governance | Unity Catalog, access control |
| BI | Databricks SQL, dashboards |
| Analytics | Financial metrics, price and volume analysis |
| AI | Databricks AI capabilities and intelligent data exploration |

---

## Repository Structure

The repository will evolve as the implementation progresses.

```text
finance-databricks-ohlcv-data-platform/
│
├── README.md
│
├── notebooks/
│   │
│   ├── 01_source_data_exploration.py
│   ├── 02_bronze_data_ingestion.py
│   ├── 03_silver_data_transformation.py
│   ├── 04_data_quality_validation.py
│   ├── 05_silver_data_modelling.py
│   ├── 06_gold_analytical_aggregations.py
│   └── 07_incremental_processing.py
│
├── schemas/
│   └── ohlcv_schema.py
│
├── documentation/
│   ├── architecture.md
│   ├── data_dictionary.md
│   └── data_quality_rules.md
│
├── dashboards/
│
├── ai-analytics/
│
└── screenshots/
```

## Development Environment

This project is developed using **Databricks Free Edition**.

The free environment provides an opportunity to explore and implement Databricks capabilities without requiring a separate paid cloud infrastructure setup.

The implementation will use the compute, storage, functionality and resource limits available within Free Edition. Certain advanced or resource-intensive capabilities may require adaptation or may not be available in this environment.

All core data engineering development will use native Databricks and Spark capabilities.

## Project Status

**Status: In Progress**

The project will be developed incrementally, starting with source data exploration and Bronze ingestion, followed by Silver transformations, Gold analytical datasets, BI dashboards and AI-related capabilities.

Implementation details, architecture diagrams, notebooks and screenshots will be added as the project develops.

## Project Objectives

The overall objective is to demonstrate practical knowledge of the Databricks ecosystem by building a financial market data platform that combines:

1. Large-scale data engineering.
2. Apache Spark and PySpark processing.
3. Delta Lake and Medallion architecture.
4. Data quality and data modelling.
5. Business intelligence and reporting.
6. Advanced financial analytics.
7. AI-assisted data exploration.

The project is intended as a Data Engineering and Databricks portfolio demonstration, not a production trading system or investment recommendation platform.
