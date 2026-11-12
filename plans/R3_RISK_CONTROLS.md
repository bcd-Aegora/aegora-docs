# R3 Risk Controls

**Status:** M1 done (deterministic risk snapshot for preflight)  
**Objective:** Real duplicate/replay + velocity + spend windows so policy `BLOCK` reasons are not stubbed away.

## M1 — Risk snapshot from ledger (this cut)

- [x] `PrismaRiskAdapter` replaces always-zero `StubRiskAdapter` in production wiring
- [x] Duplicate/replay: prior `payment_requests` with the same `requestFingerprint` for the agent → `isDuplicate`
- [x] Velocity: count of agent `payment_requests` in the last hour → `requestsInLastHour`
- [x] Spend windows: sum of `SETTLED` transaction `amountBaseUnits` for today / calendar month (UTC)
- [x] Unit tests for snapshot logic; preflight service tests for duplicate + velocity BLOCK paths
- [x] Indexes for fingerprint / velocity / settled-spend lookups (`StubRiskAdapter` kept for e2e isolation)

## Later (not this cut)

- [ ] Atomic budget reservation under concurrency (fail-closed reservation row)
- [ ] Repeated-failure / incident state
- [ ] Redis short-lived velocity cache (Postgres remains authoritative per ADR-0004)
- [x] E2E: same fingerprint + new idempotency key → `DUPLICATE_REQUEST` BLOCK (`InMemoryRiskAdapter`)
- [ ] Demo criteria: one duplicate/replay rejected visibly in FE (live: Try same intent twice)

## Honesty

- Idempotency key reuse with the **same** body remains a successful replay of the stored decision (not a risk BLOCK).
- Same fingerprint with a **new** idempotency key is treated as duplicate/replay and should `BLOCK`.
- Spend counts only **SETTLED** amounts until reservation lands; concurrent ALLOW races can still overspend daily budget.
