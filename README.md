<p align="center">
  <img src="assets/banner.svg" alt="Awesome Unified Data Engineering &amp; ETL Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Unified-Data-Engineering-ETL/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-Unified-Data-Engineering-ETL

## 🌐 Top Unified Data Engineering & ETL Tools Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Unified Data Pipelines, ELT/ETL Ingestion, Workflow Orchestration, Transformation & Stream Processing*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Unified Data Engineering & ETL**. These platforms automate data ingestion, CDC replication, workflow orchestration, SQL/Python transformations, data quality testing, and real-time streaming pipelines across modern lakehouses and warehouses.



**Examples** include Databricks Lakeflow, Fivetran, Airbyte, dbt Cloud, Astronomer, Dagster Cloud, Prefect Cloud, Matillion, Informatica IDMC, and Prophecy (the category leaders).



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted data ingestion, declarative workflow orchestrators, analytics engineering frameworks, visual ETL builders, and distributed streaming engines — ideal for data engineers, analytics engineers, and platform teams building transparent, composable pipelines.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)



## 📊 Sector Overview & Market Dynamics

The pure-play ETL software market is valued at **$5.7B–$8.3B** (2025–2026), while the broader data integration and pipeline market spans **$14.2B–$27.6B** (growing at ~9%–14% CAGR). The sector exhibits a **hybrid structure**: moderately concentrated at the top—where hyperscalers and legacy giants (e.g., Informatica, AWS, Microsoft, Salesforce/MuleSoft) capture ~40% of core enterprise share—yet heavily fragmented underneath across specialized cloud-native ELT, orchestration, and open-source tools.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Tier Pricing | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Databricks Lakeflow](https://databricks.com)** | Unified data engineering solution combining native point-and-click ingestion (Lakeflow Connect), declarative batch/streaming pipelines (Delta Live Tables), and workflow orchestration. | **$0.15 / DBU** (Lakeflow Jobs/Pipelines Classic; SQL from $0.22/DBU) | **14-day free trial** (~$400 in platform credits; cloud infra costs apply) | **$190B** valuation (>$7B ARR) |
| **[Informatica IDMC](https://informatica.com)** | Enterprise cloud data management suite covering ETL/ELT, API integration, data quality, master data management, and governance at scale. | **~$91.50 / IPU / mo** (~$131,760/yr for 120 IPUs/mo on AWS Marketplace) | **Scoped PoC / sandbox trial** via sales (no self-serve free-forever tier) | **$7.64B** market cap (~$1.7B TTM revenue) |
| **[Fivetran](https://fivetran.com)** | Fully managed automated ELT platform providing zero-maintenance connectors, database CDC replication, and schema drift handling into cloud warehouses and lakehouses. | **~$500 / million MAR** (Standard plan) | **Free forever:** up to 500,000 MAR/mo, 3,500 Activations MAR/mo, 5,000 model runs/mo | **$5.6B** valuation (>$300M ARR) |
| **[dbt Cloud](https://getdbt.com)** | Hosted analytics engineering platform providing a cloud IDE, CI/CD job scheduler, semantic layer, and automated documentation for SQL/Python data transformations. | **$100 / user / mo** (Starter tier, up to 5 seats) | **Free forever (Developer):** 1 seat, 3,000 successful model builds/mo, 1 project | **$4.2B** valuation (>$100M ARR) |
| **[Airbyte Cloud](https://airbyte.com)** | Managed data integration service offering hundreds of pre-built connectors, custom connector builder AI, and high-volume CDC synchronization. | **$20 / mo** (Standard plan, includes 5 credits; $5/extra credit) | **14-day free trial** with 400 credits (~100 GB sync capacity, no card required) | **$1.5B–$2.0B** valuation (~$18M–$20M ARR) |
| **[Matillion Data Productivity Cloud](https://matillion.com)** | Cloud-native visual and code-optional data integration platform designed for building and orchestrating ELT pipelines across Snowflake, Databricks, and BigQuery. | **~$2.00–$3.50 / credit** (Developer pay-as-you-go; median ACV ~$135K) | **14-day free trial** with ~500 free credits | **~$1.5B** valuation (~$90.1M revenue) |
| **[Astronomer (Astro)](https://astronomer.io)** | Managed cloud platform for Apache Airflow offering enterprise-grade orchestration, observability, dynamic scaling, and simplified deployment workflows. | **$0.35 / hr** per deployment + $0.13/hr worker compute (Developer plan) | **14-day free trial** (with ~$20–$300 initial cloud credits) | **~$775M–$778M** valuation (~$39.5M ARR) |
| **[Prefect Cloud](https://prefect.io)** | Managed workflow orchestration and observability platform for Python data pipelines with event-driven triggers, automations, and hybrid execution. | **$100 / mo** (Starter plan) | **Free forever (Hobby):** 2 users, 1 workspace, 5 deployments, 500 serverless min/mo, 7-day history | **~$200M–$450M** valuation (~$13M–$20M ARR) |
| **[Prophecy](https://prophecy.io)** | Low-code data engineering copilot and visual pipeline designer that compiles visual workflows directly into native, version-controlled Apache Spark and dbt code. | **$150 / seat / mo** (Professional tier) | **Free forever (Starter):** 1 user, public SaaS, limited monthly credits, embedded DuckDB; 21-day Pro trial | **~$260M+** valuation (~$10M–$30M ARR) |
| **[Dagster+ (Dagster Cloud)](https://dagster.io)** | Managed cloud platform for Dagster featuring serverless execution, branch deployments, asset-level lineage, and integrated data quality monitoring. | **$10 / mo** base + $0.040/credit + $0.010/serverless min (Solo plan) | **30-day free trial** on paid tiers (no permanent cloud free tier; OSS is free to self-host) | **~$108M–$133M** valuation (~$7M–$14M ARR) |





## 🛠️ Open-Source GitHub Projects

- **[Apache Airflow](https://github.com/apache/airflow)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)  
  Popular open-source platform for programmatically authoring, scheduling, and monitoring complex data workflows as Directed Acyclic Graphs (DAGs).

- **[Apache Spark](https://github.com/apache/spark)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  Unified analytics engine for large-scale distributed batch ETL, SQL processing, streaming, and machine learning workloads.

- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Fast in-process analytical SQL database management system widely used for local/embedded ETL, Parquet/Arrow processing, and lightweight data pipelines.

- **[Polars](https://github.com/pola-rs/polars)** [![GitHub_Stars](https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white)](https://github.com/pola-rs/polars/stargazers)  
  Blazingly fast multi-threaded DataFrame library written in Rust with lazy evaluation, streaming execution, and Arrow-native memory for high-throughput ETL.

- **[Kestra](https://github.com/kestra-io/kestra)** [![GitHub_Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Event-driven, language-agnostic open-source orchestration platform with declarative YAML workflows and a rich embedded UI for ETL and data engineering.

- **[Apache Flink](https://github.com/apache/flink)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  High-throughput, low-latency distributed stream and batch processing framework for stateful real-time ETL pipelines.

- **[Prefect](https://github.com/PrefectHQ/prefect)** [![GitHub_Stars](https://img.shields.io/github/stars/PrefectHQ/prefect?style=social&color=white)](https://github.com/PrefectHQ/prefect/stargazers)  
  Modern open-source Python workflow orchestration engine turning standard Python functions into resilient, observable, and schedulable data pipelines.

- **[Airbyte (Open Source)](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Leading open-source data integration platform with 500+ connectors and a low-code CDK for syncing APIs, databases, and files into data lakes and warehouses.

- **[Dagster](https://github.com/dagster-io/dagster)** [![GitHub_Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Asset-centric open-source data orchestrator that models pipelines around software-defined data assets with built-in lineage, testing, and observability.

- **[Apache DolphinScheduler](https://github.com/apache/dolphinscheduler)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/dolphinscheduler?style=social&color=white)](https://github.com/apache/dolphinscheduler/stargazers)  
  Distributed and extensible open-source workflow scheduler with a visual DAG designer for big data and cloud-native ETL pipelines.

- **[dbt Core](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Industry-standard open-source analytics engineering framework enabling modular SQL/Python transformations, automated testing, and data lineage graphs.

- **[Debezium](https://github.com/debezium/debezium)** [![GitHub_Stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Distributed open-source Change Data Capture (CDC) platform that streams row-level database changes in real time into Kafka and downstream lakehouses.

- **[Great Expectations](https://github.com/great-expectations/great_expectations)** [![GitHub_Stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Open-source data quality and validation framework allowing teams to define, test, and document data expectations directly inside ETL pipelines.

- **[Apache SeaTunnel](https://github.com/apache/seatunnel)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/seatunnel?style=social&color=white)](https://github.com/apache/seatunnel/stargazers)  
  Next-generation high-performance, distributed, massive data integration tool supporting real-time synchronization and batch/stream ETL.

- **[RisingWave](https://github.com/risingwavelabs/risingwave)** [![GitHub_Stars](https://img.shields.io/github/stars/risingwavelabs/risingwave?style=social&color=white)](https://github.com/risingwavelabs/risingwave/stargazers)  
  Open-source distributed SQL streaming database enabling real-time incremental materialized views and continuous ETL transformations using Postgres syntax.

- **[Mage](https://github.com/mage-ai/mage-ai)** [![GitHub_Stars](https://img.shields.io/github/stars/mage-ai/mage-ai?style=social&color=white)](https://github.com/mage-ai/mage-ai/stargazers)  
  Open-source hybrid data pipeline tool combining a notebook-style interactive UI with modular Python, SQL, and R blocks for ETL/ELT workflows.

- **[Benthos / Redpanda Connect](https://github.com/redpanda-data/connect)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  Declarative, stateless stream processing and lightweight real-time data routing engine.

- **[Apache Beam](https://github.com/apache/beam)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/beam?style=social&color=white)](https://github.com/apache/beam/stargazers)  
  Unified open-source programming model for defining portable batch and streaming data processing pipelines across Flink, Spark, and Dataflow runners.

- **[CloudQuery](https://github.com/cloudquery/cloudquery)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudquery/cloudquery?style=social&color=white)](https://github.com/cloudquery/cloudquery/stargazers)  
  High-performance open-source ELT framework syncing cloud infrastructure, SaaS APIs, and security assets into SQL databases.

- **[Apache NiFi](https://github.com/apache/nifi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers)  
  Easy-to-use, powerful, and reliable system to process and distribute data with a visual flow-based programming UI.

- **[dlt (data load tool)](https://github.com/dlt-hub/dlt)** [![GitHub_Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Lightweight, Python-first open-source library for building automated ELT pipelines with schema inference, incremental loading, and easy deployment anywhere.

- **[SQLMesh](https://github.com/TobikoData/sqlmesh)** [![GitHub_Stars](https://img.shields.io/github/stars/TobikoData/sqlmesh?style=social&color=white)](https://github.com/TobikoData/sqlmesh/stargazers)  
  Next-generation open-source data transformation framework featuring virtual data environments, column-level lineage, and cost-saving incremental execution.

- **[OpenLineage](https://github.com/OpenLineage/OpenLineage)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenLineage/OpenLineage?style=social&color=white)](https://github.com/OpenLineage/OpenLineage/stargazers)  
  Open framework for standardized collection and analysis of pipeline metadata and cross-tool data lineage.

- **[Meltano](https://github.com/meltano/meltano)** [![GitHub_Stars](https://img.shields.io/github/stars/meltano/meltano?style=social&color=white)](https://github.com/meltano/meltano/stargazers)  
  Open-source DataOps platform and CLI built around Singer taps and targets, bringing software engineering best practices and version control to ELT pipelines.

- **[Soda Core](https://github.com/sodadata/soda-core)** [![GitHub_Stars](https://img.shields.io/github/stars/sodadata/soda-core?style=social&color=white)](https://github.com/sodadata/soda-core/stargazers)  
  YAML-based automated data quality checks and anomaly detection across ETL workflows.

- **[Marquez](https://github.com/MarquezProject/marquez)** [![GitHub_Stars](https://img.shields.io/github/stars/MarquezProject/marquez?style=social&color=white)](https://github.com/MarquezProject/marquez/stargazers)  
  Open-source reference metadata service for storing and visualizing OpenLineage pipeline runs.

- **[Bruin](https://github.com/bruin-data/bruin)** [![GitHub_Stars](https://img.shields.io/github/stars/bruin-data/bruin?style=social&color=white)](https://github.com/bruin-data/bruin/stargazers)  
  Unified open-source CLI data pipeline tool combining data ingestion, SQL/Python transformations, and built-in data quality checks in a single workflow.

- **[Apache Hop](https://github.com/apache/hop)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hop?style=social&color=white)](https://github.com/apache/hop/stargazers)  
  Visual, metadata-driven data orchestration and data engineering platform designed to simplify ETL workflow development.

> 💡 **Frameworks for building custom systems**: Combine **Airbyte** or **dlt** (ingestion), **Debezium + Apache Flink** (real-time CDC streaming), **dbt Core** or **SQLMesh** (transformations), **Dagster** or **Kestra** (orchestration), and **OpenLineage + Marquez** (lineage) for a unified open-source Data Engineering & ETL stack.

## 🤝 How to Contribute



- **[Airbyte (Open Source)](https://github.com)**  

  Leading open-source data integration platform with 500+ connectors and a low-code CDK for syncing APIs, databases, and files into data lakes and warehouses.



- **[dlt (data load tool)](https://github.com)**  

  Lightweight, Python-first open-source library for building automated ELT pipelines with schema inference, incremental loading, and easy deployment anywhere.



- **[Meltano](https://github.com)**  

  Open-source DataOps platform and CLI built around Singer taps and targets, bringing software engineering best practices and version control to ELT pipelines.



- **[Apache SeaTunnel](https://github.com)**  

  High-performance, distributed multi-modal data integration platform built on Flink and Spark for high-throughput batch and real-time synchronization.



- **[Apache NiFi](https://github.com)**  

  Enterprise-grade visual dataflow automation system offering real-time routing, transformation, backpressure management, and end-to-end data provenance.



- **[Apache Hop](https://github.com)**  

  Metadata-driven visual data engineering and orchestration platform providing a drag-and-drop GUI for designing portable ETL pipelines and workflows.



- **[dbt Core](https://github.com)**  

  Industry-standard open-source analytics engineering framework enabling modular SQL/Python transformations, automated testing, and data lineage graphs.



- **[SQLMesh](https://github.com)**  

  Next-generation open-source data transformation framework featuring virtual data environments, column-level lineage, and cost-saving incremental execution.



- **[Apache Airflow](https://github.com)**  

  Popular open-source platform for programmatically authoring, scheduling, and monitoring complex data workflows as Directed Acyclic Graphs (DAGs).



- **[Dagster](https://github.com)**  

  Asset-centric open-source data orchestrator that models pipelines around software-defined data assets with built-in lineage, testing, and observability.



- **[Prefect](https://github.com)**  

  Modern open-source Python workflow orchestration engine turning standard Python functions into resilient, observable, and schedulable data pipelines.



- **[Kestra](https://github.com)**  

  Event-driven, language-agnostic open-source orchestration platform with declarative YAML workflows and a rich embedded UI for ETL and data engineering.



- **[Mage](https://github.com)**  

  Open-source hybrid data pipeline tool combining a notebook-style interactive UI with modular Python, SQL, and R blocks for ETL/ELT workflows.



- **[Bruin](https://github.com)**  

  Unified open-source CLI data pipeline tool combining data ingestion, SQL/Python transformations, and built-in data quality checks in a single workflow.



- **[Debezium](https://github.com)**  

  Distributed open-source Change Data Capture (CDC) platform that streams row-level database changes in real time into Kafka and downstream lakehouses.



- **[Apache Spark](https://github.com)**  

  Unified analytics engine for large-scale distributed batch ETL, SQL processing, streaming, and machine learning workloads.



- **[Apache Flink](https://github.com)**  

  High-throughput, low-latency distributed stream and batch processing framework for stateful real-time ETL pipelines.



- **[Apache Beam](https://github.com)**  

  Unified open-source programming model for defining portable batch and streaming data processing pipelines across Flink, Spark, and Dataflow runners.



- **[RisingWave](https://github.com)**  

  Open-source distributed SQL streaming database enabling real-time incremental materialized views and continuous ETL transformations using Postgres syntax.



- **[Great Expectations](https://github.com)**  

  Open-source data quality and validation framework allowing teams to define, test, and document data expectations directly inside ETL pipelines.



### Additional Strong Open-Source Options



- **[Soda Core](https://github.com)** for YAML-based automated data quality checks and anomaly detection across ETL workflows.

- **[OpenLineage](https://github.com)** for standardized collection and analysis of pipeline metadata and cross-tool data lineage.

- **[Marquez](https://github.com)** as the open-source reference metadata service for storing and visualizing OpenLineage pipeline runs.

- **[Benthos / Redpanda Connect](https://github.com)** for declarative, stateless stream processing and lightweight real-time data routing.

- **[CloudQuery](https://github.com)** for high-performance open-source ELT syncing cloud infrastructure, SaaS APIs, and security assets into SQL databases.



**Frameworks for building custom systems**: Combine **Airbyte** or **dlt** (ingestion), **Debezium + Apache Flink** (real-time CDC streaming), **dbt Core** or **SQLMesh** (transformations), **Dagster** or **Kestra** (orchestration), and **OpenLineage + Marquez** (lineage) for a unified open-source Data Engineering & ETL stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Unified-Data-Engineering-ETL&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Unified-Data-Engineering-ETL&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this repository! 🙏 If you found this curated list helpful, please consider **starring** ⭐, **forking** 🍴, and **sharing** 📢 it with your fellow data engineers.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Data engineering and ETL pipelines frequently process sensitive PII and business-critical records; ensure compliance with GDPR, HIPAA, SOC 2, and internal governance policies.

- Self-hosted open-source orchestration and ingestion platforms require proper secrets management, network isolation, idempotency checks, and retry/alerting configurations.



---



**Made for data engineers, analytics engineers, platform architects, and DataOps teams.**  

Let's make unified data engineering and ETL more open, modular, and reliable.
