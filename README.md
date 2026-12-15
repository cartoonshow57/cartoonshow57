<h1 align="center">Hi, I'm Lakshya 👋</h1>

<p align="center">
  <b>Backend & Data Engineer</b> · Java · Spring Boot · PostgreSQL · Spark · Airflow<br>
  M.Tech (Computer Technology), <b>IIT Delhi</b> · GATE CSE 2024 <b>AIR 370</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/lakshya-kharayat"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:lakshya.kharayat448@outlook.com"><img src="https://img.shields.io/badge/Email-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open%20to-Backend%20%7C%20SDE%20%7C%20Data%20Eng-2ea44f?style=for-the-badge" alt="Open to roles">
  <img src="https://img.shields.io/badge/Delhi%20NCR%20%2F%20Remote-555?style=for-the-badge" alt="Location">
</p>

---

### 🧭 About me

- 🛠️ I build **backend systems in Java** that stay correct under concurrency and failure.
- 📊 **2 years as a Data Engineer at Jio**: terabyte-scale pipelines on HDFS with **PySpark, Hive and Airflow**, with KPIs defined in SQL and shipped through CI/CD.
- 🎓 **IIT Delhi M.Tech**, with a systems background: my thesis was on LLVM code generation for a custom SIMT GPU, and I modified the xv6 kernel (scheduler, signals and system calls).

---

### ⭐ Featured project

#### [Task Engine](https://github.com/cartoonshow57/task-engine): a distributed task queue that survives crashed workers

`Java 25` `Spring Boot` `PostgreSQL` `Testcontainers` `GitHub Actions`

| | |
|---|---|
| 🔒 **Exactly one owner per task** | Workers claim tasks with `FOR UPDATE SKIP LOCKED`. 8 workers racing for 200 tasks never double-claim. |
| 💥 **Crash recovery** | Leases and heartbeats. After a `kill -9` mid-task, the task is requeued and finishes on the next attempt. |
| 🔁 **Safe retries** | Exponential backoff, a `DEAD` state, and idempotency keys enforced by a unique index. |
| ⚡ **Measured** | ~50 tasks/s on 1 worker and 95 on 4. Bottleneck traced to commit fsync. Used `EXPLAIN ANALYZE` to find a claim-query slowdown. |
| ✅ **Tested** | 62 tests against a real PostgreSQL. Breaking `SKIP LOCKED` on purpose makes them fail. |

---

### 🧩 Also built

- **[Microservices URL shortener](https://github.com/cartoonshow57/cloud-microservices-url-shortener)**: two FastAPI services on Redis behind Nginx, with rate limiting, Prometheus + Grafana, wrk load tests and GitHub Actions CI/CD to an Azure VM.

---

### 🧰 Tech stack

**Backend**<br>
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**Data**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Apache Hive](https://img.shields.io/badge/Hive-FDEE21?style=flat-square&logo=apachehive&logoColor=black)
![Hadoop](https://img.shields.io/badge/HDFS-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black)

**DevOps & tools**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
