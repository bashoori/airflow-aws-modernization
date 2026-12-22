# Airflow + AWS S3 Pipeline

A small practice project. A daily Airflow DAG pulls product data from a sample API,
adds a price with tax column using pandas, and uploads the result to AWS S3.

## What it includes
- Airflow DAG with extract, transform and load tasks
- Two automatic retries, three minutes apart
- Task logging
- Docker Compose setup for running Airflow locally
- A Redshift table script (the DAG doesn't load Redshift yet)

## Run it
1. Copy `.env.example` to `.env` and add your AWS values.
2. Run `docker compose -f docker/docker-compose.yml up -d`
3. Open http://localhost:8080 (user `airflow`, password `airflow`)
4. Run `legacy_to_airflow_dag`
