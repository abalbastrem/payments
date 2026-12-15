# Product Requirements — payments

Status: draft, pending review.

## Problem

People want to hold money in a wallet, add money to it with a card, and send money to other wallets instantly. Money must never be lost, created out of nothing, or moved twice.

The product is deliberately small: its real purpose is to be a realistic stage for learning how a payment system behaves under load, failure and concurrency.

## Users

- **Wallet holder:** owns one wallet, tops it up, sends and receives transfers.

## Features

| ID | Feature |
|---|---|
| F1 | A wallet holder can create a wallet and see its balance and its history of movements. |
| F2 | A wallet holder can top up their wallet with a card, charged through Stripe. |
| F3 | A wallet holder can transfer money to another wallet. A wallet balance can never go below zero. |
| F4 | Repeating a request (for example, after a network error) never moves money twice. |
| F5 | Every top-up ends in a definite outcome — confirmed or failed — even when Stripe does not answer in time. |

## Non-functional requirements

Targets are provisional: they will be adjusted once we measure. Terms are explained in [docs/learning/](learning/README.md).

| ID | Requirement | Provisional target |
|---|---|---|
| NF1 | **Correctness of money.** The sum of all ledger entries is always zero; no money lost, duplicated or created. | Always; checked after every load and chaos test. |
| NF2 | **Transfer throughput.** | ≥ 1,000 transfers/s sustained on a laptop. |
| NF3 | **Transfer latency.** | p99 < 100 ms at NF2 load. |
| NF4 | **Top-up throughput.** Limited by the gateway and Stripe; the system must degrade gracefully beyond it, not collapse. | Measured, then fixed. Beyond capacity: fast rejection, not timeouts. |
| NF5 | **Isolation from Stripe failures.** When Stripe is slow or down, transfers and balance reads keep working. | Transfer p99 unaffected by Stripe outage. |
| NF6 | **Resolution of uncertain top-ups.** | Every top-up reaches a final state within 1 hour. |
| NF7 | **Observability.** Throughput, errors and latency percentiles per endpoint and per dependency are visible on a dashboard; a request can be traced across services. | — |

## Out of scope

- Multiple currencies (EUR only).
- KYC / AML / fraud checks.
- Refunds and chargebacks.
- Withdrawals to a bank account.
- Real authentication (a fake bearer token identifying the wallet holder is enough).
- A user interface.
