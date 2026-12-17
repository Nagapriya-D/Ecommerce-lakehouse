# E-commerce Lakehouse

An end-to-end, metadata-driven data engineering project designed to simulate a production-grade e-commerce data platform using open-source technologies.

The project focuses on scalable data architecture, batch processing, CDC, streaming, data modelling, reliability, performance optimization and production engineering practices.

## Architecture

```text
                  E-COMMERCE APPLICATION
                           |
                       PostgreSQL
                      /          \
               Batch Load        CDC
                   |          Debezium
                   |              |
                   |          Redpanda
                   |              |
                   +------- Apache Spark
                                |
                      Batch / Structured
                           Streaming
                                |
                         BRONZE (Delta)
                                |
                         SILVER (Delta)
                                |
                          GOLD (Delta)
                                |
                     Spark SQL / DuckDB
```

## Technology Stack

### Core Technologies
- Python
- PostgreSQL
- Apache Spark (PySpark)
- Spark Structured Streaming
- Delta Lake
- Debezium
- Redpanda (Kafka-compatible event streaming)
- Docker Compose
- Git and GitHub

### Supporting Technologies
- DuckDB (optional local analytics)
- Apache Airflow (workflow orchestration - introduced later)
- Pytest (automated testing)
- YAML / JSON (metadata-driven configurations)

## Data Engineering Capabilities

### Data Ingestion
- Historical data ingestion
- Incremental batch ingestion
- Change Data Capture (CDC)
- Metadata-driven ingestion framework

### Lakehouse Architecture
- Bronze, Silver and Gold layers
- Delta Lake ACID transactions
- Schema enforcement and evolution
- MERGE operations
- Change Data Feed (CDF)
- Time travel and recovery
- OPTIMIZE and VACUUM

### Batch and Streaming
- Apache Spark batch processing
- Spark Structured Streaming
- Kafka-compatible event consumption
- Checkpointing and recovery
- Watermarking and late-arriving events
- Streaming aggregations

### Production Engineering
- Idempotent processing
- Duplicate handling
- Failure recovery and retries
- Backfills and reprocessing
- Data quality validation
- Logging and observability
- Audit and reconciliation
- Performance optimization
- Security and scalability considerations

### Spark Internals and Optimization
- Jobs, stages and tasks
- DAG execution
- Transformations and actions
- Narrow and wide transformations
- Shuffle optimization
- Broadcast, sort-merge and shuffle-hash joins
- Partitioning and data skew
- Caching and persistence
- Adaptive Query Execution (AQE)
- File size and small-file optimization

## Project Principles

- Open-source technologies wherever practical.
- Local-first development with no mandatory cloud resources.
- Delta Lake as the only lakehouse table format.
- Metadata-driven rather than hardcoded pipelines.
- Small, independently testable components.
- Integrate components incrementally.
- Keep infrastructure lightweight for an 8 GB RAM development machine.
- Document architectural decisions and trade-offs.

## Deliberately Excluded

- Azure Data Factory
- Azure Databricks
- Azure Event Hubs
- Apache Iceberg
- Apache Hudi
- Kubernetes
- Mandatory paid cloud services

## Development Roadmap

1. Local development environment and GitHub setup
2. E-commerce source database and data generation
3. Metadata-driven historical and incremental ingestion
4. Delta Lake Bronze layer
5. Silver transformations and data modelling
6. Gold layer and analytical use cases
7. CDC using Debezium and Redpanda
8. Spark Structured Streaming
9. Data quality, logging and observability
10. Spark internals and performance optimization
11. Orchestration using Apache Airflow
12. Failure handling, recovery and backfills
13. Integration, automated testing and documentation

## Repository Structure

```text
ecommerce-lakehouse/
|
|-- docs/
|-- infrastructure/
|-- data/
|-- scripts/
|-- src/
|-- tests/
|-- README.md
|-- .gitignore
```

## Project Outcome

Build a production-oriented data engineering platform and develop the architectural judgement and practical skills expected of an experienced Data Engineer working with modern lakehouse systems.
