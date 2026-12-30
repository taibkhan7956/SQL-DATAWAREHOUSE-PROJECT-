# SQL Data Warehouse & Analytics Project

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Data Engineering](https://img.shields.io/badge/Data_Engineering-ETL_Pipeline-blue?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)

Building a modern data warehouse with **PostgreSQL**, including ETL processes, data modeling, and analytics. This repository organizes raw source data into clean, analytics-ready layers for business intelligence and reporting.

---

## 🏗️ Architecture (Medallion Approach)

1. **Bronze Layer (Raw):** Stores raw CSV extracts ingested from source systems without modifying original values.
2. **Silver Layer (Cleaned):** Applies cleansing, standardization, type casting, deduplication, and validation rules.
3. **Gold Layer (Curated):** Exposes business-ready views and tables structured around a **Star Schema** (dimensions and facts) for reporting.

---

## 📁 Repository Structure

```text
SQL-DATAWAREHOUSE-PROJECT-/
├── Datasets/     # Raw source CSV files (CRM & ERP extracts)
├── docs/         # Architecture notes, data catalog & diagrams
├── scripts/      # SQL scripts for schema setup, ETL & modeling
├── tests/        # Data quality & reconciliation SQL checks
├── LICENSE       # MIT License
└── README.md     # Project documentation
