# Awesome-Unified-Data-Engineering-ETL

# Top Unified Data Engineering & ETL Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Unified Data Pipelines, ELT/ETL Ingestion, Workflow Orchestration, Transformation & Stream Processing*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Unified Data Engineering & ETL**. These platforms automate data ingestion, CDC replication, workflow orchestration, SQL/Python transformations, data quality testing, and real-time streaming pipelines across modern lakehouses and warehouses.

**Examples** include Databricks Lakeflow, Fivetran, Airbyte, dbt Cloud, Astronomer, Dagster Cloud, Prefect Cloud, Matillion, Informatica IDMC, and Prophecy (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted data ingestion, declarative workflow orchestrators, analytics engineering frameworks, visual ETL builders, and distributed streaming engines — ideal for data engineers, analytics engineers, and platform teams building transparent, composable pipelines.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Lakeflow](https://databricks.com)**  
  Unified data engineering solution combining native point-and-click ingestion (Lakeflow Connect), declarative batch/streaming pipelines (Delta Live Tables), and workflow orchestration.

- **[Fivetran](https://fivetran.com)**  
  Fully managed automated ELT platform providing zero-maintenance connectors, database CDC replication, and schema drift handling into cloud warehouses and lakehouses.

- **[Airbyte Cloud](https://airbyte.com)**  
  Managed data integration service offering hundreds of pre-built connectors, custom connector builder AI, and high-volume CDC synchronization.

- **[dbt Cloud](https://getdbt.com)**  
  Hosted analytics engineering platform providing a cloud IDE, CI/CD job scheduler, semantic layer, and automated documentation for SQL/Python data transformations.

- **[Astronomer (Astro)](https://astronomer.io)**  
  Managed cloud platform for Apache Airflow offering enterprise-grade orchestration, observability, dynamic scaling, and simplified deployment workflows.

- **[Dagster+ (Dagster Cloud)](https://dagster.io)**  
  Managed cloud platform for Dagster featuring serverless execution, branch deployments, asset-level lineage, and integrated data quality monitoring.

- **[Prefect Cloud](https://prefect.io)**  
  Managed workflow orchestration and observability platform for Python data pipelines with event-driven triggers, automations, and hybrid execution.

- **[Matillion Data Productivity Cloud](https://matillion.com)**  
  Cloud-native visual and code-optional data integration platform designed for building and orchestrating ELT pipelines across Snowflake, Databricks, and BigQuery.

- **[Informatica Intelligent Data Management Cloud (IDMC)](https://informatica.com)**  
  Enterprise cloud data management suite covering ETL/ELT, API integration, data quality, master data management, and governance at scale.

- **[Prophecy](https://prophecy.io)**  
  Low-code data engineering copilot and visual pipeline designer that compiles visual workflows directly into native, version-controlled Apache Spark and dbt code.


## Open-Source GitHub Projects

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

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Data engineering and ETL pipelines frequently process sensitive PII and business-critical records; ensure compliance with GDPR, HIPAA, SOC 2, and internal governance policies.
- Self-hosted open-source orchestration and ingestion platforms require proper secrets management, network isolation, idempotency checks, and retry/alerting configurations.

---

**Made for data engineers, analytics engineers, platform architects, and DataOps teams.**  
Let's make unified data engineering and ETL more open, modular, and reliable.
