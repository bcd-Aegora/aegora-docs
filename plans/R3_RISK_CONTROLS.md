# R3 Risk Controls

**Status:** M1–M4 done (risk snapshot, budget holds, incidents / repeated failures)  
**Objective:** Real duplicate/replay + velocity + spend windows so policy `BLOCK` reasons are not stubbed away.

## M1 — Risk snapshot from ledger

- [x] `PrismaRiskAdapter` replaces always-zero `StubRiskAdapter` in production wiring
- [x] Duplicate/replay: prior `payment_requests` with the same `requestFingerprint` for the agent → `isDuplicate`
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

## Later

- [x] Release holds when approvals expire (materialize expiry path)
- [x] Material amount (≥20% vs related prior, same agent+provider, 24h) → `REVIEW` + `MATERIAL_AMOUNT_CHANGE`
- [x] Material recipient (catalog `payTo` snapshot differs) → `BLOCK` + `MATERIAL_RECIPIENT_CHANGE`
- [ ] Redis short-lived velocity cache (Postgres remains authoritative per ADR-0004)

## Honesty

- Idempotency key reuse with the **same** body remains a successful replay of the stored decision (not a risk BLOCK).
- Same fingerprint with a **new** idempotency key is treated as duplicate/replay and should `BLOCK`.
- Daily and monthly budget checks both use OPEN holds + SETTLED amounts under one agent advisory lock.
