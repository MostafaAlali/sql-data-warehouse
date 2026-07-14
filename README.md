# Enterprise Data Warehouse — Medallion Architecture

A production-style SQL data warehouse built using the **medallion architecture** (Bronze → Silver → Gold), designed to turn raw, messy data from multiple source systems into clean, trusted, business-ready information.

---

## 📌 Business Problem

Before this project, data from source systems like **CRM** and **ERP** existed in silos — inconsistent formats, duplicate records, missing values, and no shared structure. This created real business costs:

- Analysts spent hours manually cleaning data before they could even start analysis
- Reports built on different "versions" of the same data led to conflicting numbers
- No one could trace where a number in a report actually came from
- Adding a new data source meant starting from scratch every time

In short: **the business couldn't fully trust its own data.**

---

## 🎯 Solution

This project builds a fully automated ETL pipeline and data warehouse using a **layered (medallion) architecture**, so raw data is progressively refined into reliable, analytics-ready datasets — with quality checks and documentation at every step.

---

## 🏗️ Architecture

```
 Source Systems              Bronze Layer            Silver Layer             Gold Layer
┌───────────────┐      ┌───────────────────┐   ┌────────────────────┐   ┌──────────────────┐
│      CRM      │ ───▶ │   Raw ingestion    │──▶│  Cleaned & validated │──▶│  Business-ready   │
│      ERP      │      │  (as-is, no logic) │   │  (dedup, standardize)│   │  analytics tables │
└───────────────┘      └───────────────────┘   └────────────────────┘   └──────────────────┘
                              Full Load             Data Cleansing            Business Logic
                          Schema Validation         Quality Checks            Aggregations
                                                    Data Enrichment          Data Integration
```

- **Bronze Layer** — Raw data landed exactly as received from source systems. No transformations. Full load via stored procedures with error handling and execution logging.
- **Silver Layer** — Data cleansed and standardized: duplicates removed, invalid/missing values handled, data types corrected, columns enriched and normalized. Includes automated quality checks (nulls, duplicates, invalid ranges, unwanted whitespace).
- **Gold Layer** — Business logic and aggregations applied, producing the final analytics-ready model for reporting and decision-making.

Every layer includes **data lineage diagrams** and **data integration diagrams**, so anyone on the team can understand how data flows through the system without digging through code.

---

## ⚙️ Key Features

- ✅ **Automated ETL pipelines** with stored procedures for Bronze and Silver layers
- ✅ **Error handling & execution logging** — every load prints duration, catches errors, and reports failure reasons
- ✅ **Data quality framework** — reusable SQL checks for nulls, duplicates, invalid dates, and inconsistent formatting
- ✅ **Data lineage & integration diagrams** — full visual documentation of source-to-target flow
- ✅ **Naming conventions & coding standards** applied consistently across all layers
- ✅ **Version-controlled** — all DDL scripts, stored procedures, and quality checks committed to Git

---

## 📈 Business Impact

| Before | After |
|---|---|
| Manual, inconsistent data cleaning | Automated, repeatable data cleansing pipeline |
| No visibility into data quality | Automated quality checks at every layer |
| No documentation of data flow | Full data lineage & integration diagrams |
| Slow onboarding for new team members | Clear, documented, self-explanatory architecture |
| High risk of reporting errors | Reliable, auditable, trusted data for decision-making |

---

## 🛠️ Tech Stack

- SQL Server (T-SQL)
- Stored Procedures for ETL orchestration
- Draw.io / diagramming tools for data flow & integration diagrams
- Git for version control

---

## 📂 Project Structure

```
scripts/
├── bronze/
│   ├── ddl_bronze.sql
│   └── proc_load_bronze.sql
├── silver/
│   ├── ddl_silver.sql
│   └── proc_load_silver.sql
└── gold/
    └── ddl_gold.sql

tests/
└── quality_checks_silver.sql

docs/
├── data_flow_diagram.png
└── data_integration_diagram.png
```

---

## 🚀 Why This Project Matters

This isn't just a script that moves data from A to B — it's a demonstration of how to **engineer a data platform the way a real production team would**: analyze before building, validate at every stage, document everything, and keep quality front and center. The result is a data warehouse the business can actually trust.
