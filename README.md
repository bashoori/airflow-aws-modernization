# Airflow + AWS Modernization

Cloud-native ETL pipeline demonstrating production patterns for reliability, observability, and scale.

## Overview

This project showcases how to build data pipelines that work in production: handling failures gracefully, scaling transparently, and remaining observable under pressure.

**Key Topics**
- Orchestration with Apache Airflow
- Distributed processing with Apache Spark
- AWS infrastructure (S3, EC2, containers)
- Production patterns: idempotency, retries, monitoring
- Containerization for reproducibility

## Why This Matters

A data pipeline that works once is a script. A pipeline that runs reliably 500 times—through failures, late data, schema changes—is infrastructure. This project demonstrates that distinction.

## Architecture

**Airflow** orchestrates the workflow:
- Defines DAG (Directed Acyclic Graph) of tasks
- Handles retries, dependencies, scheduling
- Monitors execution and logs results

**Spark** processes data at scale:
- Distributed computation across workers
- Fault tolerance and task recovery
- Partitioning for efficient data handling

**AWS** provides cloud infrastructure:
- S3 for data storage (raw, processed, output)
- EC2 for Spark clusters
- CloudWatch for monitoring and logs

## Key Design Decisions

### Idempotency
Tasks are designed to produce the same result if rerun.
- Use `overwrite` mode for writes (not `append`)
- Prefer upsert logic (update existing, insert new)
- Safe to retry without creating duplicates

### Failure Handling
Not all failures are equal.
- **Transient failures** (network timeout, rate limit): retry with exponential backoff
- **Permanent failures** (bad data, schema mismatch): alert and stop
- **Partial failures**: individual tasks fail, pipeline continues, incomplete results are flagged

### Data Quality Gates
Bad data in = bad decisions out.
- Validate after each transformation
- Assert: count > 0, required columns not null, values in valid range
- Fail fast rather than propagate errors downstream

### Observability
When a job fails at 3 AM, you need data, not intuition.
- Structured logging (JSON format, not free text)
- Track: task name, status, record counts, duration
- Monitor trends: is data quality improving? Is performance degrading?

## Project Structure

```
├── dags/
│   └── etl_pipeline.py        # Main DAG definition
├── src/
│   ├── extract.py             # Read from source
│   ├── transform.py           # Spark transformations
│   ├── validate.py            # Data quality checks
│   └── load.py                # Write to target
├── tests/
│   ├── test_extract.py
│   ├── test_transform.py
│   └── test_integration.py
├── Dockerfile                 # Container image
├── docker-compose.yml         # Local Airflow
└── requirements.txt           # Python dependencies
```

## Running Locally

```bash
# Setup
docker-compose up -d
docker-compose logs airflow-webserver

# Access Airflow UI
# http://localhost:8080 (admin/airflow)

# Trigger a DAG run
airflow dags trigger -e 2026-05-20 etl_pipeline

# View logs
airflow logs etl_pipeline task_extract 2026-05-20
```

## Production Deployment

In production (AWS):
- Deploy Airflow on Managed Workflows for Apache Airflow (MWAA)
- Store code in S3 + version in GitHub
- Spark jobs run on EMR (Elastic MapReduce) clusters
- Secrets stored in AWS Secrets Manager
- Logs aggregated to CloudWatch

## Production Patterns Demonstrated

1. **Retries with backoff** — transient failures resolve themselves
2. **Idempotent operations** — safe to rerun without side effects
3. **Data quality validation** — assert before passing downstream
4. **Structured logging** — searchable, aggregatable logs
5. **Containerization** — same environment everywhere
6. **Monitoring & alerting** — know when things break

## Lessons Learned

**What works:**
- Separating orchestration (Airflow) from processing (Spark)
- Validating data at layer boundaries
- Structured logging from day one

**What I'd do differently:**
- Use dbt for transformations (more testable, versioned)
- Great Expectations for data quality (time-series validation)
- Incremental processing from the start (cheaper, faster)
- Feature store layer for ML pipelines (pre-aggregated features)

## Next Steps

- Add cost monitoring (track Spark job cost per run)
- Implement incremental processing (delta tables, partition pruning)
- Integrate dbt for transformation versioning
- Build data lineage tracking (source → transform → target)
- Add dynamic DAG generation (same logic for 100 tables)

---

**The point:** This pipeline doesn't just move data—it does so reliably, observably, and at scale. That's production-grade infrastructure.
