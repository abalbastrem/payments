# payments

A small wallet system — top up with a card through Stripe, transfer money between wallets — built as a **learning project** for Go and for systems engineering.

Writing the happy path is the easy part. This project exists to answer the other questions:

- What happens when Stripe returns an error? When it never answers?
- What happens at 1,000 requests per second? Where is the bottleneck?
- What happens when two requests spend the same balance at the same time?
- How do we make sure a retried request never charges the card twice?

## Architecture

```mermaid
flowchart LR
    client([Client])
    subgraph monorepo
        payments["payments (Go)<br/>API · idempotency · state machine · ledger"]
        db[(Postgres)]
        gateway["gateway (PHP Symfony, legacy)<br/>Stripe wrapper · webhooks"]
        fake["fake-stripe<br/>(load & chaos tests)"]
    end
    stripe["Stripe<br/>(test mode)"]
    cli["Stripe CLI<br/>(stripe listen)"]
    tp1{{Toxiproxy}}
    tp2{{Toxiproxy}}
    tp3{{Toxiproxy}}
    tp4{{Toxiproxy}}

    client -->|HTTP| payments
    payments -->|SQL| tp1 --> db
    payments -->|HTTP| tp2 --> gateway
    gateway -->|"HTTP (happy path)"| tp3 --> stripe
    gateway -->|"HTTP (load & chaos)"| tp4 --> fake
    stripe -.->|webhooks| cli -.-> gateway
    fake -.->|webhooks| gateway
    gateway -.->|webhook events| payments
```

Toxiproxy sits on every **synchronous** hop between our services and their dependencies, so we can inject network faults (latency, dropped connections) there; each proxy has exactly one upstream, so real and fake Stripe get one each, and the gateway is configured to use one or the other. The fake Stripe injects *meaningful* faults (card declined, rate limited, delayed or duplicated webhook). Real Stripe webhooks can't reach a laptop directly: the Stripe CLI (`stripe listen`) forwards them. See [ADR 0002](docs/adr/0002-stripe-test-doubles.md).

| Service | Language | Responsibility |
|---|---|---|
| `payments` | Go | The front door. Public API, idempotency keys, top-up state machine, double-entry ledger. Wallets are ledger accounts. |
| `gateway` | PHP Symfony | The legacy service. Only it holds Stripe keys. Translates calls to Stripe and receives Stripe webhooks. |
| `fake-stripe` | — | A Stripe double we control, for load and failure experiments. |

Why this split: [ADR 0001](docs/adr/0001-service-split.md).

## Running it

TBD — once `deploy/` exists this will be `docker compose up`.

## Documentation

| Document | Read it for |
|---|---|
| [docs/PRD.md](docs/PRD.md) | What the product does, and its non-functional targets |
| [docs/engineering.md](docs/engineering.md) | How each engineering concern is handled here, and the experiment log |
| [docs/learning/](docs/learning/README.md) | Systems-engineering concepts explained from zero |
| [docs/adr/](docs/adr/) | Architecture decisions and the alternatives we rejected |
| [CLAUDE.md](CLAUDE.md) | Rules for the AI assistant (notably: the Go code is hand-written) |
