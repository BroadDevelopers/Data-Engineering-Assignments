# 🛠️ Data Engineering Bootcamp Assignments

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Apache Spark](https://img.shields.io/badge/Apache%20Spark-3.0+-orange.svg)](https://spark.apache.org/)

This repository contains the complete set of assignments and solutions developed during a comprehensive **Data Engineering Bootcamp**. It covers the entire data lifecycle—from dimensional modeling and batch processing to real-time streaming and pipeline maintenance.

## 📂 Repository Structure

The curriculum is divided into 7 core modules (numbered 1–5, 7–8). Each folder contains a detailed **PDF submission** with SQL queries, PySpark code, architectural designs, and analytical solutions.

| Folder | Topic | Key Concepts Covered |
| :--- | :--- | :--- |
| [`1. Dimensional Data Modeling`](./1.%20Dimensional%20Data%20Modeling) | Dimensional Modeling | Star Schemas, SCD Type 2, Cumulative Table Generation, PostgreSQL DDL with ENUM/Composite types. |
| [`2. Fact Data Modeling`](./2.%20Fact%20Data%20Modeling) | Fact & Cumulated Tables | Deduplication (`ROW_NUMBER`), Bitmask Encoding (`datelist_int`), Incremental builds for device/host activity. |
| [`3 Apache Spark Fundementals`](./3%20Apache%20Spark%20Fundementals) | Spark Batch Processing | Broadcast Joins, Bucketing, Partitioning strategies, Complex aggregations (top players, medals). |
| [`4. Analytical Patterns`](./4.%20Analytical%20Patterns) | Advanced Analytics | Window functions, trend analysis, and pattern detection in large datasets. |
| [`5. Real Time Pipelines Flink and Kafka`](./5.%20Real%20Time%20Pipelines%20Flink%20and%20Kafka) | Streaming Pipelines | Event-driven architectures, Apache Flink stateful processing, Kafka integration. |
| [`7. Data Pipeline Maintanance`](./7.%20Data%20Pipeline%20Maintanance) | Pipeline Reliability | Data quality checks, idempotency, backfill strategies, and monitoring. |
| [`8 KPI and Experimentation`](./8%20KPI%20and%20Experimentation) | KPI & Experimentation | Metric definition, A/B testing frameworks, and experimental design for data products. |

> **Note:** Module 6 is intentionally skipped in this repository.

## 🚀 Technologies & Tools

The assignments leverage a modern data engineering stack:

- **Languages:** Python, SQL (PostgreSQL), PySpark
- **Big Data Frameworks:** Apache Spark (Batch), Apache Flink (Streaming)
- **Message Queues:** Apache Kafka
- **Databases:** PostgreSQL
- **Data Modeling:** Star Schema, Snowflake Schema, SCD (Slowly Changing Dimensions)

## 🧠 What You'll Learn

By exploring these assignments, you will master practical data engineering skills, including:

- **Data Modeling:** Building robust dimensional models and handling historical changes with SCD Type 2.
- **Data Deduplication:** Implementing efficient deduplication strategies using window functions.
- **Optimization:** Tuning Spark jobs using broadcast hints, bucketing, and partitioning.
- **Streaming:** Designing real-time pipelines with exactly-once processing guarantees.
- **Maintenance:** Implementing backfills and handling late-arriving data gracefully.
- **Experimentation:** Structuring data to support business KPIs and experimentation.

## 📖 How to Use This Repository

1.  **Navigate** to the specific module folder you are interested in.
2.  Open the **PDF file** inside the folder to view the assignment question and the proposed solution.
3.  The solutions include:
    - **Database DDL** (Data Definition Language) for table creation.
    - **ETL Queries** for populating and updating tables.
    - **PySpark Code** for distributed data processing.
    - **Architectural diagrams** (where applicable).

### Prerequisites

To run the code samples provided in the PDFs locally, ensure you have the following installed:

- Python 3.8+
- Apache Spark (3.0 or higher)
- PostgreSQL (14+)
- Java 8 or 11 (for Spark)
- (Optional) Docker for Kafka/Flink local setups.

## 🤝 Contributing

While these assignments are primarily educational, suggestions for improvements or alternative solutions are welcome.

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingSuggestion`)
3.  Commit your Changes (`git commit -m 'Add some AmazingSuggestion'`)
4.  Push to the Branch (`git push origin feature/AmazingSuggestion`)
5.  Open a Pull Request

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

## 👥 Authors

- **AncientDevs** - *Initial work* - [BroadDevelopers](https://github.com/BroadDevelopers)

---

<p align="right">(<a href="#readme-top">back to top</a>)</p>
