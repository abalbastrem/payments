---
status: proposed
date: 2026-12-16
---

# Monorepo for all services

## Context and Problem Statement

The system has services in two languages (Go and PHP), plus test tooling (fake Stripe, load tests) and shared deployment (Docker Compose). Do they live in one repository or one each?

## Decision Drivers

- A single developer, a single product.
- Stories often touch more than one service (e.g. a top-up changes payments and gateway).
- The whole system must start with one command for experiments.

## Considered Options

1. **Monorepo** — one repository, one folder per service.
2. **Polyrepo** — one repository per service.

## Decision Outcome

Chosen option: **1**.

### Consequences

- Good: one change that spans services is one PR, reviewed and merged atomically.
- Good: one `docker compose` brings everything up; docs and ADRs are shared.
- Bad: CI must detect which service changed to avoid building and testing everything (path filters).
- Bad: two toolchains (Go, PHP/Composer) in one repository.

## Pros and Cons of the Options

### 1. (chosen)

See *Consequences* above.

### 2. Polyrepo

- Good: independent versioning and deployment; matches organisations where each service has its own team.
- Bad: cross-service changes become coordinated PRs across repositories; shared deployment needs its own repository. No team boundary here to justify it.
