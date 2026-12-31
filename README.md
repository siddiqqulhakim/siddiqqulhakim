<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
    <img alt="Muhammad Ilham Siddiqqulhakim — Data Governance & Data Platform Engineer" src="./assets/header-dark.svg" width="100%">
  </picture>
</div>

<br/>

<div align="center">
  <a href="https://www.linkedin.com/in/milhams/">
    <img src="https://img.shields.io/badge/LinkedIn-milhams-0F172A?style=for-the-badge&labelColor=0A66C2" alt="LinkedIn"/>
  </a>
  <a href="mailto:siddiqqulhakim@gmail.com">
    <img src="https://img.shields.io/badge/Email-siddiqqulhakim%40gmail.com-0F172A?style=for-the-badge&logo=gmail&logoColor=white&labelColor=1E293B" alt="Email"/>
  </a>
  <img src="https://img.shields.io/badge/Location-Indonesia-0F172A?style=for-the-badge&labelColor=1E293B" alt="Location"/>
</div>

<p align="center">
  <strong>Software Engineer</strong> · <strong>Data Engineer</strong> · <strong>Data Platform Engineer</strong> · <strong>Data Governance Engineer</strong> · <strong>Data Analyst</strong>
</p>

<br/>

### About

I work across the full lifecycle of **software and data** — building scalable web applications and automation tools, engineering cloud-native data platforms and ELT pipelines, turning raw datasets into executive BI insights, and enforcing enterprise data governance, lineage, and quality.

Currently serving as **Data Governance Engineer** at **PT Amman Mineral Nusa Tenggara (AMMAN)** (enterprise DataHub, Snowflake DQ optimization, AWS/Azure metadata pipelines). Previously engineered Kubernetes-native data platforms at **PT Bank Raya Indonesia**, end-to-end data & software systems at **PT LAPI Divusi**, and data analytics, database, and automation solutions at **Geekhunter** & independent consulting.

<br/>

### Core Domains

| Domain | What I Architect & Deliver |
| :--- | :--- |
| **Data Governance & Metadata** | Enterprise Data Catalogs (**DataHub**, **OpenMetadata**, **LensaData**), automated metadata ingestion, table & column lineage, PII/masking policies, business glossaries, and Data Quality frameworks. |
| **Data Engineering & Platforms** | Lakehouse & Warehouse pipelines on **Snowflake** and **GCP BigQuery** orchestrated with **Airflow**, **dbt**, **Apache Spark**, **Kafka/Flink**, and **Airbyte**, deployed on **Kubernetes**, **Helm**, **Argo CD**, and **Grafana**. |
| **Data Analytics & BI** | Executive dashboards, self-service reporting, and analytical datamarts with **Power BI**, **Apache Superset**, **Looker Studio**, **Streamlit**, and advanced SQL/Python analysis. |
| **Software Engineering & Automation** | Production web apps, APIs, internal tools, and workflow automation built with **Go**, **Python (FastAPI)**, **Laravel/PHP**, **React/TypeScript**, **PostgreSQL/MySQL/Redis**, **Hasura**, and **GitHub Actions CI/CD**. |

<br/>

### Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/siddiqqulhakim/LensaData">LensaData</a></h4>
      <sub>Lightweight Enterprise Metadata Management &amp; Data Governance Platform</sub>
      <br/><br/>
      Single-DB open-source alternative to heavy metadata stacks — featuring Data Catalog, interactive table &amp; column lineage, DQ scoring, PII propagation, 2-step Steward → Owner approvals, and deep Snowflake + dbt integration.
      <br/><br/>
      <code>Go</code> <code>React 19</code> <code>Python</code> <code>ParadeDB</code> <code>Snowflake</code> <code>dbt</code>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/siddiqqulhakim/dbt-lineage-explorer">dbt Lineage Explorer</a></h4>
      <sub>Local Interactive Table &amp; Column Lineage Visualizer for dbt</sub>
      <br/><br/>
      Privacy-first local web app that renders full dbt pipelines as an interactive dark-mode node graph — supporting column-level upstream/downstream highlighting, metadata inspection, and instant <code>Ctrl+K</code> search.
      <br/><br/>
      <code>Python</code> <code>dbt</code> <code>Lineage Graph</code> <code>SQL</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/siddiqqulhakim/dbt-dq-framework">dbt DQ Framework</a></h4>
      <sub>Declarative Data Quality Engine &amp; Automated Scoring Package</sub>
      <br/><br/>
      Reusable dbt package turning YAML data quality rules into generic tests with an <code>on-run-end</code> collector that persists failing rows, historical trends, and rule-level quality scores directly to the warehouse.
      <br/><br/>
      <code>dbt</code> <code>SQL</code> <code>Data Quality</code> <code>Governance</code>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/siddiqqulhakim/dq-dbt-snowflake">Enterprise dbt + Snowflake Governance</a></h4>
      <sub>Multi-Layer Bronze / Silver / Gold Architecture with Native Masking</sub>
      <br/><br/>
      Enterprise blueprint modeling Finance, HR, and Operations domains in Snowflake using layered dbt transformations, native object tagging, and dynamic data masking policies.
      <br/><br/>
      <code>Snowflake</code> <code>dbt</code> <code>Python</code> <code>Dynamic Masking</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/siddiqqulhakim/de-fds-stream-processing-kafka-flink">Real-Time Fraud Detection Stream</a></h4>
      <sub>Event-Driven Stream Processing Architecture</sub>
      <br/><br/>
      End-to-end real-time fraud detection pipeline ingesting live transactions via FastAPI into Apache Kafka, running stateful stream rules in Apache Flink, and persisting alerts to PostgreSQL.
      <br/><br/>
      <code>Apache Kafka</code> <code>Apache Flink</code> <code>FastAPI</code> <code>PostgreSQL</code>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/siddiqqulhakim/CareerOps-Clip">CareerOps-Clip</a></h4>
      <sub>Privacy-First Local AI Job Triage Extension (Manifest V3)</sub>
      <br/><br/>
      Browser-native Chrome extension converting PDF CVs to Markdown and evaluating job postings across Indonesian &amp; global boards using BYO LLM API keys with zero intermediary servers.
      <br/><br/>
      <code>JavaScript</code> <code>Chrome MV3</code> <code>LLM</code> <code>Automation</code>
    </td>
  </tr>
</table>

<br/>

### Tech Stack

**Languages & Frameworks**

