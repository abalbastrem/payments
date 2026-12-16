# payments

A learning project: a wallet (top-ups by card through Stripe, transfers between wallets) built to practise Go and, above all, systems engineering — what happens under load, under failure and under concurrency.

- What it is and how to run it: [README.md](README.md)
- Product decisions: [docs/PRD.md](docs/PRD.md)
- Design doc (how the system meets the PRD), with the experiment log: [docs/design.md](docs/design.md)
- Concepts explained from zero: [docs/learning/](docs/learning/README.md)

## Hand-written Go

The point of this project is that the user learns Go by writing it. **Claude does not write or edit anything under `services/payments/`** — Go code, tests, `go.mod`, migrations. The database schema and its migrations live only there, never in `deploy/` or elsewhere.

- **Enforced:** `deny` rules for `Edit` and `Write` on `services/payments/**` in [.claude/settings.json](.claude/settings.json). They block the usual path, not the shell: don't work around them with Bash, a script or a subagent. The guard protects itself: `.claude/settings*.json` is `deny` for `Edit`/`Write` (the user edits it by hand), and `CLAUDE.md` is `ask`.
- Claude explains, asks questions, proposes designs, and reviews code and PRs.
- Short illustrative snippets are fine in chat **when the user asks for them**; they are not written to files.
- If a task would require changing `services/payments/`, stop and say what change is needed and why; the user writes it.
- Claude may write infrastructure and tooling: Docker Compose, Toxiproxy config, and — when we get there — the PHP gateway. Who writes `tools/fake-stripe/` and `loadtest/` depends on the user's pending decision on the metaproject list (see TBD); until then, Claude doesn't write them.

When explaining, never assume systems jargon: define terms in plain words, with an analogy, and link to the relevant chapter in `docs/learning/`.

## Language

- Code, docs, commit messages and PRs: English.
- Chat with the user: Catalan.
- Diagrams: Mermaid (renders on GitHub), never ASCII art.

## Repository layout (monorepo, see [ADR 0003](docs/adr/0003-monorepo.md))

| Path | What |
|---|---|
| `services/payments/` | Go. Public API, idempotency, top-up state machine, double-entry ledger (wallets are ledger accounts). Owns Postgres. |
| `services/gateway/` | PHP Symfony, the "legacy" service. The only holder of Stripe keys; wraps Stripe calls and receives Stripe webhooks. |
| `tools/fake-stripe/` | Controllable Stripe double for load and chaos tests ([ADR 0002](docs/adr/0002-stripe-test-doubles.md)). |
| `deploy/` | Docker Compose, Toxiproxy, Prometheus, Grafana. |
| `loadtest/` | Load-test scripts. |
| `docs/` | PRD, design doc, learning material, ADRs. |

None of these exist yet except `docs/`. `tools/fake-stripe/` and `loadtest/` are proposed as metaproject code (see TBD); until the user decides, treat them as undecided.

## Testing

- **Public interface:** the HTTP API of `services/payments`, with real Postgres and the real gateway; Stripe is always a double (fake or test mode). Until the gateway exists, how gateway-dependent scenarios are tested is TBD.
- **Levels:** there is no UI (see PRD), so no component tests and no E2E tests. Unit tests only for the global exceptions (logic with too many combinations, or accepted technical decisions such as retry policy).
- Every test title starts with the scenario ID it proves (`SC-n · …`). Where scenarios live depends on the spec tooling (TBD).
- No new scenario without the user's approval (see the global rules).

## Architecture decisions

All `proposed` until the user reviews the PRD.

- [ADR 0001](docs/adr/0001-service-split.md) — Go owns payments and the ledger; PHP is a thin Stripe gateway.
- [ADR 0002](docs/adr/0002-stripe-test-doubles.md) — Own fake Stripe + Toxiproxy + Stripe test mode.
- [ADR 0003](docs/adr/0003-monorepo.md) — Monorepo.

## TBD

- **Versions:** Go, PHP, Symfony, Postgres (pin them here once chosen; check APIs against the installed version, not memory).
- **Generated files:** none yet.
- **Metaproject code:** none yet. Proposal pending the user's decision: `tools/fake-stripe/` and `loadtest/`.
- **Commands:** build, test, run, load test.
- **Spec tooling:** whether to use OpenSpec.
