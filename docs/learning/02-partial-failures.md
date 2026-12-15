# 02 · Partial failures

In a single program, a function call either returns or throws. Across a network, there is a third outcome: **you don't know**. Most of distributed-systems engineering is about living with that third outcome.

## Timeouts

**In plain words.** The maximum time you're willing to wait for an answer before giving up.

**Café.** You phone the milk supplier to order. The line goes silent. After how long do you hang up? And when you hang up — did they register your order or not?

**Why it matters.**
- **Without a timeout**, a hung dependency holds your worker forever. Enough of those and every worker is stuck waiting: your service is down because someone else is slow.
- **A timeout is not a failure.** It means *"I stopped waiting"*, not *"it didn't happen"*. The other side may have finished the work after you left. Treating a timeout as "failed, try again" is how people get charged twice.
- Choose the value from measurements (a bit above the dependency's p99), not from a guess.

**In this project.** If the call to Stripe times out, the card may or may not have been charged. The top-up goes to `UNKNOWN`, and we find the truth through a webhook or by asking Stripe (reconciliation). See [engineering.md §2](../engineering.md#2-what-is-the-lifecycle-of-a-top-up). Experiments E1 and E8.

**Interview question.** *"A payment request to the provider timed out. What do you do?"*

## Deadlines

**In plain words.** A timeout that travels with the request. Instead of each hop having its own fixed timeout, the first hop sets "this must finish by 12:00:02", and each downstream call uses whatever time is left.

**Café.** The customer says "I need to leave in 5 minutes". The barista won't start a 10-minute order for them, and won't wait 4 minutes for milk.

**Why it matters.** Without deadlines, the caller gives up after 2 s but the downstream keeps working for 10 s on an answer nobody will read — wasted capacity exactly when you're overloaded.

**In this project.** Go's `context.Context` carries deadlines and cancellation. Every outgoing call (HTTP, SQL) in `payments` should take the request's context.

## Retries

**In plain words.** Trying again after a failure. Three rules:

1. **Only retry what may succeed next time:** network errors, 5xx, 429. Never "card declined" or "invalid request".
2. **Only retry idempotent operations**, or make them idempotent first (see [05](05-distributed-systems.md#idempotency)).
3. **Wait between attempts, and wait longer each time** (exponential **backoff**: 100 ms, 200 ms, 400 ms…), **plus randomness** (**jitter**).

**Café.** The supplier's line is busy. You don't redial every second (backoff). And if 100 cafés all got a busy line at the same moment, you don't want all 100 redialling at exactly 1 s, 2 s, 4 s in sync (jitter spreads them out).

**Why it matters.** Retries turn short glitches into invisible non-events. Done badly, they turn a small problem into an outage (next section).

**In this project.** payments → gateway and gateway → Stripe. Experiment E2.

## Retry storms

**In plain words.** A dependency slows down. Every caller retries 3 times. Now it receives 4× the traffic exactly when it can handle less. It gets slower, more calls fail, more retries… It never recovers.

With several layers each retrying 3×, the bottom layer can see 3 × 3 × 3 = 27× the load.

**Fixes.**
- **Retry budget:** retries may add at most, say, 10 % extra traffic. Beyond that, fail.
- Retry at **one** layer only.
- Combine with a **circuit breaker**.

**Interview question.** *"Why can adding retries make an outage worse?"*

## Circuit breaker

**In plain words.** A switch around calls to a dependency. When too many calls fail, the switch **opens**: calls fail immediately without even trying, for a while. Then it lets a few calls through (**half-open**) to test; if they succeed, it **closes** again.

```mermaid
stateDiagram-v2
    Closed --> Open: failure rate above threshold
    Open --> HalfOpen: after cool-down
    HalfOpen --> Closed: test calls succeed
    HalfOpen --> Open: test calls fail
```

**Café.** After the supplier fails to answer five calls in a row, you stop calling for 10 minutes and put up a sign: "no oat milk today". Customers get an answer immediately instead of waiting at the counter.

**Why it matters.** It protects **you** (workers aren't stuck waiting for a dead dependency) and **them** (they get room to recover). Failing fast is a feature.

**In this project.** Around payments → gateway. When Stripe is down, top-ups fail fast and clearly; transfers don't notice (NF5).

## Bulkheads

**In plain words.** Separate pools of resources (workers, connections, goroutines) for separate kinds of work, so one kind can't exhaust what the others need. Named after the walls that divide a ship's hull: one flooded compartment doesn't sink the ship.

**Café.** One barista is reserved for takeaway. If a coach party floods the table service, takeaway customers still get served.

**Why it matters.** Without bulkheads, a slow dependency used by one endpoint can consume every worker and take down endpoints that never touch it.

**In this project.** Top-ups (which wait on Stripe) get a limited pool. If Stripe hangs, at most that pool is stuck; transfers and balance reads keep their own capacity (NF5).

**Interview question.** *"One of your 20 endpoints calls a slow third party. Now all 20 are slow. Why, and how do you prevent it?"*
