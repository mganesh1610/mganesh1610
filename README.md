# Ganeshkumar Marimuthu

**Data Architecture · Applied AI & ML · Analytics & AdTech Systems**

6+ years in digital ad operations and commercial analytics ($7M+ annual ad demand, 8-person team), followed by an M.S. in Data Science, Analytics and Engineering at Arizona State University (4.0 GPA) and production Data Architect work at ASU Biodesign Institute. I build end-to-end data platforms, applied ML/AI applications, and analytics systems.

**Live Demos:** [ASU Research Discovery Atlas (`asu.mganesh.site`)](https://asu.mganesh.site) · [DEFENDER Biodosimetry Platform (`defender.mganesh.site`)](https://defender.mganesh.site/)  
**Links:** [Portfolio (`mganesh.site`)](https://mganesh.site) · [LinkedIn](https://www.linkedin.com/in/mganesh1610) · [Email](mailto:gmarimu1@asu.edu)

---

## Featured Work

| Project | Summary | Stack |
| :--- | :--- | :--- |
| **[ASU Research Discovery Atlas](https://github.com/mganesh1610/asu-research-discovery-atlas)** · [Live](https://asu.mganesh.site) | Public research intelligence and hybrid RAG platform indexing 2,433 scholars, 139K+ papers, and $8.38B in grants (`$0/mo` Azure + GCP stack). | `Next.js` `TypeScript` `PostgreSQL / pgvector` `Azure` `GCP Vertex AI` |
| **[DEFENDER: Radiation Dose Prediction](https://github.com/mganesh1610/radiation-dose-prediction)** · [Live](https://defender.mganesh.site/) | Donor-aware biodosimetry ML platform over 30M+ NCBI GEO probes with held-out `GSE90909` benchmarks, 3D WebGL PCA explorer, and two-agent Google ADK/A2A copilot. | `Python` `PyTorch` `scikit-learn` `Google ADK` `BigQuery` `Cloud Run` |
| **[Schema Atlas](https://github.com/mganesh1610/AI_database_Analyzer)** | Local, read-only MariaDB schema intelligence viewer with live profiling, FK inspection, SQL Lab, and optional local Ollama analysis. | `Python` `MariaDB` `SQL` `Ollama` |
| **[Medelite Facility Assessment](https://github.com/mganesh1610/medelite-facility-assessment)** | Full-stack healthcare benchmarking tool integrating live CMS Provider data with QA checks and automated PDF/DOCX executive report generation. | `Python` `FastAPI` `React` `TypeScript` `SQL` |
| **[DownloadScroller](https://github.com/mganesh1610/DownloadScroller)** | Native, sandboxed macOS app providing a scrollable Dock-style file fan with Quick Look, live search, drag-and-drop, and zero external dependencies. | `Swift` `SwiftUI` `AppKit` `macOS` |
| **[Real-Time Graph Streaming Pipeline](https://github.com/mganesh1610/End-to-End-Real-Time-Data-Streaming-Pipeline-with-Kubernetes-Kafka-Neo4j)** | Distributed streaming pipeline ingesting NYC Yellow Taxi trips through Kafka on Kubernetes into Neo4j for real-time graph analytics. | `Python` `Kafka` `Kubernetes` `Docker` `Neo4j` |

Also built: **[Badge Access ETL Pipeline](https://github.com/mganesh1610/badge-access-data-engineering)** (PDF-to-MySQL/Power BI governance pipeline across 684K+ access records) · **[Apple Silicon Local LLM Benchmarks](https://github.com/mganesh1610/apple-silicon-mlx-mtp-benchmark)** (controlled M5 Pro 48GB MLX MTP/DFlash2 vs. `llama.cpp` inference benchmarks).

---

## Domain Case Studies (Public Datasets)

Reproducible reference implementations built on public datasets across four domains:

- **AdTech, Programmatic & Growth Analytics**
  - [Programmatic DSP Bid Shading & Omnichannel Attribution](https://github.com/mganesh1610/programmatic-dsp-rtb-attribution-engine) — iPinYou auction replay, Hillstrom campaign experiments, stochastic pacing, and dbt/LookML attribution marts (`Python`, `SQL`, `BigQuery`, `dbt`, `LookML`)
  - [Omnichannel MTA & MMM Governance](https://github.com/mganesh1610/omnichannel-mta-governance-attribution-engine) — Shapley/Markov attribution, campaign taxonomy QA, and holdout-calibrated MMM (`Python`, `SQL`, `GA4`)
  - [Paid Media Creative Testing & ROAS Engine](https://github.com/mganesh1610/paid-media-creative-testing-roas-engine) — Multivariate creative A/B testing, fatigue curves, and budget reallocation (`Python`, `SQL`, `Excel`, `Power BI`)

- **Applied AI, Agents & MLOps**
  - [Enterprise Agentic RAG & Canary SLO Engine](https://github.com/mganesh1610/enterprise-agentic-rag-mlops-slo-engine) — LangGraph hybrid RRF RAG, PII redaction, vLLM/KServe GPU routing, and canary rollback gates (`Python`, `LangGraph`, `FastAPI`, `Kubernetes`)
  - [IoT Edge Telemetry & Vertex MLOps](https://github.com/mganesh1610/iot-edge-telemetry-vertex-mlops) — Edge anomaly detection, INT8 quantization, PSI drift monitoring, and GKE/Vertex pipelines (`Python`, `PyTorch`, `GCP`, `Docker`)
  - [Document NER & Catalog RAG Quote Agent](https://github.com/mganesh1610/rfq-catalog-rag-quote-agent-engine) — Sequence NER, PostgreSQL `pgvector` + BM25 hybrid retrieval, and async FastAPI/React workflows (`Python`, `PostgreSQL`, `React`, `TypeScript`)

- **Data Engineering & Lakehouse Platforms**
  - [Merchant Payment & Revenue Spark Analytics](https://github.com/mganesh1610/merchant-payment-revenue-spark-analytics) — Partitioned PySpark/SQL settlement pipelines, dbt/dlt FinOps, and ledger parity checks (`PySpark`, `Snowflake`, `dbt`, `SQL`)
  - [Clinical HL7/FHIR Predictive Lakehouse](https://github.com/mganesh1610/clinical-fhir-hl7-predictive-lakehouse) — HL7/FHIR interoperability, HIPAA de-identification, and BigQuery/dbt/LookML models (`Python`, `SQL`, `Databricks`, `dbt`)
  - [Lakehouse Medallion BI](https://github.com/mganesh1610/lakehouse-medallion-genie-sales-bi) · [Airflow Data Quality Platform](https://github.com/mganesh1610/retail-panel-airflow-ai-quality-platform) — Bronze-Silver-Gold medallion modeling, Unity Catalog checks, and Airflow/Snowflake CI gates (`Databricks`, `Airflow`, `Snowflake`, `SQL`)

- **Data Science, Forecasting & Business Analytics**
  - [Last-Mile Network Capacity & Quality Analytics](https://github.com/mganesh1610/last-mile-network-capacity-quality-analytics) — Depot demand forecasting, inventory simulation, and dbt claims reconciliation (`Python`, `SQL`, `dbt`, `Tableau`)
  - [Service Capacity & SLA Analytics](https://github.com/mganesh1610/service-capacity-analytics) — Incident workload forecasting and pricing-contract discrepancy reconciliation (`Python`, `SQL`, `Excel`, `Power BI`)
  - [Subscriber Churn & Retention Uplift](https://github.com/mganesh1610/telecom-churn-cor-uplift-lookml-analytics) · [DTC Subscriber & Deal Model](https://github.com/mganesh1610/dtc-subscriber-growth-partnership-monetization) — Churn uplift, cohort LTV sensitivity, and driver-based forecasting (`Python`, `SQL`, `BigQuery`, `LookML`, `Excel`)

---

## Core Stack

- **Software & AI:** `Python` · `TypeScript` · `Next.js` · `React` · `FastAPI` · `Swift` · `PyTorch` · `scikit-learn` · `LangGraph` · `Google ADK`
- **Data & Cloud:** `SQL` · `PostgreSQL (pgvector)` · `MariaDB` · `Snowflake` · `BigQuery` · `Databricks` · `PySpark` · `dbt` · `Airflow` · `Kafka` · `Docker` · `Kubernetes` · `Azure` · `GCP` · `AWS`
- **Analytics & BI:** `Power BI (DAX)` · `Tableau` · `Looker / LookML` · `Excel` · `A/B Testing` · `Causal & Uplift Modeling` · `Forecasting`
- **AdTech & Growth:** `Google Ad Manager` · `DV360` · `CM360` · `GA4` · `GTM` · `Programmatic Yield & Pacing` · `MTA / MMM`
