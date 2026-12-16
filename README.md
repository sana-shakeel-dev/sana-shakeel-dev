## Sana Shakeel

**Python backend + applied AI engineering.** I work on the layer underneath the
model: rate limiting, durable queues, authentication, scheduling, provider
routing, caching, and guardrails for generated SQL.

Most of what makes an AI feature survive contact with production isn't the
model. It's whether the queue redelivers, whether the scheduler fires once
instead of twice across a failover, whether a threshold means what the policy
document says it means, and whether a generated query can be trusted to run.
That's the work I like.

---

### How I work

**Benchmarks before claims.** Every repo below has a `benchmarks/` script that
produces the numbers in its README. Several of them contradicted what I'd
written, and in each case I kept the measurement and rewrote the claim — those
are called out in the READMEs rather than quietly fixed.

**Standard library where it fits.** Nine of the ten have zero runtime
dependencies. Not minimalism for its own sake: it keeps the interesting part —
the index, the lock ordering, the retry policy — visible instead of delegated.

**Tests that would fail if the code were wrong.** 889 of them, with the
property-style and adversarial cases carrying their weight. CI runs on Python
3.10, 3.11 and 3.12.

---

### Projects

| Repo | What it does | What measuring it showed |
|---|---|---|
| **[sql-copilot](https://github.com/sana-shakeel-dev/sql-copilot)** | Guardrails for LLM-generated SQL: lexer, statement allowlist, plan costing, SQLite authorizer | `WITH v AS (SELECT 1) DELETE FROM users` is valid SQLite. Naive guards admit 2–11 of 13 attacks; this one admits 0 and refuses 0 safe queries |
| **[moderation-api](https://github.com/sana-shakeel-dev/moderation-api)** | Score calibration, threshold selection, versioned policy table, human-review routing | Content scoring 0.80+ is a real violation 93.4% of the time — "block at 0.80" does not mean what its author thought |
| **[llm-router](https://github.com/sana-shakeel-dev/llm-router)** | Model routing with fallback, per-tenant cost budgets, stampede-safe cache | Cheapest-first vs best-first on identical traffic: **$2.61 against $69.68** |
| **[embedding-cache](https://github.com/sana-shakeel-dev/embedding-cache)** | Content addressing, request coalescing, int8 quantization, cost-aware eviction | Batching turned 2,001 provider calls into 5; int8 cut memory 75%; cost-aware eviction re-embeds ~20% fewer tokens at the same hit rate |
| **[task-queue](https://github.com/sana-shakeel-dev/task-queue)** | At-least-once job queue on SQLite: visibility timeouts, idempotency keys, dead-lettering | The claim query was quadratic. A partial index on `(queue, visible_at)` took it from **331 to 8,178 jobs/sec** |
| **[auth-service](https://github.com/sana-shakeel-dev/auth-service)** | JWT access tokens, rotating refresh tokens, reuse detection, PBKDF2 | A local session lookup is **5.4× faster** than verifying a JWT. "Stateless is faster" is false at single-datacentre scale |
| **[job-scheduler](https://github.com/sana-shakeel-dev/job-scheduler)** | Cron parsing with DST handling, leader election by lease with fencing tokens | Failover gap equals the lease TTL exactly. A 24h outage replays 0, 1 or 10 runs depending on the misfire policy — a choice, not a default |
| **[webhook-delivery](https://github.com/sana-shakeel-dev/webhook-delivery)** | Signed delivery, exponential backoff with full jitter, ordered streams | Full jitter cuts peak retry load **5×**. Ordered delivery costs **11×** tail latency — worth knowing before promising it |
| **[upload-service](https://github.com/sana-shakeel-dev/upload-service)** | Resumable chunked uploads, atomic publish, per-chunk integrity | 8 MiB chunks move **40×** faster than 64 KiB. Integrity checking is 66% of a local upload and 4.7% of a real network one |
| **[fastapi-gateway](https://github.com/sana-shakeel-dev/fastapi-gateway)** | Per-tenant rate limiting, rolling-window circuit breaker, HMAC request signing | A fixed window admits **2× the limit** across a window edge. A sliding window doesn't, and costs 768k checks/sec to say so |

---

### Stack

`Python` · `FastAPI` · `asyncio` · `SQLite` · `PostgreSQL` · `Redis` · `pytest`
· `ruff` · `GitHub Actions` · `Docker`

Working areas: API design, concurrency and locking, idempotency and exactly-once
semantics, retry and backoff policy, observability, LLM serving cost control,
RAG retrieval plumbing, trust-and-safety decision systems.

---

### Get in touch

[LinkedIn](https://www.linkedin.com/in/sana-shakeel-715766456) · open to backend
and applied-AI engineering roles.
