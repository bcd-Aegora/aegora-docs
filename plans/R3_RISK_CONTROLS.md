# R3 Risk Controls

**Status:** M1–M4 done (risk snapshot, budget holds, incidents / repeated failures); M5 in review  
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

In review: `aegora-backend` pull requests 11 and 12, to be merged together. Frontend order ID support follows them.

### Settlement rechecks

- [ ] Before paying, require an `ACTIVE` agent, no active incident, and the same policy version inside its active window
- [ ] Decision freshness: `ALLOW` can be settled for 15 minutes after preflight; an approved `REVIEW` for 60 minutes after the approval decision
- [ ] Refuse when the provider's `payTo` differs from the preflight snapshot (not compared when preflight resolved none)
- [ ] Failures return 409: `APPROVAL_EXPIRED` for a stale review, otherwise `PAYMENT_SETTLEMENT_DENIED`
- [ ] Material-change baseline comes only from `ALLOW` or approved requests, including an identical one

### Repeat purchases

An optional `orderId` identifies the purchase. The same agent, provider and `orderId` is one purchase, whatever the amount. Without it, a repeat means an identical request fingerprint.

| Earlier request | Blocks a repeat (`DUPLICATE_REQUEST`)? |
| --- | --- |
| Blocked, rejected, expired or failed | No |
| Not yet paid | While it can still be paid under the current policy version |
| Paid or outcome unknown, with `orderId` | Always |
| Paid or outcome unknown, without `orderId` | For 24 hours |

- [ ] Repeat and velocity checks run again under the per-agent advisory lock that reserves budget, so simultaneous requests cannot all pass
- [ ] Reusing an idempotency key for a different request is rejected inside that lock
- [ ] Migration `20261130100000_add_repeat_request_identity`

### Known limits

- `orderId` is chosen by the caller: it stops accidental double payment, not an agent that invents new IDs. Budget and velocity limits still apply.
- A payment started just before the 15 minute limit could overlap with a new preflight for the same order.
- If saving a preflight fails, its reservation can block that order for up to 15 minutes. A retry with the same idempotency key still works.
- A denied settlement keeps its budget reserved.
- A short window remains between the settlement check and the payment; provider verification is not rechecked.

## Later

- [x] Release holds when approvals expire (materialize expiry path)
- [x] Material amount (≥20% vs related prior, same agent+provider, 24h) → `REVIEW` + `MATERIAL_AMOUNT_CHANGE`
- [x] Material recipient (catalog `payTo` snapshot differs) → `BLOCK` + `MATERIAL_RECIPIENT_CHANGE`
- [ ] Redis short-lived velocity cache (Postgres remains authoritative per ADR-0004)

## Honesty

- Idempotency key reuse with the **same** body remains a successful replay of the stored decision (not a risk BLOCK).
- A **new** idempotency key does not make a purchase new. Whether it is a duplicate follows the M5 table (before M5 merges: any identical fingerprint is blocked).
- Daily and monthly budget checks both use OPEN holds + SETTLED amounts under one agent advisory lock.
