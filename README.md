# Enterprise Data Orchestration with Azure Data Factory

A comprehensive implementation of scalable ETL/ELT workflows using **Azure Data Factory (ADF)**. This project demonstrates the orchestration of data movement and transformation across a multi-layered cloud architecture, with a specific focus on **Slow Changing Dimension (SCD)** management.

## 📌 Project Overview
This repository showcases the design and implementation of automated data pipelines in Azure. It focuses on ingesting, transforming, and loading data from heterogeneous sources into centralized storage solutions while maintaining historical integrity through advanced dimension loading patterns.

## 🛠 Tech Stack
* **Orchestration:** Azure Data Factory (ADF)
* **Storage:** Azure Data Lake Storage (ADLS) Gen2, Azure Blob Storage
* **Database/Data Warehouse:** Azure SQL Database / Synapse Analytics
* **Security:** Azure Key Vault

## 🏗 Key Focus: Slow Changing Dimensions (SCD)
* **SCD Type 1 & 2 Implementation:** Specialized pipelines designed to manage dimension table updates, ensuring either record overwrites (Type 1) or full historical tracking with validity flags (Type 2).
* **Upsert Patterns:** Utilizes high-performance logic to detect changes in source data and apply the appropriate `INSERT` or `UPDATE` operations in the target sink.

## 🏗 Pipeline Components
* **Dynamic Ingestion:** Metadata-driven pipelines utilizing `Lookup` and `ForEach` activities for high scalability.
* **Control Flow Logic:** Advanced use of `Variables`, `Parameters`, and `Conditional branching` to handle complex data scenarios.
* **Incremental Load:** Implemented watermark-based delta loading to optimize compute costs and minimize synchronization windows.

## 🚀 Key Features
* **Environment Agnostic:** Fully parameterized linked services for seamless environment promotion.
* **Secure Integration:** Managed Identity and Azure Key Vault integration for credential-free authentication.
* **Robust Monitoring:** Automated failure handling and execution logging.

---
*Developed by [Chinmay Kulkarni](https://github.com/ckulkarni13)*
