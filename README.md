# real-time-log-analytics
Netflix use-case mimic: “Real-time streaming activity monitoring”

# 🚀 Real-Time Log Analytics Pipeline (AWS)

## 📌 Overview
This project demonstrates a **real-time data pipeline** on AWS that ingests streaming logs, stores them in an S3 Data Lake, transforms the data with Glue (PySpark), and queries insights using Athena.  

The pipeline is designed to mimic **Netflix-style real-time activity monitoring**, where user actions (play, pause, stop, rewind) are captured, processed, and analyzed.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[User Activity Logs] -->|JSON Events| B(Kinesis Data Stream)
    B --> C[Lambda Function]
    C -->|Write JSON| D[S3 - Raw Zone]
    D --> E[Glue ETL Job]
    E -->|Transform + Aggregate| F[S3 - Curated Zone]
    F --> G[Athena Queries]
