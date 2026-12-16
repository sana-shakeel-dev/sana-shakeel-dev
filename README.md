<div align="center">

# Sana Shakeel

**Python backend engineer.**<br>
Queues, schedulers, auth, rate limiting, and the plumbing that sits around LLM features.

<br>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-261230?style=flat-square&logo=ruff&logoColor=D7FF64)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sana-shakeel-715766456)

</div>

---

### What I work on

Most of what makes an AI feature survive production isn't the model. It's
whether the queue redelivers, whether the scheduler fires once rather than twice
across a failover, whether a threshold means what the policy document says it
means, and whether a generated query can be trusted to run.

The repos below are where I've worked those problems out properly. Each one has
tests and a benchmark script, and the README quotes numbers from that script
instead of adjectives.

### Applied AI

| Project | | What measuring it showed |
|---|---|---|
| **[sql-copilot](https://github.com/sana-shakeel-dev/sql-copilot)** | Guardrails for LLM-generated SQL: lexer, statement allowlist, plan costing, SQLite authorizer | `WITH v AS (SELECT 1) DELETE FROM users` is valid SQLite. The naive guards admit 2–11 of 13 attacks; this one admits 0, and refuses none of the 10 safe queries |
| **[moderation-api](https://github.com/sana-shakeel-dev/moderation-api)** | Score calibration, threshold selection, versioned policy table, human-review routing | Content scoring 0.80+ is a real violation 93.4% of the time, so "block at 0.80" does not mean what whoever wrote it thought |
| **[llm-router](https://github.com/sana-shakeel-dev/llm-router)** | Model routing with fallback, per-tenant cost budgets, stampede-safe cache | Cheapest-first against best-first on identical traffic: \$2.61 vs \$69.68 |
| **[embedding-cache](https://github.com/sana-shakeel-dev/embedding-cache)** | Content addressing, request coalescing, int8 quantization, cost-aware eviction | Batching turned 2,001 provider calls into 5. int8 cut memory 75%; cost-aware eviction re-embeds ~20% fewer tokens at the same hit rate |

### Backend infrastructure

| Project | | What measuring it showed |
|---|---|---|
| **[task-queue](https://github.com/sana-shakeel-dev/task-queue)** | At-least-once job queue on SQLite: visibility timeouts, idempotency keys, dead-lettering | The claim query was quadratic. One partial index on `(queue, visible_at)` took it from 331 to 8,178 jobs/sec |
| **[auth-service](https://github.com/sana-shakeel-dev/auth-service)** | JWT access tokens, rotating refresh tokens, reuse detection, PBKDF2 | A local session lookup is 5.4× faster than verifying a JWT, so "stateless is faster" is false at single-datacentre scale |
| **[job-scheduler](https://github.com/sana-shakeel-dev/job-scheduler)** | Cron parsing with DST handling, leader election by lease with fencing tokens | The failover gap equals the lease TTL exactly. A 24h outage replays 0, 1 or 10 runs depending on the misfire policy, which should be a decision rather than a default |
| **[webhook-delivery](https://github.com/sana-shakeel-dev/webhook-delivery)** | Signed delivery, exponential backoff with full jitter, ordered streams | Full jitter cuts peak retry load 5×. Ordered delivery costs 11× tail latency, which is worth knowing before you promise it |
| **[upload-service](https://github.com/sana-shakeel-dev/upload-service)** | Resumable chunked uploads, atomic publish, per-chunk integrity | 8 MiB chunks move 40× faster than 64 KiB. Integrity checking is 66% of a local upload and 4.7% of a real network one |
| **[fastapi-gateway](https://github.com/sana-shakeel-dev/fastapi-gateway)** | Per-tenant rate limiting, rolling-window circuit breaker, HMAC request signing | A fixed window admits 2× the limit across a window edge. A sliding window doesn't, at 768k checks/sec |

<details>
<summary><b>Why there's a benchmarks/ folder in every one of them</b></summary>

<br>

Writing those scripts is the most effective bug-finding tool I have. The
quadratic queue claim, a scheduler that stalled behind an ordered head, an
upload service that published a corrupt object before verifying it, a cost
estimator reading table aliases instead of table names: all of those came out of
a benchmark or a test, not a code review.

Three times the measurement contradicted something I had already written in a
README. The measurement won, and the corrected claim is still in the file with a
note about what changed.

</details>

### Also comfortable with

API design, concurrency and locking, idempotency and exactly-once semantics,
retry and backoff policy, observability, LLM serving cost control, RAG retrieval
plumbing, trust-and-safety decision systems.

<br>

Open to backend and applied-AI engineering roles.
[LinkedIn](https://www.linkedin.com/in/sana-shakeel-715766456)
