# Engineering notes

How the systems-engineering concerns apply **to this project**. For what each concept means, follow the links to [docs/learning/](learning/README.md).

Each section is a question with the current answer. Answers marked *hypothesis* are what we expect; they become *measured* once the experiment in the [experiment log](#experiment-log) is run.

## 1. How is money modelled?

- **Double-entry ledger.** Every movement of money is recorded as at least two entries that sum to zero: a transfer of 10 € from A to B is `A −1000` and `B +1000` (cents). This makes "money created out of nothing" detectable: the global sum must always be 0 (NF1).
- **Entries are immutable.** Never `UPDATE` or `DELETE` an entry. A mistake is fixed with a new, reversing entry. The ledger is the audit trail.
- **Integers in minor units (cents).** Never floats: `0.1 + 0.2 != 0.3`.
- **A wallet is a ledger account.** Its balance is the sum of its entries. Whether we compute it on every read or keep a cached balance column (updated in the same transaction) is a decision to take with measurements — see §5.
- **External money has an account too.** A top-up moves money from an account representing "Stripe/outside world" into the wallet, so the sum stays zero.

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
    PROCESSING --> SUCCEEDED: Stripe confirms
    PROCESSING --> FAILED: Stripe declines
    PROCESSING --> UNKNOWN: timeout / connection lost
    UNKNOWN --> SUCCEEDED: reconciliation or webhook
    UNKNOWN --> FAILED: reconciliation or webhook
    SUCCEEDED --> [*]
    FAILED --> [*]
```

- The ledger entries are written **only** on `SUCCEEDED`.
- `UNKNOWN` is the key idea: **a timeout is not a failure.** Stripe may have charged the card and we simply did not hear back. Marking it `FAILED` and letting the user retry could charge twice; marking it `SUCCEEDED` could credit money never received. We wait for the truth (webhook) or go ask for it (reconciliation job). → [learning/02](learning/02-partial-failures.md#timeouts)
- NF6: every `UNKNOWN` must be resolved within 1 hour.

## 3. How do we avoid moving money twice? (F4)

Idempotency on **every hop**, because every hop can be retried. → [learning/05](learning/05-distributed-systems.md#idempotency)

| Hop | Mechanism |
|---|---|
| Client → payments | Client sends `Idempotency-Key` header. payments stores key + request hash + response; a repeat returns the stored response. A `UNIQUE` constraint on the key is the real guarantee, not an `if exists` check (two concurrent requests both pass the check). |
| payments → gateway | payments sends its own top-up ID as the idempotency key. |
| gateway → Stripe | gateway forwards it as Stripe's `Idempotency-Key` header, so Stripe itself deduplicates. |
| Stripe → gateway (webhooks) | Delivered *at least once*, possibly out of order. Deduplicate by Stripe event ID; apply only valid state transitions. Verify the signature. |

Open questions: how long to keep idempotency keys; what to answer when the same key arrives with a *different* body.

## 4. What if writing to the DB and calling the gateway can't be atomic?

The **dual-write problem**: "save top-up as PROCESSING, then call gateway" can crash between the two steps. → [learning/05](learning/05-distributed-systems.md#dual-write)

Candidate: the **outbox pattern** — in the same DB transaction, store the top-up and a "to send" row; a background worker (goroutines) sends pending rows to the gateway and retries. Decide when the top-up Story arrives.

## 5. What happens when two transfers spend the same balance at once? (F3)

Classic race: both read balance 100, both check "≥ 80", both subtract → balance −60. → [learning/04](learning/04-data-and-concurrency.md)

Options to compare with an experiment:

- **Pessimistic lock:** `SELECT … FOR UPDATE` on the wallet row; the second transaction waits.
- **Optimistic lock:** a `version` column; the update fails if someone changed it, and we retry.
- **Constraint:** `CHECK (balance >= 0)` on a cached balance column as the last line of defence.
- **Deadlocks:** A→B and B→A at the same time lock in opposite order. Fix: always lock accounts in a fixed order (e.g. by ID).
- **Hot accounts:** one wallet receiving thousands of transfers per second serialises on its lock. Measure.

## 6. What happens when a dependency fails or is slow?

→ [learning/02](learning/02-partial-failures.md)

- **Timeouts everywhere**, propagated with Go's `context` as a deadline: if the client gives us 2 s, the gateway call can't get 5 s.
- **Retries** only for retryable errors (5xx, 429, connection errors), only on idempotent calls, with **exponential backoff + jitter**, and a **retry budget** so retries can't multiply load during an outage.
- **Circuit breaker** around the gateway: after N failures, fail fast for a while instead of piling up waiting requests.
- **Bulkheads:** top-ups get their own limited pool of goroutines/connections, so a Stripe outage can't consume resources that transfers need (NF5).

## 7. Where are the bottlenecks, and what happens beyond capacity?

→ [learning/01](learning/01-performance.md), [learning/03](learning/03-overload.md)

- **Little's law** gives the gateway's ceiling: PHP-FPM with *W* workers and Stripe latency *L* serves at most *W / L* requests/s. With 10 workers and 300 ms: ≈ 33 top-ups/s. *Hypothesis.*
- Other pools to size and measure: Postgres connections (`database/sql` pool), Go HTTP client connections, goroutine worker pools.
- **Beyond capacity** we choose, rather than suffer: bounded queue + **load shedding** (fast 429/503) instead of unbounded waiting, or async acceptance (202 + poll the status) for top-ups (NF4).

## 8. Goroutines and lifecycle

- Worker pools with bounded concurrency; no "one goroutine per request to the gateway" without a limit.
- Every goroutine has a way to stop (`context` cancellation); check for goroutine leaks under load (`pprof` goroutine profile).
- **Graceful shutdown:** stop accepting, finish in-flight requests, drain workers, then exit.

## 9. How do we see what's happening?

→ [learning/07](learning/07-observability.md)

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
| E3 | Same request sent twice concurrently | k6, same `Idempotency-Key` | One movement, same response twice | — |
| E4 | 1,000 concurrent transfers from one wallet | k6 | Balance never negative; NF1 holds | — |
| E5 | 1,000 transfers/s | k6 ramp | Meets NF2/NF3; find what saturates first | — |
| E6 | Top-ups above gateway capacity | k6 ramp | Fast rejections, not timeouts; matches Little's law | — |
| E7 | Postgres slow (+200 ms) | Toxiproxy latency | Connection pool saturates; observe p99 and errors | — |
| E8 | Gateway connection drops mid-request | Toxiproxy reset | Top-up `UNKNOWN` → resolved; no double charge | — |
| E9 | Webhook delivered twice / out of order | fake-stripe | Applied once; invalid transitions ignored | — |
| E10 | Service killed during load | `docker kill` | No lost or duplicated money after restart (NF1) | — |