![Python](https://img.shields.io/badge/Python-0F172A?style=flat-square&logo=python&logoColor=38BDF8)
![SQL](https://img.shields.io/badge/SQL-0F172A?style=flat-square&logo=postgresql&logoColor=818CF8)
![Go](https://img.shields.io/badge/Go-0F172A?style=flat-square&logo=go&logoColor=38BDF8)
![JavaScript](https://img.shields.io/badge/JavaScript-0F172A?style=flat-square&logo=javascript&logoColor=FACC15)
![TypeScript](https://img.shields.io/badge/TypeScript-0F172A?style=flat-square&logo=typescript&logoColor=38BDF8)
![FastAPI](https://img.shields.io/badge/FastAPI-0F172A?style=flat-square&logo=fastapi&logoColor=34D399)
![Laravel](https://img.shields.io/badge/Laravel-0F172A?style=flat-square&logo=laravel&logoColor=F87171)
![React](https://img.shields.io/badge/React-0F172A?style=flat-square&logo=react&logoColor=38BDF8)

**Data Engineering, Warehousing & Governance**

![Snowflake](https://img.shields.io/badge/Snowflake-0F172A?style=flat-square&logo=snowflake&logoColor=38BDF8)
![DataHub](https://img.shields.io/badge/DataHub-0F172A?style=flat-square&labelColor=1E293B)
![OpenMetadata](https://img.shields.io/badge/OpenMetadata-0F172A?style=flat-square&labelColor=1E293B)
![dbt](https://img.shields.io/badge/dbt-0F172A?style=flat-square&logo=dbt&logoColor=FB923C)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-0F172A?style=flat-square&logo=apacheairflow&logoColor=38BDF8)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-0F172A?style=flat-square&logo=apachespark&logoColor=FB923C)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-0F172A?style=flat-square&logo=apachekafka&logoColor=E2E8F0)
![Apache Flink](https://img.shields.io/badge/Apache%20Flink-0F172A?style=flat-square&logo=apacheflink&logoColor=F472B6)
![BigQuery](https://img.shields.io/badge/BigQuery-0F172A?style=flat-square&logo=googlebigquery&logoColor=60A5FA)
![Airbyte](https://img.shields.io/badge/Airbyte-0F172A?style=flat-square&labelColor=1E293B)

**Cloud, Platform & Visualization**

![GCP](https://img.shields.io/badge/Google%20Cloud-0F172A?style=flat-square&logo=googlecloud&logoColor=60A5FA)
![AWS](https://img.shields.io/badge/AWS-0F172A?style=flat-square&labelColor=1E293B)
![Azure](https://img.shields.io/badge/Azure-0F172A?style=flat-square&labelColor=1E293B)
![Kubernetes](https://img.shields.io/badge/Kubernetes-0F172A?style=flat-square&logo=kubernetes&logoColor=60A5FA)
![Helm](https://img.shields.io/badge/Helm-0F172A?style=flat-square&logo=helm&logoColor=818CF8)
![Argo CD](https://img.shields.io/badge/Argo%20CD-0F172A?style=flat-square&logo=argo&logoColor=FB923C)
![Docker](https://img.shields.io/badge/Docker-0F172A?style=flat-square&logo=docker&logoColor=38BDF8)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-0F172A?style=flat-square&logo=githubactions&logoColor=60A5FA)
![Grafana](https://img.shields.io/badge/Grafana-0F172A?style=flat-square&logo=grafana&logoColor=FB923C)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0F172A?style=flat-square&logo=postgresql&logoColor=60A5FA)
![Streamlit](https://img.shields.io/badge/Streamlit-0F172A?style=flat-square&logo=streamlit&logoColor=F87171)
![Apache Superset](https://img.shields.io/badge/Apache%20Superset-0F172A?style=flat-square&logo=apachesuperset&logoColor=38BDF8)
![Power BI](https://img.shields.io/badge/Power%20BI-0F172A?style=flat-square&labelColor=1E293B)

<br/>

### Experience Snapshot

| Period | Role | Organization | Highlights |
| :--- | :--- | :--- | :--- |
| **Mar 2026 – Present** | **Data Governance Engineer** | PT Amman Mineral Nusa Tenggara (AMMAN) | Enterprise DataHub (Dev & Prod), Snowflake DQ refactor (eliminated full-table scans), AWS RDS/Kafka scaling, Streamlit metadata profiler. |
| **Oct 2024 – Jan 2026** | **Data Platform Engineer** | PT Bank Raya Indonesia | Kubernetes/Helm/Argo CD data platform (Airflow, Spark, dbt, DataHub, Superset, Hasura), GCS Parquet archival, Superset GitOps CI/CD. |
| **Aug 2022 – Dec 2024** | **Data & Software Engineer** | PT LAPI Divusi | PySpark/Hadoop/Airflow/ADF pipelines (delivered 30% faster), Power BI executive dashboards, national-scale Laravel + PostgreSQL systems. |
| **Sep 2021 – Jul 2024** | **Data Consultant & DBA** | Geekhunter & Freelance | Database migration, BI dashboards, web apps, and 100+ automation solutions delivered for ~50 international clients. |

<br/>

### Contribution Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/siddiqqulhakim/siddiqqulhakim/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/siddiqqulhakim/siddiqqulhakim/output/github-contribution-grid-snake.svg">
    <img alt="GitHub Contribution Snake" src="https://raw.githubusercontent.com/siddiqqulhakim/siddiqqulhakim/output/github-contribution-grid-snake-dark.svg" width="100%">
  </picture>
</div>

<br/>

<div align="center">
  <sub>Open to collaborating on Software Engineering, Data Engineering, Data Platform, Data Governance, and Analytics projects.</sub>
</div>
