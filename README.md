# Enterprise Data Orchestration with Azure Data Factory

A comprehensive implementation of scalable ETL/ELT workflows using **Azure Data Factory (ADF)**. This project demonstrates the orchestration of data movement and transformation across a multi-layered cloud architecture, focusing on automation, reproducibility, and data state management.

## 📌 Project Overview
This repository serves as a blueprint for modern cloud data integration. It showcases the use of ADF to ingest raw data from diverse sources, orchestrate complex transformation logic, and load processed data into downstream sinks (Azure SQL Database, ADLS Gen2) while strictly maintaining historical integrity through **Slow Changing Dimension (SCD)** patterns.

## 🛠 Tech Stack
* **Orchestration:** Azure Data Factory (ADF V2)
* **Storage:** Azure Data Lake Storage (ADLS) Gen2, Azure Blob Storage
* **Compute/Sink:** Azure SQL Database, Azure Synapse Analytics
* **Security:** Azure Key Vault (Linked Service Secret Management)
* **Format Support:** Parquet, CSV, JSON

## 🏗 Key Focus: Slow Changing Dimensions (SCD)
The project includes dedicated implementations for handling dimension table updates, a cornerstone of professional Data Warehousing:

* **SCD Type 1 (Overwrites):** Pipelines configured to update existing records with new data, ensuring the "Current State" is always reflected.
* **SCD Type 2 (Historical Tracking):** Implementation of logic to track historical changes by creating new records with versioning and active flags (e.g., `is_current`).
* **Upsert Logic:** Efficient use of `Lookup` and `If Condition` activities to determine if a record should be inserted or updated based on business keys.



## 🏗 Pipeline Architecture & Components
* **Dynamic Ingestion:** Utilizes `Lookup` and `ForEach` activities to drive metadata-driven pipelines that scale across hundreds of tables without manual reconfiguration.
* **Control Flow & Logic:** Advanced implementation of `Variables`, `Parameters`, and `Conditional branching` (If/Switch) to handle complex business rules at runtime.
* **Incremental Loading:** Logic developed to perform "Upserts" or delta loads using watermark columns, optimizing compute costs and synchronization windows.
* **Automated Triggers:** Configured **Schedule**, **Tumbling Window**, and **Event-based** triggers for hands-off workflow execution.

## 🚀 Key Implementation Features
* **Environment Agnostic:** Fully parameterized linked services to ensure seamless promotion across Dev, Test, and Production environments.
* **Security First:** All connection strings and secrets are abstracted via **Azure Key Vault** integration, utilizing Managed Identities for passwordless authentication.
* **Error Resilience:** Custom exception handling using "On Failure" paths to log errors and trigger system alerts.

---
*Developed by [Chinmay Kulkarni](https://github.com/ckulkarni13)*
