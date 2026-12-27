# Joshua Angulo

Software engineer. I build AI systems end to end: agents that do real work for businesses, and a machine learning research platform that runs its models on live data from Rust. I'm looking for a team to join as a software, backend, AI or founding engineer, remote or on site.

## ML research platform (2026, ongoing)

Python, Polars, DuckDB, PyTorch, Rust (Tokio), AWS

- Built live market data capture on AWS. One full day, 1,358,160 trades, matched the exchange's official archive with none missing.
- Compared 50+ models, from gradient boosting to neural networks (CNN, GRU, transformers) trained on GPU.
- Every model is judged on days it has never seen, and each test day is used only once.
- An async Rust engine runs the models on live data, with tests that make it match the Python research.
- New models run in shadow mode before they are allowed to act.

[How it's built](https://github.com/joshua-angulo/joshua-angulo/blob/main/market-data-platform.md). The code is private.

## LuckAgents (2024 to 2026)

TypeScript, Node.js, Next.js, React, PostgreSQL, Redis

- AI agents that answer a small business's customers on WhatsApp, book appointments and take payments, using tool calling and RAG, and hand off to a person when they should.
- The model proposes and the code decides: customers get a confirmation only after the action really happened.
- Approved by Meta as a WhatsApp Tech Provider.
- Stripe and Mercado Pago payments, built so a retry never charges twice.
- 1,000+ automated tests in CI, and a full security audit of data isolation, sign-in and dependencies.

[How it's built and audited](https://github.com/joshua-angulo/joshua-angulo/blob/main/luckagents.md). The code is private.

## Open source (2026, ongoing)

Bug fixes in [SVG-Edit](https://github.com/SVG-Edit/svgedit), a JavaScript SVG editor that runs in the browser: path editing, gradients and undo. Seven pull requests merged in December 2026. [See them](https://github.com/SVG-Edit/svgedit/pulls?q=is%3Apr+author%3Ajoshua-angulo+is%3Amerged).

## City of Lynwood, California (2024, contract)

A chat and phone assistant for residents, with handoff to city staff. Python, FastAPI, Twilio and GPT.

---

A small piece you can run: [pg-tenant-rls](https://github.com/joshua-angulo/pg-tenant-rls), the data isolation from LuckAgents with its tests.

joshuaangulo10@gmail.com · [LinkedIn](https://www.linkedin.com/in/joshuaangulogonzalez/)

Hablo español; escríbeme en el idioma que prefieras.
