# R3 Risk Controls

**Status:** M1–M6 done (risk snapshot, budget holds, incidents / repeated failures, settlement rechecks / repeat purchases, settlement follow-ups)  
**Objective:** Real duplicate/replay + velocity + spend windows so policy `BLOCK` reasons are not stubbed away.

## M1 — Risk snapshot from ledger

- [x] `PrismaRiskAdapter` replaces always-zero `StubRiskAdapter` in production wiring
- [x] Duplicate/replay: prior `payment_requests` with the same `requestFingerprint` for the agent → `isDuplicate` (rule replaced in M5)
- [x] Velocity: count of agent `payment_requests` in the last hour → `requestsInLastHour`
- [x] Spend windows: sum of `SETTLED` transaction `amountBaseUnits` for today / calendar month (UTC)
- [x] Unit tests for snapshot logic; preflight service tests for duplicate + velocity BLOCK paths
- [x] Indexes for fingerprint / velocity / settled-spend lookups (`StubRiskAdapter` kept for e2e isolation)
- [x] E2E: same fingerprint + new idempotency key → `DUPLICATE_REQUEST` BLOCK (`InMemoryRiskAdapter`)

## M2 — Atomic daily budget reservation

- [x] `budget_holds` table (`OPEN` / `COMMITTED` / `RELEASED`) keyed by agent + idempotency key
- [x] `BudgetPort.tryReserve` under Postgres advisory lock (in-memory lock for unit tests)
- [x] Preflight reserves on ALLOW/REVIEW; fails closed to `DAILY_BUDGET_EXCEEDED` when the hold cannot be taken
- [x] Risk `spentToday` includes OPEN holds + SETTLED amounts
- [x] Settle `commit` / failed settle `release`; approval reject `release`

## M3 — Monthly parity + demo copy

- [x] `tryReserve` also enforces optional `monthlyBudgetBaseUnits` under the same agent lock
- [x] Risk `spentMonth` includes OPEN holds in the UTC month
- [x] FE live preflight copy: how to demo duplicate/replay; budget BLOCK notices

## M4 — Repeated failures + incident state

- [x] `REPEATED_FAILURES` when ≥3 FAILED settlements in the last hour for the agent
- [x] `risk_incidents` table + `INCIDENT_ACTIVE` BLOCK (agent-scoped or workspace-wide)
- [x] API: `GET/POST /v1/risk/incidents`, `POST /v1/risk/incidents/:id/clear` (policies:read / policies:write)
- [x] FE reason copy + preflight BLOCK notices

## M5 — Settlement rechecks and repeat purchases

Merged: `aegora-backend` pull requests 11 and 13 (13 replaces the closed 12) and `aegora-frontend` pull request 27 (order ID in the developer console). Not tested against a live chain or a real x402 facilitator.

### Settlement rechecks

- [x] Before paying, require an `ACTIVE` agent, no active incident, and the same policy version inside its active window
- [x] Decision freshness: `ALLOW` can be settled for 15 minutes after preflight; an approved `REVIEW` for 60 minutes after the approval decision
- [x] Refuse when the provider's `payTo` differs from the preflight snapshot (not compared when preflight resolved none)
- [x] Failures return 409: `APPROVAL_EXPIRED` for a stale review, otherwise `PAYMENT_SETTLEMENT_DENIED`
- [x] Material-change baseline comes only from `ALLOW` or approved requests, including an identical one

### Repeat purchases

An optional `orderId` identifies the purchase. The same agent, provider and `orderId` is one purchase, whatever the amount. Without it, a repeat means an identical request fingerprint.

| Earlier request | Blocks a repeat (`DUPLICATE_REQUEST`)? |
| --- | --- |
| Blocked, rejected, expired or failed | No |
| Not yet paid | While it can still be paid under the current policy version |
| Paid or outcome unknown, with `orderId` | Always |
| Paid or outcome unknown, without `orderId` | For 24 hours after preflight |

- [x] Repeat and velocity checks run again under the per-agent advisory lock that reserves budget, so simultaneous requests cannot all pass
- [x] Reusing an idempotency key for a different request is rejected inside that lock
- [x] x402: a failed settle call, or an unsuccessful reply carrying a transaction, is `UNCERTAIN` rather than `FAILED`, so it cannot free a repeat
- [x] Migration `20261130100000_add_repeat_request_identity` (run `npx prisma migrate deploy`)

### Known limits

