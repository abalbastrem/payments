# 05 · Distributed systems

As soon as an operation involves two machines (two services, a service and a database, a service and Stripe), there is no single place that knows the whole truth, and no "undo" that covers both.

## Delivery guarantees

**In plain words.** When one system sends a message to another over an unreliable network, there are three possible promises:

| Guarantee | Meaning | How |
|---|---|---|
| **At-most-once** | Never twice, but may be lost. | Send once, never retry. |
| **At-least-once** | Never lost, but may arrive twice (or more). | Retry until acknowledged. |
| **Exactly-once** | Once, always. | **Doesn't exist** over a network on its own. |

What people call "exactly-once" is really **at-least-once delivery + idempotent processing**: the message may arrive twice, but the second time has no effect.

**Café.** You post an order to the supplier. If you never resend, it may get lost (at-most-once). If you resend until they confirm, they may get it twice (at-least-once). The supplier writing your order number down and ignoring repeats is what makes it "exactly once" in effect.

**In this project.** Stripe webhooks are at-least-once and may arrive out of order. Our retries to the gateway are at-least-once. Both sides must be idempotent.

**Interview question.** *"Can you guarantee exactly-once delivery?"*

## Idempotency

**In plain words.** An operation is idempotent if doing it twice has the same effect as doing it once. "Set balance to 100" is idempotent; "add 10 to balance" is not.

For non-idempotent operations (charging a card, transferring money), we make them idempotent with an **idempotency key**: the client generates a unique ID per intended operation and sends it with every attempt. The server remembers keys it has seen and, for a repeat, returns the stored result instead of acting again.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as payments
    C->>P: POST /transfers (Idempotency-Key: abc)
    P->>P: store key abc, move money
    P--xC: response lost (network)
    C->>P: POST /transfers (Idempotency-Key: abc) retry
    P->>P: key abc already done
    P-->>C: same response as the first time
```

**The subtle part.** Checking "have I seen this key?" and then inserting it is a race: two concurrent requests with the same key can both see "no". The guarantee must come from the database — a `UNIQUE` constraint on the key, so the second insert fails.

**Café.** Every order slip has a number. If the same number comes in twice, the barista points at the coffee already made.

**In this project.** Keys on every hop, including the `Idempotency-Key` header Stripe supports natively. See [engineering.md §3](../engineering.md#3-how-do-we-avoid-moving-money-twice-f4). Experiments E3 and E9.

**Interview question.** *"How do you make sure a client retry doesn't charge the customer twice?"*

## Dual write

**In plain words.** Updating two systems (e.g. your database and another service) as part of one logical operation, without a transaction covering both. Any crash or failure between the two writes leaves them inconsistent.

```mermaid
sequenceDiagram
    participant P as payments
    participant DB as Postgres
    participant G as gateway
    P->>DB: INSERT top-up (PROCESSING)
    Note over P: crash here → DB says PROCESSING,<br/>gateway never heard of it
    P->>G: charge card
    Note over P: or crash here → card charged,<br/>DB never updated
```

Reordering doesn't help: whichever write goes first, a crash after it leaves the other undone.

**Café.** You note in the book "ordered milk", then the phone dies before you call. Or you call first, then forget to write it down. Either way, the book and reality disagree.

**In this project.** Saving a top-up and calling the gateway is a dual write. See [engineering.md §4](../engineering.md#4-what-if-writing-to-the-db-and-calling-the-gateway-cant-be-atomic).

## Outbox pattern

**In plain words.** Turn the dual write into a single write. In **the same database transaction** as the business change, insert a row in an `outbox` table saying "this must be sent". A separate background worker reads pending outbox rows, sends them (with retries), and marks them done.

- The business change and the intent to send are now atomic: both or neither.
- Sending is at-least-once (the worker may send, crash before marking done, and send again), so the receiver must be idempotent — which it is, thanks to idempotency keys.

**Café.** Instead of phoning the supplier on the spot, you write the order in the book on a "to send" page. An assistant goes through that page and makes the calls, ticking each one off.

**In this project.** Candidate for top-ups (payments → gateway). Experiment E10 checks that a crash loses nothing.

**Interview question.** *"How do you reliably publish an event when your database commits?"*

## Sagas

**In plain words.** A long operation made of several steps across services, where each step has a **compensating action** (an undo) run if a later step fails. Used instead of distributed transactions, which are slow and fragile.

**Café.** Catering order: reserve the room, order the food, book the staff. If staff can't be booked, cancel the food and free the room.

**In this project.** Not needed for now (a top-up writes to the ledger only after Stripe confirms, so there's nothing to undo). Noted because it's a standard tool you'll be asked about.

**Interview question.** *"How would you implement a booking that spans three services, without a distributed transaction?"*
