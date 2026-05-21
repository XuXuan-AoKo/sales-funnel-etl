# Lead Intelligence Engine (sales-funnel-etl)

`Lead Intelligence Engine` is an open-source, lightweight data pipeline framework tailored for modern sales operations. It ingests raw, unverified lead data from multiple sources (web forms, event logs, third-party CSVs), then cleans, enriches, and structures the data for downstream CRM syncing and BI analytics.

This project simulates a production-grade data solution for scaling B2B/B2C sales organizations.

## 🚀 Key Features

*   **Multi-Source Ingestion:** Supports batch loading from CSV/JSON dumps and streaming mock behavioral events via lightweight REST APIs.
*   **Data Deduplication & Cleaning:** Advanced rule-based matching to merge duplicate leads based on email domains, phone formats, and corporate hierarchy.
*   **Firmographic Enrichment:** Automatically appends company size, industry category, and geographic data based on the lead's email domain.
*   **Funnel Metrics Calculation:** Computes core sales KPIs such as *Lead-to-Opportunity Velocity*, *Cohort Conversion Rates*, and *MQL (Marketing Qualified Lead) thresholds*.

## 🏗️ Architecture & Tech Stack

This repository showcases data engineering best practices using:
- **Language:** Python 3.10+
- **Data Processing:** Pandas / Polars (for high-performance in-memory transformations)
- **Database / Storage:** SQLite / PostgreSQL (Structured data warehouse)
- **Validation:** Pydantic (Strict schema enforcement for incoming payloads)

## 📁 Repository Structure

```text
├── data/                  # Mock datasets (raw, processing, silver/gold tiers)
├── src/
│   ├── ingestion/         # Scripts to load raw webhook/CSV data
│   ├── transformations/   # Cleaning, deduplication, and aggregation logic
│   └── utils/             # Database connectors and schema definitions
├── tests/                 # Unit tests for transformation functions
├── config.yaml            # Pipeline thresholds and business logic rules
└── requirements.txt
