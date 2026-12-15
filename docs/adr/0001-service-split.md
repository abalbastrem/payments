---
status: proposed
date: 2026-12-16
---

# Go owns payments and the ledger; PHP is a thin Stripe gateway

## Context and Problem Statement

The system has two services: a PHP Symfony service that plays the role of a legacy system integrating Stripe, and a new Go service. Neither exists yet: we will write the PHP one as a *simulated* legacy service, so that the Go service has a realistic older neighbour to depend on. We need to decide which one owns which responsibility — in particular, where the money (balances, ledger) lives and which service is the entry point for clients.

The project's goal is learning systems engineering in Go, so the Go service should face the hard problems: concurrency, failures of dependencies, idempotency, load.

## Decision Drivers

- Money must have a single source of truth (no balance kept consistent across two services).
- The Go service should be where resilience, concurrency and load concerns live.
- Realism: a common real-world pattern is a new service progressively replacing a legacy one (the *strangler fig* pattern). Here it's a simulation of that situation, not a real migration.

## Considered Options

1. **Go = payments + ledger (entry point); PHP = Stripe gateway.**
2. **Go = ledger; PHP = wallet + Stripe.**
3. **PHP = entry point; Go = ledger behind it.**

## Decision Outcome

Chosen option: **1**.

- `payments` (Go) is the only public entry point. It owns idempotency, the top-up state machine and the double-entry ledger in Postgres. Wallets are ledger accounts, not a separate concept.
- `gateway` (PHP) is the only holder of Stripe credentials. It translates calls to Stripe and receives Stripe webhooks, verifying them and forwarding them to `payments`. It stores nothing.

### Consequences

- Good: one source of truth for money; transfers never leave the Go service and its database.
- Good: the gateway is a slow, limited dependency (PHP-FPM worker pool + Stripe latency) — a realistic bottleneck for Go to handle with timeouts, retries, breakers and backpressure.
- Good: Stripe secrets are confined to one service.
- Bad: every top-up crosses two network hops, so it can end in an unknown state; we must model and reconcile it (see [engineering.md §2](../engineering.md#2-what-is-the-lifecycle-of-a-top-up)).

## Pros and Cons of the Options

### 1. (chosen)

See *Consequences* above.

### 2. Go = ledger; PHP = wallet + Stripe

- Bad: a wallet *is* a ledger account; splitting them means the balance and the entries that justify it live in different services and must be kept consistent over the network — a distributed-transaction problem with no benefit.
- Bad: most interesting logic (balances, races) would live in PHP, not Go.

### 3. PHP = entry point; Go = ledger behind it

- Bad: the Go service would see only clean, already-validated internal calls; idempotency, client retries, load shedding and Stripe failures would be PHP's problem.
- Bad: inverts the strangler-fig direction: the new service should take over the front door.