- `orderId` is chosen by the caller: it stops accidental double payment, not an agent that invents new IDs. Budget and velocity limits still apply.
- A payment started just before the 15 minute limit could overlap with a new preflight for the same order.
- If saving a preflight fails, its reservation can block that order for up to 15 minutes. A retry with the same idempotency key still works.
- If settlement stops after the transaction is recorded, it stays `SUBMITTED` and keeps blocking that order until it is reconciled (M6).
- A policy version published while a settlement is in flight, before its transaction is recorded, could let a repeat through.
- A short window remains between the settlement check and the payment.

## M6 — Settlement follow-ups

Delivered in `aegora-backend` pull requests 14 (budget release), 15 (provider recheck) and 16 (reconciliation).

- [x] At the agent's next preflight, release the budget of requests that can no longer be paid: expired, rejected, failed or decided under an older policy version
- [x] Settlement claims the budget hold before authorizing, so a release and a payment cannot both go ahead
- [x] Settlement refuses a provider that is no longer verified
- [x] `POST /v1/payments/transactions/{id}/reconcile` (`payments:execute`) finishes a `SUBMITTED` or `UNCERTAIN` payment from chain state. It never sends a payment
- [x] A recorded `SETTLED` or `FAILED` result is never overwritten
- [x] Migration `20261130150000_add_budget_hold_settlement_claim` (run `npx prisma migrate deploy`)

| Chain shows | Reconcile result |
| --- | --- |
| Authorization consumed, with a matching vault payment | `SETTLED`: budget committed, receipt issued |
| Authorization revoked, or open but expired by block time | `FAILED`: budget released |
| Anything else, or the chain cannot be read | Unchanged |

Tested on a local Hardhat chain for vault mode. Not tested on a public testnet or against a real x402 facilitator.

### Known limits

- A refusal that may be temporary, such as a paused agent, keeps the budget reserved until the request can no longer be paid.
- Nothing calls reconcile automatically, and the console has no button for it.
- Stub and x402 payments cannot be reconciled.
- A transaction stuck in `CREATED` is not handled.
- Reconcile reads the latest block and does not wait for finality.
- A reconciled payment counts against the spend window of the original attempt.
- Pause, revoke and agent create now enqueue Registry sync jobs (ADR-0011 phase 1). Policy and provider sync are still manual via `chain:setup` until later phases.

## Console checks

The test plan of `aegora-frontend` pull request 26 was run on 2026-11-30 in a browser against a local API in stub mode.

| Check | Result |
| --- | --- |
| Approval presets and filter strip | Passed |
| Payment drawer footer stays reachable | Passed |
| Approval detail footer stays reachable | Failed; fix in `aegora-frontend` pull request 28 |
| New agent shows wallet metadata; detail shows address and custody | Passed |
| Catalog register and pause hidden from the Reviewer role; pause explains its effect | Passed. Resume and the other roles were not checked |
| Overview shows today's Allow / Review / Block mix | Partly: it counted only requests that reached the payment ledger, so Block showed 0. Fix below |
| `npm test` | Passed (485) |

### Overview count fix

`aegora-backend` pull request 17 adds `GET /v1/preflight/decision-counts?day=YYYY-MM-DD` (`payments:read`), and `aegora-frontend` pull request 29 shows its result.

- Every stored decision on that UTC day is counted, including blocked and unpaid requests.
- If the counts do not load, the figure shows a dash and a notice.
- Rechecked in the browser on 2026-11-30 against the pull request branches: the figure matched the API for the Owner and Reviewer roles. Sample-data mode was not checked.
- The activity chart still plots only requests that reached the payment ledger, and says so.

## Later

- [x] Release holds when approvals expire (materialize expiry path)
- [x] Material amount (≥20% vs related prior, same agent+provider, 24h) → `REVIEW` + `MATERIAL_AMOUNT_CHANGE`
- [x] Material recipient (catalog `payTo` snapshot differs) → `BLOCK` + `MATERIAL_RECIPIENT_CHANGE`
- [ ] Redis short-lived velocity cache (Postgres remains authoritative per ADR-0004)

## Honesty

- Idempotency key reuse with the **same** body remains a successful replay of the stored decision (not a risk BLOCK).
- A **new** idempotency key does not make a purchase new. Whether it is a duplicate follows the M5 table.
- Daily and monthly budget checks both use OPEN holds + SETTLED amounts under one agent advisory lock.
