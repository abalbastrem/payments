# Systems engineering from zero

A guide for programmers who want to become engineers.

## The one idea

A **programmer** asks: *how does this request get from A to B?*
An **engineer** also asks: *what happens when a thousand arrive at once — and what if B doesn't answer?*

Everything in this guide is a variation of that second question. Code that is correct for one request can be wrong for two concurrent ones, and fine at 10 requests/s but collapse at 100.

## The running analogy: a café

We use the same café throughout:

- **Customers** are requests.
- **Baristas** are workers (threads, goroutines, PHP-FPM processes).
- **The queue at the counter** is a request queue.
- **The milk supplier** is an external dependency (Stripe).
- **The till** is the database: everyone must write to it, and two baristas must not take the last croissant twice.

## Reading order

Start with 01, 02 and 05: they are the ones you meet in almost every system, and the ones this project exercises most.

| # | Chapter | Status |
|---|---|---|
| 01 | [Performance: latency, percentiles, throughput, Little's law](01-performance.md) | written |
| 02 | [Partial failures: timeouts, retries, circuit breakers, bulkheads](02-partial-failures.md) | written |
| 03 | [Overload: queues, backpressure, load shedding, rate limiting](03-overload.md) | skeleton |
| 04 | [Data and concurrency: transactions, isolation, locks, races](04-data-and-concurrency.md) | skeleton |
| 05 | [Distributed systems: at-least-once, idempotency, dual write, outbox](05-distributed-systems.md) | written |
| 06 | [Asynchrony: message queues, workers, dead letters](06-async.md) | skeleton |
| 07 | [Observability: logs, metrics, traces, SLOs](07-observability.md) | skeleton |
| 08 | [Scalability: stateless services, horizontal scaling, caching](08-scalability.md) | skeleton |
| 09 | [Operations: health checks, graceful shutdown, config, secrets](09-operations.md) | skeleton |
| 10 | [Capacity and load testing](10-capacity-testing.md) | skeleton |

Skeleton chapters get filled in when a Story touches them.

## Glossary

One line each; follow the link for the full explanation.

| Term | In one line |
|---|---|
| [Latency](01-performance.md#latency) | How long one request takes. |
| [Percentile (p50, p99)](01-performance.md#percentiles) | "99 % of requests are faster than this." Better than the average, which hides the slow ones. |
| [Throughput](01-performance.md#throughput) | How many requests are completed per second. |
| [Little's law](01-performance.md#littles-law) | Requests in flight = throughput × latency. Tells you the ceiling of any pool. |
| [Saturation](01-performance.md#saturation) | How full a resource is. Near 100 %, waiting time explodes. |
| [Bottleneck](01-performance.md#bottleneck) | The slowest step; it sets the pace of the whole system. |
| [Timeout](02-partial-failures.md#timeouts) | Giving up waiting. Does **not** mean the other side failed. |
| [Deadline](02-partial-failures.md#deadlines) | A timeout passed down the call chain so every hop knows how much time is left. |
| [Retry, backoff, jitter](02-partial-failures.md#retries) | Trying again, waiting longer each time, with randomness so clients don't retry in sync. |
| [Retry storm](02-partial-failures.md#retry-storms) | Retries multiplying load on a system that is already struggling. |
| [Circuit breaker](02-partial-failures.md#circuit-breaker) | Stop calling a dependency that keeps failing; fail fast for a while. |
| [Bulkhead](02-partial-failures.md#bulkheads) | Separate resource pools so one failure can't sink everything. |
| [Backpressure](03-overload.md#backpressure) | The slow part telling the fast part to slow down. |
| [Load shedding](03-overload.md#load-shedding) | Rejecting some work quickly so the rest still succeeds. |
| [Rate limiting](03-overload.md#rate-limiting) | Capping how many requests a client may send. |
| [Race condition](04-data-and-concurrency.md#race-conditions) | The result depends on which of two concurrent operations goes first. |
| [Isolation level](04-data-and-concurrency.md#isolation-levels) | How much concurrent transactions can see of each other. |
| [Pessimistic / optimistic locking](04-data-and-concurrency.md#locking) | Lock before touching vs. check nobody touched it when saving. |
| [At-least-once](05-distributed-systems.md#delivery-guarantees) | A message may arrive more than once, never zero times. |
| [Idempotency](05-distributed-systems.md#idempotency) | Doing it twice has the same effect as doing it once. |
| [Dual write](05-distributed-systems.md#dual-write) | Writing to two systems without a shared transaction; one can fail. |
| [Outbox pattern](05-distributed-systems.md#outbox-pattern) | Write the "message to send" in the same DB transaction; send it later. |
| [Saga](05-distributed-systems.md#sagas) | A multi-step operation where each step has an undo. |
| [Dead letter queue](06-async.md) | Where messages go after failing too many times. |
| [RED / USE](07-observability.md) | Two checklists of what to measure: for requests and for resources. |
| [SLI / SLO / SLA](07-observability.md) | What you measure / what you aim for / what you promise. |
| [Stateless](08-scalability.md) | A service that keeps no data between requests, so you can run many copies. |
| [Liveness / readiness](09-operations.md) | "Am I alive?" vs. "Can I take traffic now?" |
| [Graceful shutdown](09-operations.md) | Finishing in-flight work before stopping. |
