# 💳 Real-Time Financial Fraud Detection Pipeline

> **Status:** 🚧 Codebase being rebuilt — original lost in laptop failure. Architecture, design, and results documented below.

A scalable, cloud-native data pipeline for detecting fraudulent financial transactions in near real-time. Built with **Python · Polars · Apache Airflow · AWS S3 · AWS Athena**.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat&logo=polars&logoColor=white)
![Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=flat&logo=apache-airflow&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazon-aws&logoColor=white)
![Status](https://img.shields.io/badge/status-rebuilding-yellow)

---

## 🎯 Problem

Financial institutions process millions of transactions daily. Detecting fraudulent activity requires:
- High-throughput ingestion of streaming/batch transaction data
- Cost-efficient storage and querying at scale
- Rule-based + anomaly-based detection logic
- Reliable orchestration with retries, scheduling, and backfilling

This project delivers an **end-to-end pipeline** to ingest, process, store, and analyze transaction data for fraud detection.

## 🏗️ Architecture

```
┌─────────────┐      ┌──────────────┐      ┌──────────────────┐      ┌────────────┐
│ Transaction │ ───► │  Ingestion   │ ───► │  Polars ETL +    │ ───► │  S3 (Parq) │
│  Source     │      │  (Python)    │      │  Partitioning    │      │  Partitions│
└─────────────┘      └──────────────┘      └──────────────────┘      └─────┬──────┘
                                                                            │
                            ┌────────────────────────┐                      ▼
                            │  Fraud Rule Engine     │ ◄────────── ┌──────────────┐
                            │  (Velocity, Anomaly)   │             │  AWS Athena  │
                            └───────────┬────────────┘             │  (Serverless │
                                        │                          │   Queries)   │
                                        ▼                          └──────────────┘
                            ┌────────────────────────┐
                            │  Alerting / Reports    │
                            └────────────────────────┘

      Orchestrated end-to-end by Apache Airflow (retries · scheduling · backfill)
```

## ⚙️ Tech Stack

| Layer            | Technology                                |
|------------------|-------------------------------------------|
| Language         | Python 3.10+                              |
| Data processing  | Polars (high-performance DataFrame lib)   |
| Storage format   | Apache Parquet (partitioned by date/region) |
| Cloud storage    | AWS S3                                    |
| Query engine     | AWS Athena (serverless SQL)               |
| Orchestration    | Apache Airflow (DAG scheduling)           |
| Monitoring       | Airflow UI · CloudWatch                   |

## 🔁 Pipeline Stages

1. **Ingestion** — Raw transaction data pulled from upstream sources (CSV / JSON / API).
2. **Transformation** — Polars-based ETL: cleaning, schema enforcement, type casting, derived features.
3. **Partitioning** — Output written as Parquet partitioned by `year/month/day` for query efficiency.
4. **Storage** — Parquet files landed in AWS S3 (cost-efficient, durable, queryable).
5. **Detection** — Rule-based fraud logic flags transactions:
   - **Velocity rule** — abnormal transaction rate per user
   - **Anomaly patterns** — geographic, time-of-day, amount deviations
6. **Querying** — AWS Athena queries the partitioned dataset on demand (serverless, pay-per-query).
7. **Orchestration** — Airflow DAG schedules and monitors the entire workflow with retries & backfill support.

## 🧠 Key Engineering Decisions

- **Polars over Pandas** — 5–10× faster on large transaction batches, lower memory footprint.
- **Parquet + Partitioning** — reduces Athena scan costs by >80% via partition pruning.
- **Athena over a hosted DB** — no infra to manage, serverless billing, integrates natively with S3.
- **Airflow** — production-grade orchestration with retry logic, scheduling, and backfill of failed runs.

## 📊 Outcomes

- Built a **scalable, serverless fraud detection pipeline** for high-volume transactions.
- Reduced query latency and cost using **partitioned Parquet datasets**.
- Implemented **rule-based detection logic** for transaction velocity and anomaly patterns.
- Orchestrated end-to-end workflows with **Airflow**, enabling reliable scheduling, retries, and backfills.

## 🔮 Future Work

- Integrate ML-based anomaly detection (Isolation Forest / Autoencoders).
- Stream ingestion via Kafka / Kinesis for true real-time detection.
- Dashboards in Grafana / QuickSight for SOC analyst monitoring.

## 👤 Author

**Teeja S** — Data Scientist & AI/ML Engineer
📧 teejasenthilkumar@gmail.com · 💼 [LinkedIn](https://www.linkedin.com/in/teeja-senthilkumar/) · 🌐 [Portfolio](https://datascienceportfol.io/teeja)
