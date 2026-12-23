<h1 align="center">Siyabulela Monde Mathe</h1>
<h3 align="center">Data Engineer · Azure Databricks · PySpark · Delta Lake · dbt · Streaming &amp; CDC</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/siyabulela-mathe001/"><img src="https://img.shields.io/badge/LinkedIn-siyabulela--mathe001-0A66C2?style=flat&logo=linkedin&logoColor=white"/></a>
  &nbsp;
  <a href="mailto:siyamondemathe@gmail.com"><img src="https://img.shields.io/badge/Email-siyamondemathe%40gmail.com-555555?style=flat&logo=gmail&logoColor=white"/></a>
  &nbsp;
  <img src="https://img.shields.io/badge/Based%20in-uMhlanga%2C%20Durban-1B4F8A?style=flat"/>
</p>

---

## About

Data Engineer with production experience on Mercedes-Benz South Africa's **MO360 manufacturing data platform** (30+ global plants), building PySpark Structured Streaming, Delta Lake and Azure Data Factory pipelines on Azure Databricks. I build fault-tolerant, idempotent batch and streaming ELT, dimensional warehouses in dbt, and governed Azure lakehouses, written as modular, typed Python with interface-based design. Every pipeline ships behind tests, data contracts and CI.

- Migrated MO360 pipelines from batch PostgreSQL upserts to Spark Structured Streaming and Delta Lake, promoted from integration to production, cutting the pipeline's share of platform cloud spend from **~80% to 30–40%**.
- Founder &amp; Lead Data Engineer at **Ikusasa Analytics**: lakehouse pipelines, data quality gates and LLM-enriched data workflows for business clients.
- **Engineered like backend software, not scripts:** pipelines follow SOLID principles, with components coded against `typing.Protocol` interfaces (dependency inversion) and composed from Strategy, Factory, Template Method, Repository, Chain of Responsibility and Observer. Each interface is held to its contract by Liskov contract tests, with `mypy --strict` in CI. The same discipline carries into the backend: object-oriented C# / .NET 8, async REST APIs, event-driven Azure Functions and concurrency-safe, idempotent SQL transactions.

---

## Featured data engineering projects

### [sa-transactions-streaming](https://github.com/SiyaMathe/sa-transactions-streaming) [![CI](https://github.com/SiyaMathe/sa-transactions-streaming/actions/workflows/ci.yml/badge.svg)](https://github.com/SiyaMathe/sa-transactions-streaming/actions/workflows/ci.yml)
`Apache Kafka (KRaft)` `Spark Structured Streaming` `Delta Lake` `Debezium` `PostgreSQL`

- Kafka → Spark Structured Streaming → Delta Lake with idempotent `foreachBatch` `MERGE` (in-batch dedupe, newer-wins), dead-letter routing and **Debezium log-based CDC** that captures hard deletes.
- Exactly-once verified by crash, restart and replay tests; CI runs real Spark/Delta tests and a Kafka + Postgres + Debezium integration suite.
- **OOP design:** one Template Method `IdempotentMergeSink` shared by four tables, Strategy sources (Kafka, Event Hubs, files), a Chain of Responsibility validator compiled to a single `CASE WHEN` (no Python UDF) and an Observer metrics listener. **115 tests, 89% coverage, `mypy --strict`.**

### [retail-elt-platform](https://github.com/SiyaMathe/retail-elt-platform) [![CI](https://github.com/SiyaMathe/retail-elt-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/SiyaMathe/retail-elt-platform/actions/workflows/ci.yml)
`PostgreSQL` `DuckDB` `dbt` `Apache Airflow` `Docker` `GitHub Actions`

- Incremental CDC from PostgreSQL with YAML **data contracts**, schema-drift detection, quarantine, and atomic, idempotent watermark loads.
- dbt **Kimball star schema** with **SCD Type 2** snapshots, point-in-time fact joins, enforced model contracts and a reconciliation test; Airflow 3 orchestration.
- **OOP design:** the loader depends only on `Source`/`Sink` protocols (Strategy, dependency inversion), with registry-based factories, Template Method contract checks and repositories. One contract suite runs against every sink. **93 tests, `mypy --strict` in CI.**

