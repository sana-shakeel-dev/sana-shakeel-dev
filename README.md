<div align="center">

# Sana Shakeel

### Python Backend&nbsp; ·&nbsp; Applied AI Engineering

**I build the layer underneath the model — the part that has to not fail.**

<br>

![Projects](https://img.shields.io/badge/projects-10-58A6FF?style=for-the-badge&labelColor=161B22)
![Tests](https://img.shields.io/badge/tests-889_passing-3FB950?style=for-the-badge&labelColor=161B22)
![CI](https://img.shields.io/badge/CI-10%2F10_green-3FB950?style=for-the-badge&labelColor=161B22)
![Runtime deps](https://img.shields.io/badge/runtime_deps-0-A371F7?style=for-the-badge&labelColor=161B22)

<br>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![asyncio](https://img.shields.io/badge/asyncio-306998?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-261230?style=flat-square&logo=ruff&logoColor=D7FF64)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

<br>

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sana-shakeel-715766456)

</div>

---

## 🔭 &nbsp;What I work on

Most of what makes an AI feature survive contact with production isn't the
model. It's whether the queue redelivers. Whether the scheduler fires **once**
instead of twice across a failover. Whether a threshold means what the policy
document says it means. Whether a generated query can be trusted to run.

That's the work I like — rate limiting, durable queues, authentication,
scheduling, provider routing, caching, and guardrails for generated SQL.

---

## 🧪 &nbsp;How I work

> **Benchmarks before claims.**
> Every repo has a `benchmarks/` script that produces the numbers in its README.
> Several of them contradicted what I'd written — and in each case I kept the
> measurement and rewrote the claim. Those are called out in the READMEs, not
> quietly fixed.

> **Standard library where it fits.**
> Nine of the ten have zero runtime dependencies. Not minimalism for its own
> sake: it keeps the interesting part — the index, the lock ordering, the retry
> policy — visible instead of delegated.

> **Tests that would fail if the code were wrong.**
> 889 of them, with the property-style and adversarial cases carrying their
> weight. CI runs on Python 3.10, 3.11 and 3.12.

---

## 🤖 &nbsp;Applied AI

| | Project | What measuring it showed |
|:--:|---|---|
| 🛡️ | **[sql-copilot](https://github.com/sana-shakeel-dev/sql-copilot)**<br><sub>Guardrails for LLM-generated SQL — lexer, statement allowlist, plan costing, SQLite authorizer</sub> | `WITH v AS (SELECT 1) DELETE FROM users` is **valid SQLite**. Naive guards admit 2–11 of 13 attacks; this one admits **0** and refuses **0** safe queries |
| ⚖️ | **[moderation-api](https://github.com/sana-shakeel-dev/moderation-api)**<br><sub>Score calibration, threshold selection, versioned policy table, human-review routing</sub> | Content scoring 0.80+ is a real violation **93.4%** of the time — "block at 0.80" does not mean what its author thought |
| 🔀 | **[llm-router](https://github.com/sana-shakeel-dev/llm-router)**<br><sub>Model routing with fallback, per-tenant cost budgets, stampede-safe cache</sub> | Cheapest-first vs best-first on identical traffic: **\$2.61 against \$69.68** |
| 🧠 | **[embedding-cache](https://github.com/sana-shakeel-dev/embedding-cache)**<br><sub>Content addressing, request coalescing, int8 quantization, cost-aware eviction</sub> | Batching turned **2,001 provider calls into 5**. int8 cut memory 75%; cost-aware eviction re-embeds ~20% fewer tokens at the same hit rate |

---

## ⚙️ &nbsp;Backend infrastructure

| | Project | What measuring it showed |
|:--:|---|---|
| 📬 | **[task-queue](https://github.com/sana-shakeel-dev/task-queue)**<br><sub>At-least-once job queue on SQLite — visibility timeouts, idempotency keys, dead-lettering</sub> | The claim query was **quadratic**. One partial index on `(queue, visible_at)` took it from **331 → 8,178 jobs/sec** |
| 🔐 | **[auth-service](https://github.com/sana-shakeel-dev/auth-service)**<br><sub>JWT access tokens, rotating refresh tokens, reuse detection, PBKDF2</sub> | A local session lookup is **5.4× faster** than verifying a JWT. "Stateless is faster" is false at single-datacentre scale |
| ⏰ | **[job-scheduler](https://github.com/sana-shakeel-dev/job-scheduler)**<br><sub>Cron parsing with DST handling, leader election by lease with fencing tokens</sub> | Failover gap equals the lease TTL **exactly**. A 24h outage replays 0, 1 or 10 runs depending on the misfire policy — a choice, not a default |
| 📨 | **[webhook-delivery](https://github.com/sana-shakeel-dev/webhook-delivery)**<br><sub>Signed delivery, exponential backoff with full jitter, ordered streams</sub> | Full jitter cuts peak retry load **5×**. Ordered delivery costs **11× tail latency** — worth knowing before promising it |
| 📤 | **[upload-service](https://github.com/sana-shakeel-dev/upload-service)**<br><sub>Resumable chunked uploads, atomic publish, per-chunk integrity</sub> | 8 MiB chunks move **40× faster** than 64 KiB. Integrity checking is 66% of a local upload and 4.7% of a real network one |
| 🚦 | **[fastapi-gateway](https://github.com/sana-shakeel-dev/fastapi-gateway)**<br><sub>Per-tenant rate limiting, rolling-window circuit breaker, HMAC request signing</sub> | A fixed window admits **2× the limit** across a window edge. A sliding window doesn't — and costs 768k checks/sec to say so |

---

<details>
<summary><b>🔍 &nbsp;Why every repo has a <code>benchmarks/</code> folder</b></summary>

<br>

A README that says "fast" is worth nothing. A README that says *331 → 8,178
jobs/sec, here is the script* is worth reading, and it can be checked.

Writing those scripts is also the single most effective bug-finding tool I have.
The quadratic queue claim, a scheduler that stalled behind an ordered head, an
upload service that published a corrupt object *before* verifying it, a query
planner that was estimating costs from table aliases instead of table names —
every one of those came out of a benchmark or a test, not a code review.

Three times a measurement contradicted something I had already written down. The
measurement won each time, and the corrected claim is in the README with the
reason it changed.

</details>

---

## 🧰 &nbsp;Working areas

`API design` · `concurrency and locking` · `idempotency and exactly-once semantics`
· `retry and backoff policy` · `observability` · `LLM serving cost control`
· `RAG retrieval plumbing` · `trust-and-safety decision systems`

---

<div align="center">

**Open to backend and applied-AI engineering roles.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sana-shakeel-715766456)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/sana-shakeel-dev)

</div>
