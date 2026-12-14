# kafka-streaming-pipeline
Distributed stock market data streaming pipeline using Apache Kafka, MySQL, HDFS, Parquet, and Protocol Buffers.
# Real-Time Distributed Data Streaming Pipeline

**Python | Apache Kafka | MySQL | HDFS | Parquet | Docker | Protocol Buffers**

Academic Project — CS544: Big Data Systems  
University of Wisconsin–Madison | Fall 2026

## Project Overview

Developed an end-to-end distributed data streaming pipeline for ingesting, processing, and storing simulated stock market data. The system integrates Apache Kafka for event streaming, MySQL as a relational data source, and Hadoop Distributed File System (HDFS) for persistent distributed storage.

The project focuses on scalable data ingestion, partition-based processing, structured message serialization, and fault recovery through persistent offset checkpointing.

## System Architecture

```mermaid
flowchart TD
    A["MySQL - Stock Market Data"] --> B["Python Producer"]
    B --> C["Apache Kafka"]

    C --> D1["Partition 0"]
    C --> D2["Partition 1"]
    C --> D3["Partition 2"]
    C --> D4["Partition 3"]

    D1 --> E["Partition-Based Consumers"]
    D2 --> E
    D3 --> E
    D4 --> E

    E --> F["HDFS - Parquet Storage"]
    E --> G["Offset Checkpoints"]
    G -.->|Recovery| E
```

The pipeline consists of four primary stages:

1. **Data Ingestion:** Retrieve stock market records from a MySQL database.
2. **Event Streaming:** Serialize and publish records to Apache Kafka using Protocol Buffers.
3. **Data Processing:** Consume and process messages across Kafka partitions.
4. **Distributed Storage:** Persist processed records in Parquet format within HDFS while maintaining offset checkpoints for recovery.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Producer and consumer development |
| Apache Kafka | Distributed event streaming and partitioning |
| MySQL | Relational data source |
| Apache Hadoop (HDFS) | Distributed file storage |
| Apache Parquet | Columnar storage for analytical workloads |
| Protocol Buffers | Structured message serialization |
| Docker | Containerization and service isolation |
| Docker Compose | Multi-container orchestration |
| Linux | Development and deployment environment |

## Key Features

- **End-to-End Data Streaming:** Continuous ingestion of stock price records from a relational database into a distributed streaming system.
- **Partition-Based Processing:** Distributed message processing across four Kafka partitions.
- **Structured Serialization:** Protocol Buffers for consistent communication between producers and consumers.
- **Persistent Offset Checkpointing:** Tracks consumer progress to support recovery following interruptions.
- **Columnar Data Storage:** Stores processed records in partition-specific Parquet batches for downstream analytical workloads.
- **Containerized Infrastructure:** Integrates database, messaging, and distributed storage services within a multi-container environment.

## Engineering Challenges

### Distributed Message Processing

Worked with Kafka partitioning to distribute incoming stock market records and maintain partition-level processing state.

### Fault Recovery

Implemented persistent checkpointing to support consumer recovery and reduce unnecessary reprocessing following interruptions.

### Distributed Storage Integration

Integrated Kafka consumers with HDFS to persist processed streaming data in structured Parquet batches.

### Infrastructure and Resource Management

Diagnosed distributed storage failures and container resource constraints in a Linux environment, resolving disk capacity issues that affected pipeline execution.

## Results

- Successfully integrated MySQL, Kafka, and HDFS into an end-to-end streaming pipeline.
- Processed stock market records across four Kafka partitions.
- Generated partition-specific Parquet batches in distributed storage.
- Persisted consumer offsets and batch progress.
- Validated data ingestion, message consumption, and distributed file generation.

## Skills Demonstrated

- Distributed Systems
- Data Engineering
- Event-Driven Architecture
- Stream Processing
- Producer-Consumer Architecture
- Fault Recovery
- Data Serialization
- Distributed File Systems
- Containerization
- Infrastructure Debugging

## Academic Integrity

This repository serves as a portfolio showcase of an academic project completed for CS544: Big Data Systems at the University of Wisconsin–Madison.

Source code, course-provided materials, and assignment solutions are intentionally excluded to respect academic integrity.

## Author

**Meha Porwal**  
Computer Science & Physics  
University of Wisconsin–Madison

- [GitHub](https://github.com/mehaporwal)
- [LinkedIn](https://www.linkedin.com/in/meha-porwal-843b75258)
