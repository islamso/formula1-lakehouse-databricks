# 🏎️ Formula 1 Data Lakehouse on Databricks
An end-to-end data engineering project that builds a modern data lakehouse for Formula 1 historical data using Databricks, Apache Spark and Delta Lake.

The pipeline ingests raw race data (circuits, races, drivers, constructors, results and sprints ), cleans and models it with the Medallion Architecture (Bronze → Silver → Gold), and makes it ready for analytics and dashboards.


## 📌 Project Objectives
- Design a modern Data Lakehouse architecture on Databricks
- Implement the Medallion Architecture (Bronze, Silver, Gold) for scalable data pipelines
- Ingest, transform and model data with Apache Spark (PySpark and Spark SQL)
- Store and manage data as Delta Lake tables
- Organise and govern data with Unity Catalog
- Build and orchestrate pipelines with Lakeflow Jobs
- Create analytical views and dashboards with Databricks SQL
- Add incremental data processing with Delta Lake


## 🏗️ Architecture

```mermaid
flowchart LR
    A[📦 Raw files<br/>CSV / JSON] --> B[📂 Landing<br/>Unity Catalog Volume]
    B --> C[🥉 Bronze<br/>Raw Delta tables]
    C --> D[🥈 Silver<br/>Cleaned Delta tables]
    D --> E[🥇 Gold<br/>Business-ready Delta tables]
    E --> F[📊 Databricks SQL<br/>Views & Dashboards]
```

| Layer | Purpose |
|---|---|
| **Landing** | Raw source files stored in a Unity Catalog volume, untouched |
| **Bronze** | Raw data loaded into Delta tables with an explicit schema and ingestion metadata |
| **Silver** | Cleaned, renamed, de-duplicated and type-corrected data |
| **Gold** | Aggregated, business-ready tables (e.g. driver and constructor standings) |


## 🗂️ Unity Catalog Structure

```
formula                     (catalog)
├── raw                     (schema)
│   └── formula_files       (volume — landing zone for raw files)
├── bronze                  (schema)
├── silver                  (schema)
└── gold                    (schema)
```


## 📊 Data

Formula 1 historical data covering:

| Dataset | Format | Description |
|---|---|---|
| `circuits` | CSV | Race circuits and their locations |
| `races` | CSV | Race calendar (season, round, date, circuit) |
| `drivers` | JSON | Driver details (nested name structure) |
| `constructors` | JSON | Teams / constructors |
| `results` | JSON (multiple files) | Race results per driver |
| `sprints` | JSON (multiple files) | Sprint race results |


## 🛠️ Tech Stack
- Databricks (Serverless compute)
- Apache Spark — PySpark & Spark SQL
- Delta Lake
- Unity Catalog (catalogs, schemas, volumes)
- Lakeflow Jobs (orchestration)
- Databricks SQL & Dashboards
- Git / GitHub (version control)

## 👤 Author
I'm Islam, a Data Engineer with a background in Computer Science Engineering, specializing in Big Data, from Morocco. I also hold a Master's degree in Business and Data Analytics from London.

I focus on building data pipelines, data lakehouses, and scalable data solutions, with experience in technologies such as Python, SQL, PySpark, Databricks, and Azure.








