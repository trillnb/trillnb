**English** · [Русский](./README.ru.md)

# Mikhail Makarov (`trillnb`)

**AI Product Builder · Applied AI & Agent Harness Engineer**

I build production-grade AI systems, agent harnesses, and end-to-end software products — from market research and Phase-0 empirical benchmarks to deterministic backends, interfaces, CI/E2E tests, and live deployment.

**Core engineering principle:** *models reason and explain; deterministic code computes, validates, and enforces boundaries.*

---

## Selected Case Studies

Most of my recent production and client work lives in private repositories. Full architectural breakdowns, Mermaid diagrams, sanitized ADRs, and empirical benchmarks are published in **[`trillnb/case-studies`](https://github.com/trillnb/case-studies)**:

| Project | Role & Focus | Key Engineering Highlights | Breakdown |
|---|---|---|---|
| **RU Market AI** *(private)* | Applied AI / Harness Engineering | Deterministic Python + real-time **Gemini Live** voice + 6-role **xAI Grok** research DAG (`4 readers → skeptic → chief`); snapshot-pinned tool protocol with render ACK & bounded read-recovery; PostgreSQL `pgqueuer` durable jobs; **246 pytest + 48 Playwright E2E** green in CI | [EN](https://github.com/trillnb/case-studies/blob/main/cases/en/01-ru-market-ai-harness.md) · [RU](https://github.com/trillnb/case-studies/blob/main/cases/ru/01-ru-market-ai-harness.md) |
| **Dictor** *(private)* | Local AI & Systems Engineering | Privacy-first macOS voice dictation on **8 GB M1** (`whisper.cpp` + Metal, zero cloud calls); Phase-0 benchmarks disproved 6/10 assumptions; fixed-chunk silence-cut streaming cut 33s wait from **9.2s → ~3s**; native AX API + atomic codesigned installs; **296 autotests** | [EN](https://github.com/trillnb/case-studies/blob/main/cases/en/02-dictor-local-voice-ai.md) · [RU](https://github.com/trillnb/case-studies/blob/main/cases/ru/02-dictor-local-voice-ai.md) |
| **RACK** *(private)* | AI Product Builder (Fullstack) | Program-first Telegram Mini App built from competitor audit → 7-type polymorphic JSONB spec → React/TS **Dexie local-first** app + FastAPI/PostgreSQL; live production telemetry audit uncovered onboarding drop-off & empty-session bug → full retention pivot | [EN](https://github.com/trillnb/case-studies/blob/main/cases/en/03-rack-product-lifecycle.md) · [RU](https://github.com/trillnb/case-studies/blob/main/cases/ru/03-rack-product-lifecycle.md) |
| **One-of-One Vintage Commerce** *(private)* | Product & Backend Architecture | Dual-channel **Telegram Mini App + Web** on one FastAPI/PostgreSQL core (`initData` + cookie auth, multi-tenant, 4-tier RBAC, `SELECT FOR UPDATE` 1-of-1 stock lock); LQIP + WebP persistent image pipeline; **69 tests** + SMB/white-label unit economics | [EN](https://github.com/trillnb/case-studies/blob/main/cases/en/04-vintage-commerce-platform.md) · [RU](https://github.com/trillnb/case-studies/blob/main/cases/ru/04-vintage-commerce-platform.md) |
| **HITL Automation Pipelines** *(private)* | Automation & Reliability | Two B2B ingestion systems (**889 Lead Aggregator** + **Classifieds Price Radar**): strict Human-in-the-Loop (zero spam), controlled anti-bot A/B/C experiments, `robots.txt`-compliant two-tier scraping (**700–900 → 25–60 req/day**), HTML fixture tests | [EN](https://github.com/trillnb/case-studies/blob/main/cases/en/05-hitl-automation-pipelines.md) · [RU](https://github.com/trillnb/case-studies/blob/main/cases/ru/05-hitl-automation-pipelines.md) |
| **[Entropy](https://github.com/trillnb/entropy)** *(public)* | Agentic Systems | Autonomous prediction-market & crypto research/trading agent (`Polymarket`, `Kalshi`, `ccxt`, WebSockets) powered by a two-layer **Claude (Anthropic)** analytical engine and backtesting harness | [Repo](https://github.com/trillnb/entropy) |

---

## How I Work

```mermaid
flowchart LR
    A["1. Phase-0 Recon<br/>Benchmarks & Data Gates"] --> B["2. Architecture & ADRs<br/>Deterministic Contracts"]
    B --> C["3. AI-Accelerated Build<br/>Harness + Fullstack + UI"]
    C --> D["4. Verification<br/>Unit, Real-DB, E2E, CI"]
    D --> E["5. Live Audit<br/>Telemetry & Retention Pivot"]
```

* **Measure before coding:** Every non-trivial system starts with an empirical Phase-0 gate (`E0-REPORT` / `PHASE0_ACCEPTANCE`). If a data source, model, or assumption fails the gate, the architecture adapts immediately instead of hiding failure behind mocks.
* **Harness over raw prompts:** Deterministic math (`Decimal`, SQL invariants, typed contracts), explicit `insufficient_data` / `stale` states, bounded retries, budget reservation before paid LLM calls, and human-in-the-loop checkpoints.
* **Product-to-production ownership:** I pair AI coding agents with strict specs (`TZ.md`, `PRODUCT.md`, `ADR`, `CLAUDE.md`) to ship complete systems — from UX and design tokens to Docker/Nginx ops, backups, and post-launch retention analysis.

---

## Technical Stack

* **Applied AI & Agent Systems:** Anthropic Claude API, Google Gemini Live API (WSS real-time voice), xAI Grok Responses API, `whisper.cpp` (Metal), Agent Harnesses, Bounded Read-Recovery, Human-in-the-Loop Workflows, Structured Outputs, Evals & Benchmarks
* **Backend & Data:** Python 3.12, FastAPI, SQLAlchemy 2.0 (async), PostgreSQL (`pgqueuer`, `asyncpg`, `psycopg`, `JSONB`, Alembic), SQLite, Pydantic v2, `aiogram 3`, `APScheduler`, `httpx`, `aiohttp`, WebSockets
* **Frontend & Product:** TypeScript, React 18, Vite, Zustand, Dexie (IndexedDB local-first), PWA, Telegram Mini Apps (`initData`), CSS Design Systems
* **Automation, Testing & Ops:** Playwright (E2E & browser automation), `pytest` / `pytest-asyncio`, `vitest`, `ruff`, Docker Compose, Nginx, GitHub Actions CI, Tailscale Funnel, macOS Native APIs (`Quartz` / `AX API` / codesigning)

---

## Open to Opportunities

Open to **AI Product Builder**, **Applied AI / Agent Harness Engineer**, **Forward Deployed AI Engineer**, and technical **AI Product Manager** roles (product startups, AI-native teams, or high-impact B2B engineering).

* **Case Studies & Architecture Docs:** [github.com/trillnb/case-studies](https://github.com/trillnb/case-studies)
* **Public Code:** [github.com/trillnb](https://github.com/trillnb?tab=repositories)
