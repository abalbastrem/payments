# 01 · Performance

How fast is the system, how much can it handle, and what limits it.

## Latency

**In plain words.** The time from sending a request to receiving the full response.

**Café.** The time from ordering to holding your coffee — including the time spent in the queue, not only the time the barista spends making it.

**Why it matters.** Latency is what users feel. And latency includes **waiting**: when a system is busy, most of a request's latency is time spent queued, not time spent working.

**In this project.** A transfer only touches Postgres: should be milliseconds. A top-up waits for PHP and Stripe: hundreds of milliseconds, or seconds when Stripe is slow.

**Interview question.** *"The endpoint takes 5 ms on my machine but 2 s in production. Why?"* → Queueing under load, a slow dependency, connection pool exhaustion, lock contention.

## Percentiles

**In plain words.** Sort all request latencies from fastest to slowest. The **p50** (median) is the one in the middle; the **p99** is the one at the 99 % mark — only 1 % of requests are slower. p95 and p99.9 work the same way.

**Café.** 99 customers wait 1 minute, 1 customer waits 60 minutes. The **average** is ≈ 1.6 minutes: looks fine. The **p99** shows the truth: one customer had a terrible time — and will tell everyone.

**Why it matters.**
- The average hides the slow tail, and the tail is where the problems live (a lock, a GC pause, a retry, a slow dependency).
- A page that makes 100 backend calls hits at least one p99-slow call on about two out of three page loads (1 − 0.99¹⁰⁰ ≈ 63 %). At scale, the "rare" case is everybody's case.
- Never average percentiles from different servers; you need the histogram.

**In this project.** NF3 sets a p99 target for transfers. We'll measure with latency **histograms** (Prometheus) and see how p99 moves under load and failure.

**Interview question.** *"Why do we use p99 instead of the average for SLOs?"*

## Throughput

**In plain words.** How many requests the system **completes** per unit of time (requests/second, rps).

**Café.** Coffees served per minute — not customers who walked in. If 100 customers arrive per minute but you serve 30, throughput is 30 and the queue grows by 70 every minute.

**Why it matters.** Throughput and latency are linked but not the same. You can have good throughput with terrible latency (a huge queue being drained steadily), and low latency at low throughput that collapses when traffic grows.

**In this project.** NF2 (1,000 transfers/s) and NF4 (top-ups: measure the ceiling).

## Little's law

**In plain words.**

> **requests in flight = throughput × latency**    (L = λ · W)

It is always true for any stable system, whatever it is. Here *latency* is the total time a request spends in the system, **waiting included**.

Rearranged, it gives a ceiling: **max throughput = C / S** — concurrency (*C*, how many workers) divided by service time (*S*), where *service time* is how long a worker is busy with one request (no queueing). That's the number that limits a pool: the queue in front of it doesn't make the workers any faster.

**Café.** 10 baristas, each coffee takes 30 seconds. At most 10 coffees are in progress at once, so you serve at most 10 / 30 s = **20 coffees per minute**. Hiring faster baristas (lower latency) or more baristas (more concurrency) are the only two ways to raise it.

**Why it matters.** It lets you calculate limits on paper before load testing, and it tells you what a pool size really means.

**In this project.** The PHP gateway has a pool of PHP-FPM workers; each one is busy for the full duration of a Stripe call.

> 10 workers ÷ 0.3 s per Stripe call ≈ **33 top-ups/s maximum**.

If Stripe slows down to 3 s, the ceiling drops to **3.3 top-ups/s** — without anything "breaking". This is why a slow dependency is often worse than a dead one. Experiment E6 checks this prediction.

**Interview question.** *"Your service has a pool of 50 DB connections and each query takes 20 ms. What's the max query throughput?"* → 50 / 0.02 = 2,500/s.

## Saturation

**In plain words.** How busy a resource is (0–100 %). The surprising part: waiting time does not grow linearly with load. Near 100 %, it explodes.

**Café.** At 50 % busy, a new customer rarely waits. At 90 %, there's usually a queue. At 99 %, any small burst creates a queue that takes ages to clear.

```mermaid
xychart-beta
    title "Waiting time vs. utilisation (shape, not exact values)"
    x-axis "Utilisation %" [10, 30, 50, 70, 80, 90, 95, 99]
    y-axis "Relative wait" 0 --> 100
    line [1, 1.4, 2, 3.3, 5, 10, 20, 100]
```

**Why it matters.** Never plan to run anything at 100 %. Healthy systems keep headroom (often 50–70 % at peak).

**In this project.** We'll watch the PHP-FPM pool, the Postgres connection pool and CPU as load ramps up, and see which saturates first.

## Bottleneck

**In plain words.** The step with the lowest capacity. The whole system can never go faster than it.

**Café.** Three baristas making coffee fast, one cashier who is slow: the café serves at the cashier's pace. Hiring a fourth barista changes nothing.

**Why it matters.** Optimising anything other than the bottleneck is wasted effort. Find it first (measure), then fix it, then find the next one — there is always a next one.

**In this project.** Candidates: PHP-FPM workers, Stripe latency, Postgres connections, row locks on a hot wallet. Experiment E5 finds which one comes first for transfers.

**Interview question.** *"How would you find the bottleneck in a slow service?"* → Measure saturation of each resource under load (USE method, see [07](07-observability.md)), profile, look at where time is spent in traces.
