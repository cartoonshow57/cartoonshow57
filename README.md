Hi, I'm Lakshya 👋
Backend and data engineer in Delhi NCR. I build Java services on PostgreSQL, and I spent two years running terabyte-scale Spark and Airflow pipelines as a data engineer at Jio. M.Tech in Computer Technology from IIT Delhi, GATE CSE 2024 AIR 370.

Looking for: Backend (Java), SDE and Data Engineering roles, in Delhi NCR or remote.

⭐ Featured: Task Engine
A distributed task queue in Java 25, Spring Boot and PostgreSQL that survives crashed workers.

Workers claim tasks with SELECT ... FOR UPDATE SKIP LOCKED, hold them with leases and heartbeats, and a recovery job requeues work from dead workers.
Retries with exponential backoff, a DEAD state, idempotency keys, delayed and prioritised tasks, Micrometer metrics.
62 tests on a real PostgreSQL via Testcontainers, including 8 workers racing for 200 tasks, with CI on every push.
Load-tested at ~50 tasks/s on one worker and 95 on four, and traced the bottleneck to commit fsync. Found a claim-query slowdown with EXPLAIN ANALYZE and documented the fix.
Also
Microservices URL shortener: two FastAPI services on Redis behind Nginx, with Docker Compose, Prometheus and Grafana, and GitHub Actions CI/CD to Azure.
LLVM backend for a SIMT GPU (M.Tech thesis): RISC-style ISA for a custom 32-bit GPU, a new LLVM backend with SelectionDAG instruction selection, and a runtime simulator.
xv6 kernel work (C): new system calls, a priority-boosting scheduler, and kernel signal handling.
Stack
Java · Spring Boot · PostgreSQL · Redis · Docker · Nginx · Testcontainers · Python · FastAPI · SQL · PySpark · Hive · HDFS · Airflow · GitHub Actions

📫 LinkedIn · lakshya.kharayat448@outlook.com
