<p align="center">
  <img src="./assets/profile-system.svg" alt="Building systems from signal to action: direction, systems, evidence, method, and contact." width="100%">
</p>

<p align="center">
  <img src="./assets/profile-mascot.png" alt="Original pixel-art WheellsVerse operator connecting five data nodes." width="220">
</p>

# Jhon Wheeler

<p><strong>Building AI automation and data products from decision to delivery.</strong></p>

I build **WheellsVerse** to turn fragmented, repetitive work into systems an operator can inspect, control, and improve. I work across the whole product loop:

**direction → data → software → analysis → iteration**

I work where business questions become data pipelines, APIs become products, and models have to produce evidence—not theater.

[Explore WheellsVerse](https://github.com/kevensjames/wheellsverse-bots) · [Follow the work](https://github.com/kevensjames)

---

## 01 / Direction

I build for clear outcomes: fewer manual handoffs, traceable decisions, reusable operating systems, and feedback loops that show what to improve next.

## 02 / Selected systems

### [WheellsVerse automation runtime](https://github.com/kevensjames/wheellsverse-bots)

**Problem:** independent automations create duplicated code, inconsistent schedules, and hard-to-debug runs.

**Built:** a shared Python runtime for module discovery, bot lifecycle, scheduling, execution guards, and composable pipelines.

**Inspect:** [`BaseBot`](https://github.com/kevensjames/wheellsverse-bots/blob/main/core/base_bot.py) → [orchestrator](https://github.com/kevensjames/wheellsverse-bots/blob/main/core/orchestrator.py) → [scheduler](https://github.com/kevensjames/wheellsverse-bots/blob/main/core/scheduler.py) → [pipeline](https://github.com/kevensjames/wheellsverse-bots/blob/main/core/pipeline.py)

### [Market-data decision system](https://github.com/kevensjames/wheellsverse-bots/tree/main/backend)

**Problem:** raw price data is not useful until ingestion, analysis, and delivery form one traceable path.

**Built:** FastAPI and PostgreSQL services that ingest OHLCV data, calculate RSI, MACD, and SMA indicators, and generate explicit rule-based signals, paired with a React and TypeScript client.

**Inspect:** [ingestion](https://github.com/kevensjames/wheellsverse-bots/blob/main/backend/app/services/market_data.py) → [indicators](https://github.com/kevensjames/wheellsverse-bots/blob/main/backend/app/ml/indicators.py) → [signal logic](https://github.com/kevensjames/wheellsverse-bots/blob/main/backend/app/ml/predictor.py) → [client](https://github.com/kevensjames/wheellsverse-bots/tree/main/trade-app)

### [NarAI assistant](https://github.com/kevensjames/wheellsverse-bots/tree/main/narai)

**Problem:** a chat interface loses value when memory, retrieval, and model control sit outside the request path.

**Built:** an authenticated FastAPI assistant combining model routing, memory recall, retrieval-augmented generation, skill context, and streamed responses.

**Inspect:** [chat path](https://github.com/kevensjames/wheellsverse-bots/blob/main/narai/api/routes/chat.py) → [memory path](https://github.com/kevensjames/wheellsverse-bots/blob/main/narai/api/routes/memory.py) → [architecture](https://github.com/kevensjames/wheellsverse-bots/blob/main/narai/ARCHITECTURE.md)

## 03 / Evidence

The public repository exposes three inspectable chains:

- **Runtime:** base behavior → orchestration → scheduling → pipelines
- **Data product:** ingestion → indicators → decision rules → client
- **Verification:** [tests](https://github.com/kevensjames/wheellsverse-bots/tree/main/tests) → [stage verifier](https://github.com/kevensjames/wheellsverse-bots/blob/main/deploy/verify_stage.sh) → [evidence rules](https://github.com/kevensjames/wheellsverse-bots/blob/main/HONESTY.md)

These links describe public source code at commit [`a9d95e1`](https://github.com/kevensjames/wheellsverse-bots/tree/a9d95e1b86dc443f7881f567c2a3bc287ef1066f). They do not claim deployment status, uptime, model accuracy, investment returns, or commercial results.

## 04 / How I work

Start with the outcome and constraint. Build one inspectable path from input to decision. Put shared safeguards in shared code. Use analytics as a feedback loop. State uncertainty plainly.

**Core tools:** Python · FastAPI · PostgreSQL · SQLAlchemy · pandas · React · TypeScript · Docker

## 05 / Contact

Building an AI workflow, data product, or operator tool? The code is the fastest way to see how I think and build.

[Explore the repository](https://github.com/kevensjames/wheellsverse-bots) · [Connect on GitHub](https://github.com/kevensjames)