### [nyc-tlc-lakehouse-platform](https://github.com/SiyaMathe/nyc-tlc-lakehouse-platform) [![CI](https://github.com/SiyaMathe/nyc-tlc-lakehouse-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/SiyaMathe/nyc-tlc-lakehouse-platform/actions/workflows/ci.yml)
`Delta Lake` `dbt` `DuckDB` `Apache Airflow` `GitHub Actions`

- Lakehouse on **4.6M real NYC taxi trips**: idempotent partition-replace backfills keyed on file checksums, a **Delta time-travel rollback** runbook, and row-and-revenue **reconciliation** from source to fact table.
- Kimball star schema (SCD Type 2 zones, incremental fact), data contracts with quarantine, **PII tokenisation** and a machine-readable catalog enforced in CI.
- Airflow 3 DAG with retries, SLA checks and webhook alerting. Benchmarked layouts: partitioning + sorting cut data scanned **73×**, compaction made queries **10× faster**.

### [voice-of-customer-pipeline](https://github.com/SiyaMathe/voice-of-customer-pipeline) [![CI](https://github.com/SiyaMathe/voice-of-customer-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/SiyaMathe/voice-of-customer-pipeline/actions/workflows/ci.yml)
`PySpark` `Delta Lake` `Medallion architecture`

- Bronze → Silver → Gold pipeline over **701,528 Amazon reviews** (694,252 after deduplication) with a data quality gate, idempotent `MERGE` and Spark tuning (skew salting, shuffle partitions).
- `BaseLoader` / `BaseTransformer` abstract classes with automatic lineage injection; **71 tests, mypy in CI**.

### [azure-lakehouse-terraform](https://github.com/SiyaMathe/azure-lakehouse-terraform) [![CI](https://github.com/SiyaMathe/azure-lakehouse-terraform/actions/workflows/ci.yml/badge.svg)](https://github.com/SiyaMathe/azure-lakehouse-terraform/actions/workflows/ci.yml)
`Terraform` `Azure Databricks` `ADLS Gen2` `Unity Catalog` `Key Vault` `Checkov`

- Terraform modules for ADLS Gen2 with customer-managed keys and private endpoints, a VNet-injected Databricks workspace with no public IPs, and **Unity Catalog** with least-privilege grants.
- Managed identities and RBAC throughout, with no storage keys. CI runs mock-provider tests, tflint and Checkov (0 failed checks) without cloud credentials.

---

## More projects

