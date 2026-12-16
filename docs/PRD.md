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
| F4 | Repeating a request never moves money twice. |
| F5 | Every top-up ends in a definite outcome: confirmed or failed. |

## Non-functional requirements

Targets are provisional: they will be adjusted once we measure. They are measured on the project's reference setup, described in the [design doc](design.md). Terms are explained in [docs/learning/](learning/README.md).

| ID | Requirement | Provisional target |
|---|---|---|
| NF1 | **Correctness of money.** Money is never lost, created or duplicated. | Always. |
| NF2 | **Transfer throughput.** | ≥ 1,000 transfers/s sustained. |
| NF3 | **Transfer latency.** | p99 < 100 ms at NF2 load. |
| NF4 | **Top-ups beyond capacity.** When top-up demand exceeds capacity, holders get a prompt refusal instead of a long wait. | Refusal in under 1 s. |
| NF5 | **Isolation from Stripe failures.** Transfers and balance reads keep working while Stripe is slow or down. | Transfer p99 within +10 % of its normal value. |
| NF6 | **Resolution of uncertain top-ups.** | Every top-up reaches a final state within 1 hour. |
| NF7 | **Observability.** An operator can see volume, errors and response times per operation, and find out what happened to any given request. | — |

## Out of scope

- Multiple currencies (EUR only).
- KYC / AML / fraud checks.
- Refunds and chargebacks.
- Withdrawals to a bank account.
- Real authentication.
- A user interface.
