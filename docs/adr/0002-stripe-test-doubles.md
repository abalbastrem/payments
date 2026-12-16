---
status: proposed
date: 2026-12-16
---

# Own fake Stripe + Toxiproxy + Stripe test mode

## Context and Problem Statement

We need to test how the system behaves when Stripe is slow, fails, rate-limits us, or delivers webhooks late, twice or out of order — and to load-test at hundreds or thousands of requests per second. What do we put on the other side of the gateway?

## Decision Drivers

- Failures must be **reproducible on demand**, not waited for.
- Load tests must not be capped by an external rate limit.
- At least the happy path must be proven against the real Stripe API.
- We also need network-level faults between *our own* services and the database, not only towards Stripe.

## Considered Options

1. **Own fake Stripe + Toxiproxy on the synchronous hops + Stripe test mode for the happy path.**
2. **Stripe test mode only.**
3. **stripe-mock + Toxiproxy.**

## Decision Outcome

Chosen option: **1**. The three tools work at different levels and complement each other:

| Tool | Level | Examples |
|---|---|---|
| fake Stripe (`tools/fake-stripe/`) | Semantic (HTTP meaning) | card declined, 429, 500, hang forever, success with webhook delayed or duplicated, idempotent replay |
| Toxiproxy | Network (TCP) | added latency, connection reset mid-response, bandwidth limit, timeouts — on payments→Postgres, payments→gateway and gateway→Stripe (one proxy per upstream: one for real Stripe, one for the fake) |
| Stripe test mode | Real API | happy path and real webhooks |

Real Stripe can't reach a laptop to deliver webhooks. In local development the Stripe CLI (`stripe listen --forward-to …`) receives them and forwards them to the gateway; it signs them with its own secret, which the gateway must use in that mode.

Toxiproxy forwards raw TCP, and `api.stripe.com` is HTTPS: pointing the gateway at a local proxy port breaks certificate verification. So the proxy in front of real Stripe needs a DNS alias that keeps the name `api.stripe.com` (so the certificate still matches), or that hop goes without Toxiproxy — it only carries the happy path. The fake Stripe speaks plain HTTP, so its proxy has no such problem.

### Consequences

- Good: every row of the [experiment log](../design.md#experiment-log) can be reproduced with a script.
- Good: Toxiproxy lets us break hops that have nothing to do with Stripe (a slow database is one of the most instructive experiments).
- Bad: the fake can drift from the real Stripe behaviour; the test-mode happy path is the check against that.
- Bad: one more component to write and maintain.

## Pros and Cons of the Options

### 1. (chosen)

See *Consequences* above.

### 2. Stripe test mode only

- Good: real behaviour.
- Bad: low rate limit — no load testing.
- Bad: cannot make it hang, return 500, or deliver a webhook twice on demand.

### 3. stripe-mock + Toxiproxy

- Good: official, less code of our own.
- Bad: stripe-mock is stateless and always succeeds; no declines on demand, no webhooks, no idempotent replay. Toxiproxy adds network faults but not meaningful ones.