| Project | What it shows | Stack |
| --- | --- | --- |
| [urban-pulse-analytics](https://github.com/SiyaMathe/urban-pulse-analytics) | Queue-triggered ingestion of multi-city sensor telemetry into a 3NF Azure SQL model; async HTTP query endpoints, transactional `MERGE` snapshot procedures and versioned migrations | C# / .NET 8 Azure Functions, ASP.NET Core, Azure SQL, Bicep |
| [schemaforge-studio](https://github.com/SiyaMathe/schemaforge-studio) | Async ASP.NET Core REST API (interface-based services, dependency injection, Swagger) over a 3NF/BCNF SQL Server model; concurrency-safe order and stock procedures with `UPDLOCK`/`ROWLOCK`, `XACT_ABORT` and `SAVE TRANSACTION` partial rollback; linted with SQLFluff in CI | C# / .NET 8, ASP.NET Core, T-SQL, MongoDB, Docker |
| [vaxtrace-cloud](https://github.com/SiyaMathe/vaxtrace-cloud) | Event-driven ingestion: async HTTP-triggered intake to a queue, a transactional idempotent upsert procedure, poison-message handling and local Azurite runs | .NET 8 Azure Functions, Azure SQL, Bicep |
| [idm-debt-pipeline](https://github.com/SiyaMathe/idm-debt-pipeline) | Batch Medallion pipeline with a data quality framework that halts ADF runs on errors, and a star-schema Gold layer | PySpark, ADF, Delta Lake |
| [assembly-line-defect-inspection](https://github.com/SiyaMathe/assembly-line-defect-inspection) | Ten-stage, resumable image-classification pipeline on 151,050 real production-line photos: PySpark ingestion, EDA and a leakage-free split by physical part, then EfficientNetV2-B0 transfer learning with Hyperband tuning. Macro-F1 0.712 vs 0.122 for a CNN trained from scratch; defect AUROC 0.972 per part | PySpark, TensorFlow/Keras, KerasTuner, scikit-learn |
| [fraud-detection-ml](https://github.com/SiyaMathe/fraud-detection-ml) | PySpark feature engineering and a four-model comparison on 500k synthetic transactions; XGBoost best (PR-AUC 0.709) | PySpark, XGBoost, SHAP, MLflow |
| [ieee-fraud-gru](https://github.com/SiyaMathe/ieee-fraud-gru) | GRU with Bahdanau attention over transaction histories built with PySpark window functions | TensorFlow, PySpark, MLflow |
| [apds7311-poe](https://github.com/SiyaMathe/apds7311-poe) | Secure REST API: JWT auth, bcrypt hashing, rate limiting, Helmet headers and NoSQL injection protection | Node.js, Express, MongoDB |
| [ecommerce-sentiment-analysis](https://github.com/SiyaMathe/ecommerce-sentiment-analysis) | LSTM, Conv1D and BiLSTM sentiment models compared on product reviews | TensorFlow/Keras, GloVe, NLTK |

---

## Experience

**Founder &amp; Lead Data Engineer — Ikusasa Analytics (Pty) Ltd** · uMhlanga, Durban · Jul 2025 – present
- Bronze/Silver/Gold lakehouse pipelines in PySpark and Delta Lake with idempotent `MERGE` upserts and a schema-resilient data quality gate.
- Agentic LLM workflows (Anthropic Claude) that enrich company data from APIs into validated records; XGBoost lead scoring tracked in MLflow.

**Cloud Data Engineer &amp; Business Analyst — Mercedes-Benz South Africa** · East London · Feb 2024 – May 2025
- Migrated MO360 pipelines (30+ plants) from batch PostgreSQL upserts to Spark Structured Streaming and Delta Lake on Azure Databricks, ingesting from Event Hubs; promoted from integration to production.
- Streaming data products: typed tables from JSON payloads, latest-record-wins state with `max_by`, watermarked stream-to-stream joins for deletes, plant-partitioned and liquid-clustered Delta tables, Databricks Workflows and ADF orchestration.
- Automated RBAC and ACL governance with Entra ID; monitored ingestion lag and lineage with KQL across Log Analytics and Azure Data Explorer.

---

## Tech stack

**Data engineering**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![Spark SQL](https://img.shields.io/badge/Spark%20SQL-E25A1C?style=flat)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-003366?style=flat)
![Medallion](https://img.shields.io/badge/Medallion%20architecture-1B4F8A?style=flat)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![Debezium](https://img.shields.io/badge/Debezium-91D443?style=flat)

**Software engineering**
![OOP](https://img.shields.io/badge/OOP%20%2B%20SOLID-512BD4?style=flat)
![Design patterns](https://img.shields.io/badge/Design%20patterns-Strategy%20%C2%B7%20Factory%20%C2%B7%20Template%20Method%20%C2%B7%20Repository-512BD4?style=flat)
![typing.Protocol](https://img.shields.io/badge/typing.Protocol-3776AB?style=flat&logo=python&logoColor=white)
![mypy](https://img.shields.io/badge/mypy-strict-2A6DB2?style=flat)
![pytest](https://img.shields.io/badge/pytest-contract%20tests-0A9EDC?style=flat&logo=pytest&logoColor=white)

**Azure**
![Azure Databricks](https://img.shields.io/badge/Azure%20Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![Azure Data Factory](https://img.shields.io/badge/Azure%20Data%20Factory-0078D4?style=flat)
![ADLS Gen2](https://img.shields.io/badge/ADLS%20Gen2-0078D4?style=flat)
![Event Hubs](https://img.shields.io/badge/Event%20Hubs-0078D4?style=flat)
![Azure Functions](https://img.shields.io/badge/Azure%20Functions-0078D4?style=flat)
![Queue Storage](https://img.shields.io/badge/Queue%20Storage%20%2B%20DLQ-0078D4?style=flat)
![Unity Catalog](https://img.shields.io/badge/Unity%20Catalog-FF3621?style=flat)

**Databases and warehouses**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server%20%2F%20Azure%20SQL-CC2927?style=flat)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![T-SQL](https://img.shields.io/badge/T--SQL%3A%20procs%20%C2%B7%20views%20%C2%B7%20window%20functions-CC2927?style=flat)
![ACID](https://img.shields.io/badge/ACID%20transactions%20%2B%20locking-CC2927?style=flat)

**Orchestration, IaC and CI/CD**
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Bicep](https://img.shields.io/badge/Bicep-0078D4?style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

**Observability and monitoring**
![Azure Monitor](https://img.shields.io/badge/Azure%20Monitor-0078D4?style=flat)
![Application Insights](https://img.shields.io/badge/Application%20Insights-0078D4?style=flat)
![Log Analytics](https://img.shields.io/badge/Log%20Analytics-0078D4?style=flat)
![Azure Data Explorer](https://img.shields.io/badge/Azure%20Data%20Explorer-0078D4?style=flat)
![KQL](https://img.shields.io/badge/KQL-0078D4?style=flat)

**Backend engineering and APIs**
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat)
![.NET 8](https://img.shields.io/badge/.NET%208-512BD4?style=flat&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat&logo=dotnet&logoColor=white)
![Async](https://img.shields.io/badge/async%20%2F%20await-512BD4?style=flat)
![REST APIs](https://img.shields.io/badge/REST%20APIs%20%2B%20OpenAPI-6BA539?style=flat&logo=openapiinitiative&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat)
![xUnit](https://img.shields.io/badge/xUnit-512BD4?style=flat)

**Security and governance**
![Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-0078D4?style=flat)
![Managed identities](https://img.shields.io/badge/Managed%20identities-0078D4?style=flat)
![RBAC](https://img.shields.io/badge/RBAC%20%2B%20ADLS%20ACLs-0078D4?style=flat)
![Key Vault](https://img.shields.io/badge/Key%20Vault%20%2B%20CMK-0078D4?style=flat)
![JWT](https://img.shields.io/badge/JWT%20%2B%20bcrypt-000000?style=flat&logo=jsonwebtokens&logoColor=white)
![OWASP](https://img.shields.io/badge/OWASP%20Top%2010%20mitigations-000000?style=flat&logo=owasp&logoColor=white)

**Machine learning and deep learning**
![XGBoost](https://img.shields.io/badge/XGBoost-AA0000?style=flat)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![TensorFlow / Keras](https://img.shields.io/badge/TensorFlow%20%2F%20Keras-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![RNN](https://img.shields.io/badge/RNN%3A%20LSTM%20%C2%B7%20BiLSTM%20%C2%B7%20GRU-8A2BE2?style=flat)
![CNN](https://img.shields.io/badge/CNN%3A%20Conv1D-8A2BE2?style=flat)
![SHAP](https://img.shields.io/badge/SHAP-444444?style=flat)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)

**AI and BI**
![Anthropic Claude](https://img.shields.io/badge/Anthropic%20Claude-191919?style=flat&logo=anthropic&logoColor=white)
![LLM agents](https://img.shields.io/badge/LLM%20agents%20%2B%20RAG-191919?style=flat)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat)

---

## Education

- **IIE Postgraduate Diploma in Data Analytics (NQF 8)**, IIE Varsity College, Newlands · 2023
- **IIE Bachelor of Computer and Information Sciences in Application Development (NQF 7), Distinction**, IIE Varsity College, Newlands · 2020–2022

Languages: English, isiZulu, isiXhosa

---

## Contact

Open to **Data Engineer** roles in Durban, Cape Town or Johannesburg, hybrid or remote.
[LinkedIn](https://www.linkedin.com/in/siyabulela-mathe001/) · [siyamondemathe@gmail.com](mailto:siyamondemathe@gmail.com)
