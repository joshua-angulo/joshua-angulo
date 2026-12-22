# Joshua Angulo

Software engineer in Southern California. I build AI systems end to end: agents that do real work for businesses, and a machine learning research platform that runs its models live from Rust. I'm looking for a team to join as a software, backend, AI or founding engineer, remote or in San Francisco.

## ML research platform (2026, ongoing)

Python, Polars, DuckDB, PyTorch, Rust (Tokio), AWS

- Records live market data on AWS and analyzes tens of millions of rows.
- Compared 50+ models, from gradient boosting to neural networks (CNN, GRU, transformers) trained on GPU.
- Every model is judged on days it has never seen, and each test day is used only once.
- An async Rust engine runs the models on live data, with tests that make it match the Python research.
- New models run in shadow mode before they are allowed to act.

The code is private. [How it's built](https://github.com/joshua-angulo/joshua-angulo/blob/main/market-data-platform.md).

## LuckAgents (2024 to 2026)

TypeScript, Node.js, Next.js, React, PostgreSQL, Redis

- AI agents that answer a small business's customers on WhatsApp, book appointments and take payments, using tool calling and RAG, and hand off to a person when they should.
- Approved by Meta as a WhatsApp Tech Provider.
- Stripe and Mercado Pago payments, built so a retry never charges twice.
- 1,000+ automated tests in CI, and a security audit where I found and fixed an account-takeover flaw.

The code is private. [How it's built and what the audit found](https://github.com/joshua-angulo/joshua-angulo/blob/main/luckagents.md).

## City of Lynwood, California (2024, contract)

A chat and phone assistant for residents, with handoff to city staff. Python, FastAPI, Twilio and GPT.

---

A small piece you can run: [pg-tenant-rls](https://github.com/joshua-angulo/pg-tenant-rls), the data isolation from LuckAgents with its tests.

joshuaangulo10@gmail.com · [LinkedIn](https://www.linkedin.com/in/joshuaangulogonzalez/)

Hablo español; escríbeme en el idioma que prefieras.
