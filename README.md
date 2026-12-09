# Salesforce to Databricks: Near Real-Time Lead Analytics

> Near real-time Salesforce to Databricks pipeline using API-based ingestion, incremental sync and Medallion architecture, with Unity Catalog governance and a Genie space for natural-language analytics.

![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-00ADD4)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?logo=apachespark&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

## 1. Problem Statement

A real estate developer relied on a Salesforce-to-reporting process with a 10-15 minute delay, which limited timely lead follow-up, allocation and conversion tracking. This proof of concept moves Lead data from Salesforce into Databricks with a target end-to-end latency of 5 minutes or less, and gives business users governed, curated datasets they can query in plain English.

## 2. Architecture

```mermaid
flowchart LR
    A[Salesforce<br/>Lead object] -->|Secure API| B[Ingestion<br/>historical + incremental]
    B --> C[(Bronze<br/>raw)]
    C -->|cleanse, dedupe| D[(Silver<br/>validated)]
    D -->|business rules| E[(Gold<br/>lead analytics)]
    E --> F[Genie Space]
    E --> G[Dashboards]
    H[Unity Catalog<br/>governance] -.- C
    H -.- D
    H -.- E
```

Add your own diagram image here if you prefer: `architecture/architecture-diagram.png`

## 3. Tech Stack

| Area | Tools |
|---|---|
| Platform | Databricks, Delta Lake |
| Governance | Unity Catalog |
| Languages | Python, PySpark, SQL |
| Source | Salesforce APIs (Lead object) |
| AI/BI | Genie Space |

## 4. Approach

**Ingestion**
- Secure API-based extraction from Salesforce
- One-time historical load, followed by incremental synchronization

**Bronze**
- Raw Lead records stored as received, with ingestion metadata

**Silver**
- Cleansing and standardization
- Deduplication
- Data quality validation

**Gold**
- Business rules applied
- Curated datasets for lead management, allocation and conversion analytics

**Governance and consumption**
- Unity Catalog for access control and lineage
- Genie space for natural-language querying

## 5. Results

| Metric | Target / Baseline | Outcome |
|---|---|---|
| End-to-end latency | Target ≤ 5 min (baseline 10-15 min) | _Add measured value_ |
| Data accuracy (Salesforce vs Databricks) | ≥ 99% | _Add measured value_ |

## 6. How to Run

1. Clone the repo: `git clone https://github.com/prithiba-A/salesforce-databricks-near-realtime.git`
2. Import the `notebooks/` folder into your Databricks workspace.
3. Create a catalog and schemas in Unity Catalog (`bronze`, `silver`, `gold`).
4. Load the synthetic Lead data from `data/sample/` (or run the data generator notebook).
5. Run notebooks in order:
   - `01_bronze_ingestion`
   - `02_silver_transformations`
   - `03_gold_kpis`
6. Create the Genie space using `genie/space_instructions.md`.

## 7. Screenshots

| Pipeline run | Gold tables | Genie answer |
|---|---|---|
| ![pipeline](docs/screenshots/pipeline.png) | ![gold](docs/screenshots/gold.png) | ![genie](docs/screenshots/genie.png) |

## Repo Structure

```
├── architecture/
├── notebooks/
├── sql/
├── genie/
├── data/sample/      # synthetic data only
├── tests/
├── docs/screenshots/
└── requirements.txt
```

## Disclaimer

This project is a synthetic-data recreation of a proof of concept. No client data, names or proprietary logic are included.
