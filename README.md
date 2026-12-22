<a id="en"></a>

### Hi, I'm ZNSCCW 👋

**English** · [中文](#zh)

Backend & AI systems developer focused on **Java / Spring Cloud distributed architectures**, **production-minded RAG pipelines**, and **developer tooling**.

---

#### Open Source Contributions
- **[apache/hertzbeat](https://github.com/apache/hertzbeat)** *(Contributor)* — Collector & Manager bugfixes:
  - [#4706](https://github.com/apache/hertzbeat/pull/4706): Exclude RocketMQ system consumer groups before initializing `CountDownLatch` to eliminate 10s stalls *(Merged)*
  - [#4708](https://github.com/apache/hertzbeat/pull/4708): Fix escaped/unterminated quotes and `sql_mode` edge cases in R2DBC MySQL `SqlGuard` *(Merged)*
  - [#4825](https://github.com/apache/hertzbeat/pull/4825): Fix hash-ring wrap-around job migration in `ConsistentHash.addVirtualNode` *(Open)*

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

---

<a id="zh"></a>

### 你好，我是 ZNSCCW 👋

[English](#en) · **中文**

专注 **Java / Spring Cloud 分布式后端架构**、**工程化 RAG 检索生成链路** 与 **开发者效率工具**。

---

#### 开源贡献
- **[apache/hertzbeat](https://github.com/apache/hertzbeat)** *（Contributor）* — Collector 与 Manager 模块缺陷修复：
  - [#4706](https://github.com/apache/hertzbeat/pull/4706)：在初始化 `CountDownLatch` 前过滤 RocketMQ 系统消费组，消除采集固定卡死 10 秒的问题 *（Merged）*
  - [#4708](https://github.com/apache/hertzbeat/pull/4708)：修复 R2DBC MySQL `SqlGuard` 转义/未闭合引号与 `sql_mode` 边界缺陷并补齐集成测试 *（Merged）*
  - [#4825](https://github.com/apache/hertzbeat/pull/4825)：修复 `ConsistentHash.addVirtualNode` 一致性哈希环回绕时的任务迁移判定缺陷 *（Open）*

---

#### 代表项目

| 项目 | 核心亮点 | 技术栈 |
| :--- | :--- | :--- |
| **[ecommerce-platform](https://github.com/ZNSCCW/ecommerce-platform)** | Redis+Lua 高并发秒杀、Outbox `SKIP LOCKED` 租约栅栏、库存幂等流水与支付冲突自动退款、压测复盘，**186 项单元测试** + CI | Java 17 · Spring Cloud Alibaba · MySQL · Redis · RocketMQ |
| **[zhikeban-rag](https://github.com/ZNSCCW/zhikeban-rag)** | 手写混合检索（向量 + MySQL ngram BM25 → RRF）、真非缓冲流式 LLM 三级降级、反幻觉引用溯源，**371 项单元测试** + 真 MySQL 8.4 CI | Java 21 · Spring Boot 3.5 · MySQL 8.4 · Vue 3 |
| **[flowcraft](https://github.com/ZNSCCW/flowcraft)** *（开发中）* | 可视化 DAG 工作流编排引擎：Kahn 环检测、虚拟线程并行调度、只读 SpEL 沙箱、节点超时重试与断点续跑 | Java 21 · Spring Boot 3.5 · Vue Flow · TypeScript |
| **[creator-pulse-extension](https://github.com/ZNSCCW/creator-pulse-extension)** | 纯本地优先的 Manifest V3 多平台创作者数据监控插件，内置零代码可视化 DOM 点选器与零依赖 SVG 图表 | Manifest V3 · Vanilla JS · Shadow DOM · SVG |

---

#### 核心技术栈
- **后端与分布式**：Java 17/21、Spring Boot 3、Spring Cloud Alibaba、MyBatis-Plus、MySQL 8、Redis（Lua / Redisson）、RocketMQ、Flyway
- **AI 与检索**：混合 RAG（向量 + BM25/RRF）、流式 LLM 编排与降级、SpEL 沙箱、Elasticsearch
- **前端与工程化**：Vue 3、React、TypeScript、Vite、Docker Compose、GitHub Actions
