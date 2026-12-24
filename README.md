# Jhon Wheeler

**Founder and CEO, WheellsVerse**

I build data products, automation and AI tools. Most of my work is in Python.

Some projects are live. Others are still being built. I say which is which.

## Live

### [Groundbell](https://groundbell.com)

Building permit lists for contractors and insurance agents around Taunton, Massachusetts. Groundbell reads new town permits and ranks each one A, B or C for your trade. Each permit comes with one line on why it is worth a call. It uses public records only.

The code is private. The site shows a sample list.

### [SignalProof](https://github.com/kevensjames/signalproof)

A free Python tool that catches changes in CSV files before they break your reports. It learns what a good file looks like. Then it stops your build when columns, data types or blank values change. It does not store the values in your file.

Open source, MIT license. This is an early release.

## In progress

### [WheellsVerse bots](https://github.com/kevensjames/wheellsverse-bots)

One Python system that finds, schedules and runs automation bots for marketing, sales, writing and support. Bots can run in a chain, and each one passes its result to the next. Some bots are further along than others.

Read the code: [base bot](https://github.com/kevensjames/wheellsverse-bots/blob/main/core/base_bot.py), [scheduler](https://github.com/kevensjames/wheellsverse-bots/blob/main/core/scheduler.py), [pipelines](https://github.com/kevensjames/wheellsverse-bots/blob/main/core/pipeline.py).

The same repository has a [market data service](https://github.com/kevensjames/wheellsverse-bots/blob/main/backend/app/services/market_data.py). It loads price history into PostgreSQL and calculates common [indicators](https://github.com/kevensjames/wheellsverse-bots/blob/main/backend/app/ml/indicators.py). It is not investment advice.

### [KAI](https://github.com/kevensjames/wheellsverse-bots/tree/main/backend/app/services/nai_brain)

An AI assistant that keeps a memory between chats and can use tools like web search and Notion. KAI is still in development. It started under the name NarAI, so some folders keep the old name.

### MySol

A savings circle app. A group pays in the same amount each month, and one member gets the pool each time. MySol is in limited beta. The code is private.

## Tools I use

Python, FastAPI, PostgreSQL, SQLAlchemy, pandas, React, TypeScript and Docker.

## How I work

<img src="./assets/profile-system.svg" alt="How I work: strategy, data, software, analysis, then improve" width="360">

- Start with the decision the data should help you make.
- Keep a clear path from the source to the result.
- Say plainly what is not known yet.

## Work with me

<img src="./assets/profile-mascot.png" alt="WheellsVerse robot" width="120" align="right">

I am open to work on data products, automation and AI tools.

[Open an issue](https://github.com/kevensjames/signalproof/issues) and tell me what you need. Issues are public, so please leave out private details.
