# R5 Hardening

**Status:** M1–M2 done · M3–M4 next  
**Objective:** Make the vertical slice demo-reproducible with green CI, honest health, and docs that match what actually runs (PRD §9–10).

## M1 — Reproducible demo + CI e2e

- [x] `scripts/demo-smoke.mjs` against a running API: bootstrap → ALLOW settle+receipt+timeline → REVIEW approve+settle → BLOCK (limit) → DUPLICATE_REQUEST
- [x] Backend README / `docs/DEMO.md` steps for local demo
- [x] Frontend README: list live pages (preflight, payments, trust receipts)
- [x] CI runs `test:e2e` (in-memory Nest modules; no DB required)

## M2 — Health honesty

- [x] Readiness probes report postgres/redis clearly; optional RPC probe is informational (not hard-fail when unset)
- [x] Document health endpoints in DEMO.md
- [x] `/health/ready` check objects include `kind: required|info` and `status: ok|down|skipped`

## M3 — Security basics

- [ ] Confirm no secrets in OpenAPI export / logs paths
- [ ] Production fail-closed: JWT required; dev bootstrap disabled
- [ ] Security headers / correlation ID already present — document residual risks

## M4 — Observability polish

- [ ] Structured log fields for settle/preflight (correlation, workspace, decision) without secrets
- [ ] Smoke checklist mapped to PRD demo success criteria

## Honesty

- Demo smoke assumes `PAYMENT_ADAPTER=stub` and `EVIDENCE_ANCHOR_MODE=inprocess` unless otherwise configured.
- `inprocess:` receipt anchors are not on-chain transactions.
- CI e2e uses in-memory adapters; it does not prove Postgres migrations or RPC settlement.
