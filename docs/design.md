# Design doc

The **how** behind the [PRD](PRD.md)'s **what**: how the system meets each requirement, and how the systems-engineering concerns apply **to this project**. For what each concept means, follow the links to [docs/learning/](learning/README.md).

Each section is a question with the current answer. Nothing here is decided until a Story takes it: options are marked **candidate**, and expectations are marked *hypothesis* until the experiment in the [experiment log](#experiment-log) is run.

## 0. Reference environment and checks

How the PRD's requirements are measured and checked. Details the PRD leaves out on purpose.

- **Reference environment** (NF2, NF3, NF5): a laptop running the whole system with Docker Compose. The exact machine (CPU, RAM) is recorded with the first measurement, and every result in the [experiment log](#experiment-log) states the machine it ran on.
- **NF1 checks**, after every load and chaos test. "The sum of all entries is 0" is true by construction for double-entry writes, so it can't catch lost or duplicated money on its own. The checks that *can* fail:
  - each wallet's balance (cached, if we cache it) equals the sum of its entries;
  - every `SUCCEEDED` top-up has exactly one pair of entries, and no other top-up has any;
  - the `stripe_clearing` account's total equals minus the sum of amounts Stripe (or the fake) reports as charged;
  - for transfers: the sum of all wallet balances equals the total of `SUCCEEDED` top-ups (transfers only move money between wallets).
- **NF4:** beyond capacity, refuse fast (429/503) rather than time out (§7). Target: a refusal arrives in under 1 s.
- **NF5 baseline:** transfer p99 measured with Stripe healthy, then compared with Stripe slow or down.
- **NF7:** RED metrics, histograms and tracing (§9).
- **Authentication:** out of scope; a fake bearer token identifies the wallet holder.

## 1. How is money modelled?

- **Double-entry ledger.** Every movement of money is recorded as at least two entries that sum to zero: a transfer of 10 € from A to B is `A −1000` and `B +1000` (cents). This makes "money created out of nothing" detectable: the global sum must always be 0 (NF1).
- **Entries are immutable.** Never `UPDATE` or `DELETE` an entry. A mistake is fixed with a new, reversing entry. The ledger is the audit trail.
- **Integers in minor units (cents).** Never floats: `0.1 + 0.2 != 0.3`.
- **A wallet is a ledger account.** Its balance is the sum of its entries. Whether we compute it on every read or keep a cached balance column (updated in the same transaction) is a decision to take with measurements — see §5.
- **External money has an account too.** A top-up moves money from an account representing the outside world (`stripe_clearing`) into the wallet, so the sum stays zero. That account goes negative **by design** — it represents money that came in from outside — so the "never below zero" rule (F3) applies to **wallet** accounts only.

```mermaid
flowchart LR
    ext["account: stripe_clearing"] -- "−1000" --> tx((top-up))
    tx -- "+1000" --> w["account: wallet A"]
```

## 2. What is the lifecycle of a top-up?

A transfer is internal and happens in one database transaction: it either happened or it didn't. A top-up crosses the network twice (Go → PHP → Stripe), so it can be **in-between**, and we model that explicitly:

```mermaid
stateDiagram-v2
    [*] --> PENDING: request accepted
    PENDING --> PROCESSING: sent to gateway
    PENDING --> FAILED: never sent (e.g. breaker open)
    PROCESSING --> SUCCEEDED: Stripe confirms (response or webhook)
    PROCESSING --> FAILED: Stripe declines (response or webhook)
    PROCESSING --> UNKNOWN: timeout / connection lost
    UNKNOWN --> SUCCEEDED: reconciliation or webhook
    UNKNOWN --> FAILED: reconciliation or webhook
    SUCCEEDED --> [*]
    FAILED --> [*]
```

- The ledger entries are written **only** on `SUCCEEDED`.
- `UNKNOWN` is the key idea: **a timeout is not a failure.** Stripe may have charged the card and we simply did not hear back. Marking it `FAILED` and letting the user retry could charge twice; marking it `SUCCEEDED` could credit money never received. We wait for the truth (webhook) or go get it (reconciliation). → [learning/02](learning/02-partial-failures.md#timeouts)
- **Webhooks race the response.** Stripe often sends the webhook before our call returns, so `PROCESSING` must accept webhook results too, not only `UNKNOWN`.
- **Final states are final.** A late or duplicate event for a top-up already in `SUCCEEDED` or `FAILED` is ignored (and logged).
- **Stuck states.** A crash can leave a top-up in `PENDING` or `PROCESSING` with nobody waiting for it — no timeout was ever observed, so it never reaches `UNKNOWN`. **Candidate:** a reconciliation job picks up every top-up not in a final state after *N* minutes, whatever its state. This is what makes F5/NF6 hold.

### How reconciliation finds the truth safely

"I asked Stripe and it has no record" does **not** mean the charge failed: the original request may still be in flight and land a second later. Treating "not found" as `FAILED` and letting the user retry is a double charge.

**Candidate** (decide in the top-up Story): **look first, then act.**

1. **Look up the PaymentIntent** by its ID, or by the `topup_id` stored in its metadata (§3). If it exists, its status is the truth: succeeded → `SUCCEEDED`; failed or canceled → `FAILED`; still pending (e.g. `requires_action` for 3DS, or `processing`) → cancel it once the NF6 deadline is near, and mark `FAILED` only after the cancel succeeds.
2. **Only if it doesn't exist**, replay the creation with the same idempotency key, or give up and mark `FAILED`.

Why not just replay first: Stripe stores the result of the first request for a key — **errors included** — and returns it again. Replaying a request that got a 500 returns the same 500, not the real state. A replay with different parameters is rejected, and after **about 24 hours** the key is forgotten and a replay becomes a brand-new request.

## Open questions for the top-up Story

Raised by the design review; to be decided when the Story arrives, not now.

- **Webhook while still `PENDING`.** If `PENDING → PROCESSING` is written after the gateway call, a fast webhook finds the row still `PENDING`. Either write `PROCESSING` *before* the call, or accept webhook results from `PENDING` too.
- **Reconciler vs. a live request.** The reconciler's *N* minutes must be longer than the full retry + deadline budget of a request, or it will act on a request that is still running.
- **Who owns crash recovery:** the outbox worker (§4) or the reconciler? Under an outbox, `PENDING` means "still to send", and the reconciler must not fail it.
- **Two writers, one top-up.** The response path and the webhook path can both try to mark the same top-up `SUCCEEDED`. The transition must be a conditional update (`UPDATE … WHERE state IN (…)`) in the same transaction as the ledger entries; whoever updates 0 rows does nothing. Deduplicating by event ID alone doesn't cover it: the response path has no event ID.
- **No DB transaction across a network call.** Holding a Postgres connection while waiting for the gateway lets a Stripe slowdown starve the pool that transfers need (NF5). Possibly a separate connection pool for top-up work.
- **How the holder learns the outcome** (F5): a status the holder can query, or something else. Product decision, pending.

## 3. How do we avoid moving money twice? (F4)

Idempotency on **every hop**, because every hop can be retried. → [learning/05](learning/05-distributed-systems.md#idempotency)

| Hop | Mechanism |
|---|---|
| Client → payments | Client sends `Idempotency-Key` header. payments stores key + request hash + response; a repeat returns the stored response. A `UNIQUE` constraint on the key is the real guarantee, not an `if exists` check (two concurrent requests both pass the check). |
| payments → gateway | payments sends its own top-up ID as the idempotency key. |
| gateway → Stripe | A top-up is two Stripe calls: create the PaymentIntent, then confirm it. Each gets its own key derived from the top-up ID (`<topupID>:create`, `<topupID>:confirm`), sent as Stripe's `Idempotency-Key` header, so Stripe itself deduplicates. The top-up ID also goes in the PaymentIntent's metadata, so webhooks and reconciliation can map back to it. A concurrent request with a key Stripe is still processing gets a `409`, which is retryable. |
| Stripe → gateway (webhooks) | Delivered *at least once*, possibly out of order. The gateway verifies the signature and forwards the event to payments. It answers Stripe `2xx` **only after payments has accepted the event**; otherwise Stripe redelivers — so payments must accept webhook events fast. The gateway stores nothing. |
| gateway → payments (webhook events) | payments deduplicates by Stripe event ID (it owns Postgres) and applies only valid state transitions (§2). Re-sending the same event is harmless. |

Open questions:
- How long to keep client idempotency keys.
- **Scope of a key:** per wallet holder and per endpoint, so two holders can't collide on the same key.
- What to answer when the same key arrives with a *different* body.
- What to answer when the same key arrives **while the first request is still running** (wait, or `409`).

## 4. What if writing to the DB and calling the gateway can't be atomic?

The **dual-write problem**: "save top-up as `PENDING`, then call gateway" can crash between the two steps. → [learning/05](learning/05-distributed-systems.md#dual-write)

**Candidate:** the **outbox pattern** — in the same DB transaction, store the top-up and a "to send" row; a background worker (goroutines) sends pending rows to the gateway and retries. Retries must stop well within Stripe's ~24-hour idempotency-key window (§2); after that, the stuck-state reconciliation takes over. Decide when the top-up Story arrives.

## 5. What happens when two transfers spend the same balance at once? (F3)

Classic race: both read balance 100, both check "≥ 80", both subtract → balance −60. → [learning/04](learning/04-data-and-concurrency.md)

Options to compare with an experiment:

- **Pessimistic lock:** `SELECT … FOR UPDATE` on the wallet row; the second transaction waits.
- **Optimistic lock:** a `version` column; the update fails if someone changed it, and we retry.
- **Constraint:** `CHECK (balance >= 0)` on a cached balance column of **wallet** accounts as the last line of defence (not on `stripe_clearing`, which is negative by design).
- **Deadlocks:** A→B and B→A at the same time lock in opposite order. Fix: always lock accounts in a fixed order (e.g. by ID).
- **Hot accounts:** one wallet receiving thousands of transfers per second serialises on its lock. So does `stripe_clearing` if balances are cached: every top-up touches it. Measure.

## 6. What happens when a dependency fails or is slow?

→ [learning/02](learning/02-partial-failures.md). All **candidate**.

- **Timeouts everywhere**, propagated with Go's `context` as a deadline: if the client gives us 2 s, the gateway call can't get 5 s.
- **But not for the final writes.** If the client disconnects, its request context is cancelled; if the write that records `UNKNOWN`, or the ledger entries on `SUCCEEDED`, used that context, they would be aborted and the top-up left stuck. Those writes use a context detached from the request (`context.WithoutCancel`) with their own short timeout.
- **Retries at one layer only: payments.** The gateway does not retry; it reports the error and payments decides. Only retryable errors, with **exponential backoff + jitter**, and a **retry budget** so retries can't multiply load during an outage. Which errors are retryable depends on Stripe's idempotency (§2): connection errors, 429 and 409 (concurrent same key) can be retried with the same key; a 5xx **can't** — Stripe replays the stored 500 for that key — so after a 5xx we look the PaymentIntent up instead of blindly retrying.
- **Circuit breaker** around the gateway: when the failure rate over a window passes a threshold, fail fast for a while instead of piling up waiting requests. A top-up rejected by the open breaker was never sent, so it can safely go `PENDING → FAILED` — or stay `PENDING` for the outbox to retry later (open question, together with §4).
- **Bulkheads** in Go: top-ups get their own limited pool of goroutines/connections, so a Stripe outage can't consume resources that transfers need (NF5).
- **Bulkheads in PHP too:** outgoing Stripe calls and incoming webhooks must not share one PHP-FPM pool. When Stripe is slow, every worker is busy waiting on it, and the webhooks — the mechanism that resolves `UNKNOWN` — would starve exactly when we need them. Separate FPM pools (or a separate entry point) for webhooks.

## 7. Where are the bottlenecks, and what happens beyond capacity?

→ [learning/01](learning/01-performance.md), [learning/03](learning/03-overload.md)

- **Little's law** gives the gateway's ceiling: PHP-FPM with *C* workers (concurrency), each busy for *S* seconds per call (the **service time**: mostly waiting for Stripe), serves at most *C / S* requests/s. With 10 workers and 300 ms: ≈ 33 top-ups/s. *Hypothesis.*
- Other pools to size and measure: Postgres connections (`database/sql` pool), Go HTTP client connections, goroutine worker pools.
- **Beyond capacity** we choose, rather than suffer: bounded queue + **load shedding** (fast 429/503) instead of unbounded waiting, or async acceptance (202 + poll the status) for top-ups (NF4). **Candidate.**

## 8. Goroutines and lifecycle

**Candidate:**

- Worker pools with bounded concurrency; no "one goroutine per request to the gateway" without a limit.
- Every goroutine has a way to stop (`context` cancellation); check for goroutine leaks under load (`pprof` goroutine profile).
- **Graceful shutdown:** stop accepting, finish in-flight requests, drain workers, then exit.

## 9. How do we see what's happening?

→ [learning/07](learning/07-observability.md). **Candidate:**

- **RED metrics** (Rate, Errors, Duration) per endpoint and per dependency, with latency **histograms** to get p50/p95/p99.
- **Tracing** (OpenTelemetry) across payments → gateway, so one slow top-up can be followed end to end.
- Structured logs with request ID and top-up ID.
- `pprof` for CPU, memory and goroutine profiles during load tests.

## Experiment log

Each "what happens if…" question gets a reproducible experiment. Fill in when run.

| # | Question | Setup | Hypothesis | Result |
|---|---|---|---|---|
| E1 | Stripe never answers | fake-stripe hangs | Top-up goes `UNKNOWN`, resolved by reconciliation; transfers unaffected | — |
| E2 | Stripe returns 500 / 429 | fake-stripe error mode | Retries with backoff; breaker opens on sustained errors; no double charge | — |
| E3 | Same request sent twice concurrently | load tool, same `Idempotency-Key` | One movement, same response twice | — |
| E4 | 1,000 concurrent transfers from one wallet | load tool | Wallet balance never negative; NF1 holds | — |
| E5 | 1,000 transfers/s | load tool, ramp | Meets NF2/NF3; find what saturates first | — |
| E6 | Top-ups above gateway capacity | load tool, ramp | Fast rejections, not timeouts; matches Little's law | — |
| E7 | Postgres slow (+200 ms) | Toxiproxy latency | Connection pool saturates; observe p99 and errors | — |
| E8 | Gateway connection drops mid-request | Toxiproxy reset | Top-up `UNKNOWN` → resolved; no double charge | — |
| E9 | Webhook delivered twice / out of order / before the response | fake-stripe | Applied once; invalid transitions ignored | — |
| E10 | Service killed during load | `docker kill` | Stuck top-ups reconciled; no lost or duplicated money after restart (NF1) | — |
| E11 | Stripe slow while webhooks arrive | fake-stripe latency + webhooks | Webhooks still processed (separate FPM pool) | — |
| E12 | Webhook arrives before payments records the call | fake-stripe instant webhook | Result applied once, top-up not stuck | — |
| E13 | Reconciler runs while the original request is still alive | fake-stripe slow + short reconcile interval | No double charge, one final state | — |
| E14 | Response and webhook both report success at once | fake-stripe instant webhook | Exactly one pair of ledger entries (NF1) | — |
