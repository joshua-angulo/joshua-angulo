# ML research platform

A system that records live market data, trains and compares models on it, and runs the chosen ones on the live feed from a Rust engine. I started it in early 2026 and I'm still working on it.

- **Checked data:** one full day of live capture, 1,358,160 trades, matched the exchange's official archive. None missing, none extra, none repeated.
- **50+ models compared,** from gradient boosting to neural networks trained on GPU.
- **Same answer in two languages:** the Rust engine has to match the Python research, and a test fails if it doesn't.
- **Stack:** Python, Polars, DuckDB, PyTorch, XGBoost, Rust, Tokio, AWS.

The code is private. This page explains how it works.

## How it fits together

```mermaid
flowchart LR
  WS["Live feeds · WebSocket"] --> REC["Recorder"] --> S3[("Parquet · S3")]
  S3 --> RES["Research · Python, Polars, DuckDB"] --> MOD["Models"]
  MOD --> PAR["Python = Rust test"] --> ENG["Engine · Rust, Tokio"]
  WS --> ENG
  ENG --> SH["Shadow mode"]
```

The research half is Python. The recorder writes Parquet files, and Polars and DuckDB analyze tens of millions of rows. The models are XGBoost, LightGBM and CatBoost, plus PyTorch networks, tuned with Optuna.

The live half is Rust on Tokio. It reads the feeds, scores the models and applies safety limits within a latency budget.

## Rules that keep the results honest

**Test data is used once.** Before I open a test period, I write down which days it covers, which models take part and what they have to reach. After I look at a day, it can't be a test again. Without this rule, a backtest ends up measuring how many times you peeked.

**Python and Rust have to agree.** Training in one language and running in another is an easy place to go wrong: a different rounding step or column order is enough. So both sides score the same saved examples, and CI fails on any difference.

**New models watch before they act.** They score live data in shadow mode first, while I compare them with what the research predicted.

**Safety checks are tested by breaking them.** Each one gets bad data in a test, and the system has to stop. The engine starts in simulation and stays there unless every startup check passes.

**Money uses exact decimals.** Prices and amounts use `rust_decimal`, not floats.

**Every result points to a commit.** Each decision goes in a log with its evidence, so I can go back to the code that produced it.

These are the same rules I'd use in any system that handles payments.

---

Questions about any of this? joshuaangulo10@gmail.com
