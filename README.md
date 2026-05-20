# 🔄 My First ETL Pipeline with Apache Airflow

![Airflow Success](airflow-dag-success.png)

![Apache Airflow](https://img.shields.io/badge/Tool-Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

## 📌 Project Overview
I just completed my first **Apache Airflow** project! 🎉

This is a simple but complete **ETL pipeline** that fetches data, processes it, and stores the result — all orchestrated beautifully with Airflow running in Docker.

---

## 🖼️ DAG Graph View - Successful Run

![Airflow DAG Graph View](airflow-dag-success.png)

> All three tasks (fetch_data → process_data → store_data) completed successfully ✅

---

## 🔍 What I Built

- **DAG Name**: `simple_etl_dag`
- **3 Tasks** with proper dependencies using `>>`
- **Docker** setup for Airflow
- Full monitoring in Airflow UI

### Tasks Breakdown:
| Task | What it does |
|------|--------------|
| fetch_data | Simulates pulling raw data |
| process_data | Cleans and transforms data |
| store_data | Loads clean data into warehouse |

---

## 💭 My Reflection

**1. Purpose of each task?**  
`fetch_data` brings in the raw data, `process_data` cleans and transforms it, and `store_data` saves the final result — a classic ETL flow.

**2. How does Airflow ensure order?**  
Using the `>>` operator. It’s so clean and powerful — Airflow automatically waits for each task to finish successfully before starting the next one.

**3. How to add data validation?**  
I would add a `validate_data` task between process and store. If the data fails validation, the pipeline stops — protecting downstream systems from bad data.

---

## 🚀 How to Run It
```bash
docker run -d -p 8080:8080 --name airflow -e LOAD_EX=n apache/airflow:2.12.0 standalone
docker cp simple_dag.py airflow:/opt/airflow/dags/
