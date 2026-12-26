[English](./README.md) · **Русский**

# Михаил Макаров (`trillnb`)

**AI Product Builder · Applied AI & Agent Harness Engineer**

Проектирую и довожу до продакшена прикладные ИИ-системы, агентские харнесы и полноценные цифровые продукты — от анализа рынка и замеров нулевой фазы (Phase-0) до детерминированных бэкендов, интерфейсов, автотестов в CI и анализа живых пользователей.

**Главный инженерный принцип:** *модели рассуждают и объясняют; детерминированный код считает, валидирует и держит границы системы.*

---

## Ключевые кейсы

Большая часть последних продуктовых и коммерческих проектов находится в приватных репозиториях. Полные архитектурные разборы, Mermaid-диаграммы, обезличенные ADR и реальные замеры собраны в публичной витрине **[`trillnb/case-studies`](https://github.com/trillnb/case-studies/blob/main/README.ru.md)**:

| Проект | Фокус | Ключевые инженерные решения | Разбор |
|---|---|---|---|
| **RU Market AI** *(private)* | Applied AI / Harness Engineering | Детерминированный Python + живой голос **Gemini Live** + 6-ролевой граф **xAI Grok** (`4 readers → skeptic → chief`); привязка инструментов к неизменяемому snapshot с render ACK и bounded read-recovery; durable jobs на PostgreSQL `pgqueuer`; **246 pytest + 48 Playwright E2E** в CI | [RU](https://github.com/trillnb/case-studies/blob/main/cases/ru/01-ru-market-ai-harness.md) · [EN](https://github.com/trillnb/case-studies/blob/main/cases/en/01-ru-market-ai-harness.md) |
| **Dictor** *(private)* | Локальный AI и системная инженерия | Приватная голосовая диктовка для macOS на **8 ГБ M1** (`whisper.cpp` + Metal, ноль облака); замеры Э0 опровергли 6 из 10 гипотез; стриминг 8-секундными чанками по тишине снизил ожидание на 33 с речи с **9,2 с → ~3 с**; нативный AX API + атомарная установка с codesign; **296 автотестов** | [RU](https://github.com/trillnb/case-studies/blob/main/cases/ru/02-dictor-local-voice-ai.md) · [EN](https://github.com/trillnb/case-studies/blob/main/cases/en/02-dictor-local-voice-ai.md) |
| **RACK** *(private)* | AI Product Builder (Fullstack) | Telegram Mini App от анализа конкурентов → 7-типовой полиморфной JSONB-модели → React/TS **Dexie local-first** + FastAPI/PostgreSQL; аудит боевой базы выявил провал онбординга и баг «пустых тренировок» → полный разворот в удержание | [RU](https://github.com/trillnb/case-studies/blob/main/cases/ru/03-rack-product-lifecycle.md) · [EN](https://github.com/trillnb/case-studies/blob/main/cases/en/03-rack-product-lifecycle.md) |
| **Платформа винтажного ритейла** *(private)* | Продуктовая и бэкенд-архитектура | **Telegram Mini App + веб-сайт** на едином FastAPI/PostgreSQL (`initData` + cookie-сессии, мультитенантность, 4 роли RBAC, `SELECT FOR UPDATE` для уникальных товаров); LQIP + WebP кэш фото; **69 тестов** + финансовая модель SMB / white-label | [RU](https://github.com/trillnb/case-studies/blob/main/cases/ru/04-vintage-commerce-platform.md) · [EN](https://github.com/trillnb/case-studies/blob/main/cases/en/04-vintage-commerce-platform.md) |
| **HITL-пайплайны автоматизации** *(private)* | Автоматизация и надёжность | Две B2B-системы сбора (**889 Lead Aggregator** + **Радар объявлений**): жёсткий Human-in-the-Loop (без спама), контрольные A/B/C-замеры антибота, `robots.txt`-совместимый двухуровневый сбор (**700–900 → 25–60 запросов/сутки**), HTML-фикстуры в тестах | [RU](https://github.com/trillnb/case-studies/blob/main/cases/ru/05-hitl-automation-pipelines.md) · [EN](https://github.com/trillnb/case-studies/blob/main/cases/en/05-hitl-automation-pipelines.md) |
| **[Entropy](https://github.com/trillnb/entropy)** *(public)* | Агентские системы | Автономный агент для prediction markets (`Polymarket`, `Kalshi`) и криптобирж (`ccxt`, WebSockets) с двухслойным аналитическим движком на **Claude (Anthropic)** и бэктестом | [Репозиторий](https://github.com/trillnb/entropy) |

---

## Как я работаю

```mermaid
flowchart LR
    A["1. Разведка Э0<br/>Замеры и data gates"] --> B["2. Архитектура и ADR<br/>Жёсткие контракты"]
    B --> C["3. AI-ускоренная сборка<br/>Харнес + Fullstack + UI"]
    C --> D["4. Верификация<br/>Unit, реальная БД, E2E, CI"]
    D --> E["5. Живой аудит<br/>Метрики и разворот в retention"]
```

* **Сначала замеры, потом код:** каждый сложный проект начинается с эмпирического этапа Э0 (`E0-REPORT` / `PHASE0_ACCEPTANCE`). Если гипотеза, источник данных или модель не проходят проверку, архитектура меняется сразу, а не маскируется заглушками.
* **Харнес важнее промптов:** детерминированные вычисления (`Decimal`, инварианты БД, строгие схемы), явные статусы `insufficient_data` / `stale`, ограниченные повторы, резервирование бюджета до платного вызова LLM и контроль человеком (HITL).
* **Полный цикл от идеи до эксплуатации:** сочетаю AI-агентов кодинга со строгой спецификацией (`TZ.md`, `PRODUCT.md`, `ADR`, `CLAUDE.md`) — от UX и дизайн-систем до Docker/Nginx, бэкапов и продуктового аудита после запуска.

---

## Стек технологий

* **Applied AI и агентские системы:** Anthropic Claude API, Google Gemini Live API (WSS-голос в реальном времени), xAI Grok Responses API, `whisper.cpp` (Metal), Agent Harnesses, Bounded Read-Recovery, Human-in-the-Loop, Structured Outputs, бенчмарки и evals
* **Бэкенд и данные:** Python 3.12, FastAPI, SQLAlchemy 2.0 (async), PostgreSQL (`pgqueuer`, `asyncpg`, `psycopg`, `JSONB`, Alembic), SQLite, Pydantic v2, `aiogram 3`, `APScheduler`, `httpx`, `aiohttp`, WebSockets
* **Фронтенд и продукт:** TypeScript, React 18, Vite, Zustand, Dexie (IndexedDB local-first), PWA, Telegram Mini Apps (`initData`), CSS дизайн-системы
* **Автоматизация, тесты и инфра:** Playwright (E2E и управляемый браузер), `pytest` / `pytest-asyncio`, `vitest`, `ruff`, Docker Compose, Nginx, GitHub Actions CI, Tailscale Funnel, нативные API macOS (`Quartz` / `AX API` / codesigning)

---

## Открыт к предложениям

Рассматриваю роли **AI Product Builder**, **Applied AI / Agent Harness Engineer**, **Forward Deployed AI Engineer** и технического **AI Product Manager** (продуктовые стартапы, AI-native команды, сложные B2B-системы).

* **Витрина кейсов и архитектуры:** [github.com/trillnb/case-studies](https://github.com/trillnb/case-studies/blob/main/README.ru.md)
* **Публичный код:** [github.com/trillnb](https://github.com/trillnb?tab=repositories)
