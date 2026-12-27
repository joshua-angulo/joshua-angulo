# LuckAgents

A platform where small businesses put an AI agent on their WhatsApp number. The agent answers customers, books appointments and takes payments. I designed and built the whole product between 2024 and 2026: the API, the agents, the web app, the payments and the tests.

- **Approved by Meta** as a WhatsApp Tech Provider, so businesses could connect their own numbers.
- **Integrations:** WhatsApp Business, Google Calendar, Stripe, Mercado Pago and Shopify.
- **1,000+ automated tests** run in CI, and I ran a full security audit in July 2026.
- **Stack:** TypeScript, Node.js, Express, Next.js, React, PostgreSQL, MongoDB, Redis, Docker.

The code is private. This page explains how it works.

## The hardest problem: agents that say "done" when it isn't

Early on, the model could tell a customer "your appointment is booked" when the booking had never run. A better prompt doesn't fix that, because the model was the one deciding whether the action happened.

So I moved that decision into code. The model only proposes an action. A strict schema checks the data, the code runs the action, and the answer to the customer comes from the real result. A ledger remembers each action, so a retry can't book or charge twice. If the model keeps repeating itself, a guard stops the loop.

## How it fits together

```mermaid
flowchart LR
  WA["WhatsApp Business API"] --> API["API · Express"]
  ST["Stripe / Mercado Pago"] --> API
  P["Portal · Next.js"] --> API
  D["Dashboard · React"] --> API
  API --> PG[("Postgres · RLS · pgvector")]
  API --> MG[("MongoDB · conversations")]
  API --> RD[("Redis · BullMQ · locks · SSE")]
  RD --> RT["Agent runtime (containers)"] --> LLM["OpenRouter / OpenAI"]
```

Messages and payments come in through the API. Queues in Redis hand the work to the agents, which run in their own containers. Postgres keeps each business's data, MongoDB keeps the conversations, and the dashboard shows replies as they arrive.

It's a pnpm and Turborepo monorepo with 10 workspaces, deployed to Vercel and Railway with Docker, with OpenTelemetry and Sentry for tracing and errors.

## Decisions I'd make again

**Each business's data is separated by the database.** If every query has to remember a filter, one forgotten filter is a leak. Here, row-level security policies in Postgres check it every time. There is a small version you can run: [pg-tenant-rls](https://github.com/joshua-angulo/pg-tenant-rls).

**Every payment and message happens once.** Stripe, Mercado Pago and WhatsApp can all send the same event twice. Each event has its signature checked and is saved before the API answers, and each effect runs under an idempotency key. Background jobs compare payments with each provider. When the system isn't sure, it skips, because not doing something is easier to fix than doing it twice.

**Agents know when to give up.** They answer from the business's own documents with RAG and understand voice notes. When a request is out of scope or the model fails, a person gets the conversation.

**AI spending has a limit.** Each business's budget is reserved before every paid model call, so one customer can't run up everyone's bill.

## Security audit (July 2026)

- **Data isolation:** rewrote the policies so only active members can read a business's data. Every permission change ships with a test that tries to break it.
- **Sign-in:** one SSO flow, with the old OAuth path removed.
- **Dependencies:** cleared every known vulnerable path, and added CodeQL and dependency review to CI.

1,066 tests pass in CI: API, dashboard unit and UI, and Playwright end to end in Chromium and Firefox.

---

Questions about any of this? joshuaangulo10@gmail.com
