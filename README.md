# Zelong Gong (龚泽龙)

Computer Science Undergraduate at **Beijing University of Posts and Telecommunications (BUPT)** (2023 – 2027).  
Focused on **Java Backend & Distributed Systems**, **Database Performance Engineering**, and **AI Agent Systems**.

- **Email**: n1ko205964@gmail.com
- **Location**: Beijing, China

---

## Technical Focus

- **Languages & Core**: Java (JVM, JUC, Reflection), C++, Python, TypeScript
- **Backend & Microservices**: Spring Boot 3, Spring MVC, MyBatis-Plus, Spring Cloud Alibaba (Nacos, Gateway, OpenFeign, Sentinel), Nginx
- **Storage & Middleware**: MySQL (Transactions, Indexing), SQL Server, Redis / Redisson (Distributed Locks, Lua Atomic Scripts), RocketMQ, Elasticsearch
- **AI & Agent Engineering**: Multi-Agent Orchestration (Supervisor / Verifier), Budgeted Agent Runtime (Schema Validation, RBAC, Idempotency, Audit), Human-in-the-Loop Workflows, Trace & Offline Evaluation
- **Frontend & Tooling**: Vue 3, Vite, Pinia, Element Plus, Playwright, JUnit 5, Pytest

---

## Selected Public Repositories

| Repository | Stack | Summary |
| :--- | :--- | :--- |
| **[OMS](https://github.com/n1komaker/OMS)** | Java 17 · Spring Boot 3 · MyBatis-Plus · Vue 3 · SQL Server | TPC-H (OLAP) & TPC-C (OLTP) e-commerce benchmark and management platform. Includes columnstore indexing, physical partitioning, isolation-level verification, and automated test suites (**1,500+ tpmC**, **12ms** New-Order latency, **85%+** test coverage). |
| **[haobangshou](https://github.com/n1komaker/haobangshou)** | Java 17 · Spring Boot 3 · MyBatis-Plus · Vue 3 · MySQL · ECharts | Full-stack urban mutual-aid platform implementing demand publishing, matching, dual-confirmation fulfillment, reputation scoring, JWT/BCrypt auth, RBAC administration, and monthly analytics. |
| **[DSLbot](https://github.com/n1komaker/DSLbot)** | Python · Lark · GLM-4 · Flask · SQLite · Pytest | Declarative dialogue state-machine DSL engine parsed via LALR grammar, supporting embedded SQL execution, LLM-based zero-shot intent routing, hot-swappable scripts, and mock-driven automated tests. |
| **[point_transformer](https://github.com/n1komaker/point_transformer)** | Python · PyTorch | Point Transformer engineering pipeline on ModelNet40 with staged training, class-balanced sampling, FPS-first multi-view voting, and lightweight MLP expert fusion (**OA 92.34% / mAcc 90.18%**). |

---

## Recent System Engineering Work

- **Distributed Microservice E-Commerce Platform**: Built with Spring Cloud Alibaba (Nacos, Gateway, OpenFeign, Sentinel), Redis/Redisson, RocketMQ, and Elasticsearch. Addressed idempotent order submission (Redis + Lua), multi-warehouse SKU locking with local transactions, flash-sale concurrency control (Redisson + semaphore + async MQ), and nested SKU attribute search.
- **Semiconductor Multi-Agent Research & QA Platform**: Designed a Supervisor/Verifier multi-agent architecture with a budgeted Agent Runtime (tool schema validation, permission checks, timeout/retry/idempotency, audit logging), persistent state with human-in-the-loop approval for high-risk writes, citation verification, and offline evaluation pipelines.
