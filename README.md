### Hi, I'm ZNSCCW 👋

Backend & AI systems developer focused on **Java / Spring Cloud distributed architectures**, **production-minded RAG pipelines**, and **developer tooling**.

---

#### Open Source Contributions
- **[apache/hertzbeat](https://github.com/apache/hertzbeat)** — Collector bugfixes:
  - [#4708](https://github.com/apache/hertzbeat/pull/4708): Fix escaped and unterminated quote handling in R2DBC MySQL `SqlGuard` *(Approved)*
  - [#4706](https://github.com/apache/hertzbeat/pull/4706): Exclude RocketMQ system consumer groups before initializing `CountDownLatch` to eliminate 10s stalls

---

#### Featured Projects

| Project | Highlights | Stack |
| :--- | :--- | :--- |
| **[ecommerce-platform](https://github.com/ZNSCCW/ecommerce-platform)** | Redis+Lua seckill, Outbox lease fencing (`SKIP LOCKED`), idempotent stock log & payment conflict auto-refund, load test benchmarks, **186 unit tests** + CI | Java 17 · Spring Cloud Alibaba · MySQL · Redis · RocketMQ |
| **[zhikeban-rag](https://github.com/ZNSCCW/zhikeban-rag)** | Hand-written hybrid retrieval (Vector + MySQL ngram BM25 → RRF), true streaming LLM fallback chain, citation grounding, **371 unit tests** + MySQL 8.4 CI | Java 21 · Spring Boot 3.5 · MySQL 8.4 · Vue 3 |
| **[flowcraft](https://github.com/ZNSCCW/flowcraft)** *(WIP)* | Visual DAG workflow engine with Kahn cycle detection, virtual-thread parallel scheduling, read-only SpEL sandbox, retry & checkpoint resume | Java 21 · Spring Boot 3.5 · Vue Flow · TypeScript |
| **[creator-pulse-extension](https://github.com/ZNSCCW/creator-pulse-extension)** | Local-first MV3 browser extension for multi-platform creator analytics with a zero-code visual DOM picker and zero-dependency SVG charts | Manifest V3 · Vanilla JS · Shadow DOM · SVG |

---

#### Core Stack
- **Backend & Distributed**: Java 17/21, Spring Boot 3, Spring Cloud Alibaba, MyBatis-Plus, MySQL 8, Redis (Lua / Redisson), RocketMQ, Flyway
- **AI & Search**: Hybrid RAG (Vector + BM25/RRF), Streaming LLM Orchestration, SpEL Sandboxing, Elasticsearch
- **Frontend & Tooling**: Vue 3, React, TypeScript, Vite, Docker Compose, GitHub Actions
