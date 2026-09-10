<p align="center">
  <img src="./assets/profile-system.svg" alt="Jhon Wheeler, Founder and CEO of WheellsVerse, building data and AI systems from signal to action." width="100%">
</p>

# Jhon Wheeler

<p><strong>Founder &amp; CEO, WheellsVerse · Data &amp; AI Systems Engineer</strong></p>

I turn fragmented operational data into inspectable decision systems: pipelines, APIs, automation runtimes, analytics, and applied AI.

**strategy → data engineering → software → evidence → iteration**

[Explore the flagship](https://github.com/kevensjames/wheellsverse-bots) · [Read the architecture](https://github.com/kevensjames/wheellsverse-bots/blob/main/narai/ARCHITECTURE.md) · [Follow the work](https://github.com/kevensjames)

---

## 01 / Mission

Complex data matters only when it changes a decision. I founded **WheellsVerse** to make the path from source to signal to action observable, testable, and useful to the people operating it.

**Open-source north star:** build work worthy of 100,000 stars by earning real adoption, contributors, and trust.

## 02 / Flagship system

### [WheellsVerse automation runtime](https://github.com/kevensjames/wheellsverse-bots)

A shared Python foundation for module discovery, bot lifecycle management, scheduling, execution guards, and composable pipelines.

**Inspect:** [`BaseBot`](https://github.com/kevensjames/wheellsverse-bots/blob/main/core/base_bot.py) → [orchestrator](https://github.com/kevensjames/wheellsverse-bots/blob/main/core/orchestrator.py) → [scheduler](https://github.com/kevensjames/wheellsverse-bots/blob/main/core/scheduler.py) → [pipeline](https://github.com/kevensjames/wheellsverse-bots/blob/main/core/pipeline.py)

### [Market-data decision system](https://github.com/kevensjames/wheellsverse-bots/tree/main/backend)

A FastAPI and PostgreSQL data path that ingests OHLCV data, calculates RSI, MACD, and SMA indicators, applies explicit signal rules, and serves a React and TypeScript client.

**Inspect:** [ingestion](https://github.com/kevensjames/wheellsverse-bots/blob/main/backend/app/services/market_data.py) → [indicators](https://github.com/kevensjames/wheellsverse-bots/blob/main/backend/app/ml/indicators.py) → [signal logic](https://github.com/kevensjames/wheellsverse-bots/blob/main/backend/app/ml/predictor.py) → [client](https://github.com/kevensjames/wheellsverse-bots/tree/main/trade-app)

### [NarAI assistant](https://github.com/kevensjames/wheellsverse-bots/tree/main/narai)

An authenticated FastAPI assistant connecting model routing, retrieval, memory recall, skill context, and streamed responses in one request path.

**Inspect:** [chat path](https://github.com/kevensjames/wheellsverse-bots/blob/main/narai/api/routes/chat.py) → [memory path](https://github.com/kevensjames/wheellsverse-bots/blob/main/narai/api/routes/memory.py) → [architecture](https://github.com/kevensjames/wheellsverse-bots/blob/main/narai/ARCHITECTURE.md)

## 03 / Evidence

The public repository exposes three inspectable chains:

- **Runtime:** base behavior → orchestration → scheduling → pipelines
- **Data product:** ingestion → indicators → decision rules → client
- **Verification:** [tests](https://github.com/kevensjames/wheellsverse-bots/tree/main/tests) → [stage verifier](https://github.com/kevensjames/wheellsverse-bots/blob/main/deploy/verify_stage.sh) → [evidence rules](https://github.com/kevensjames/wheellsverse-bots/blob/main/HONESTY.md)

These links describe public source code at commit [`e8a1a45`](https://github.com/kevensjames/wheellsverse-bots/tree/e8a1a45536ade62b71c565ec6feb9fda8a486123). They do not claim deployment status, uptime, model accuracy, investment returns, or commercial results.

## 04 / Founder’s operating principles

- Choose the decision before the model.
- Preserve lineage from source to output.
- Put shared safeguards in shared code.
- Treat analytics as a feedback loop.
- State assumptions and uncertainty plainly.

**Core tools:** Python · FastAPI · PostgreSQL · SQLAlchemy · pandas · React · TypeScript · Docker

## 05 / Build with me

<p align="center">
  <img src="./assets/profile-mascot.png" alt="WheellsVerse data-systems operator." width="180">
</p>

I’m interested in serious collaboration around data products, applied AI, automation infrastructure, and operator tools.

[Inspect the code](https://github.com/kevensjames/wheellsverse-bots) · [Open an issue](https://github.com/kevensjames/wheellsverse-bots/issues) · [Follow on GitHub](https://github.com/kevensjames)

If the system helps your work, star the repository so more builders can find it.
