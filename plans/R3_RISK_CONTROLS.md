# R3 Risk Controls

**Status:** M1 done · M2 budget reservation done  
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

## Later

- [x] Release holds when approvals expire (materialize expiry path)
- [ ] Monthly budget reservation parity
- [ ] Repeated-failure / incident state
- [ ] Redis short-lived velocity cache (Postgres remains authoritative per ADR-0004)
- [ ] Demo criteria: one duplicate/replay rejected visibly in FE (live: Try same intent twice)

## Honesty

- Idempotency key reuse with the **same** body remains a successful replay of the stored decision (not a risk BLOCK).
- Same fingerprint with a **new** idempotency key is treated as duplicate/replay and should `BLOCK`.
- Daily budget reservation is authoritative for concurrency; monthly spend is still SETTLED-only until reserved the same way.
