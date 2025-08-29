# Dockerized Stock Data Pipeline with Airflow

## Objective
Automate fetching, parsing, and storing daily stock market data (AAPL, MSFT, GOOGL) into PostgreSQL using a Dockerized Airflow pipeline.

---

## Features
- Fetches daily stock data from Yahoo Finance.
- Stores data in PostgreSQL with duplicate handling.
- Robust error handling for missing or empty data.
- Fully Dockerized for easy deployment.

---

## Project Structure
dags/
├── stock_data_dag.py # Airflow DAG
└── fetch_and_store.py # Python functions for fetching and storing data
docker-compose.yml # Docker Compose setup
logs/ # Airflow logs
requirements.txt # Python dependencies
plugins/ # Optional Airflow plugins



---

## Setup & Run
1. Start Docker Compose:
docker-compose up -d
Access Airflow Web UI: http://localhost:8081
Username: admin | Password: admin

Unpause and trigger the DAG stock_data_pipeline.

Check PostgreSQL data:
docker exec -it stock-data-pipeline-postgres-1 psql -U airflow -d airflow
SELECT * FROM stock_data ORDER BY date DESC LIMIT 10;
Environment Variables
POSTGRES_HOST, POSTGRES_PORT, POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD
# Dockerized-Data-Pipeline-with-Airflow-DagsterObjective
