# R5 Hardening

**Status:** M1–M5 done  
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

- [x] OpenAPI secret scan (checked-in `openapi/openapi.json`); Swagger UI off in production
- [x] Production fail-closed: `JWT_ISSUER`/`JWT_AUDIENCE` required; OIDC always in production; `POST /v1/dev/bootstrap` → 403
- [x] Security headers + `x-request-id`; residual risks in backend `docs/SECURITY.md`

## M4 — Observability polish

- [x] Structured log fields for settle/preflight (`formatGovernanceEvent`: correlation, workspace, decision) without secrets
- [x] Smoke checklist mapped to PRD §10 in backend `docs/DEMO.md` (honest partials for on-chain / contract live path)

## M5 — Deployment (container)

- [x] Multi-stage `Dockerfile`: `build` / `migrate` / `runtime` (nonroot, `/health/live` HEALTHCHECK)
- [x] Compose `--profile app`: migrate then API (local `NODE_ENV=development`; image default production)
- [x] Backend `docs/DEPLOY.md` — local vs production-shaped checklist; no cloud provisioned claim

## Honesty

- Demo smoke assumes `PAYMENT_ADAPTER=stub` and `EVIDENCE_ANCHOR_MODE=inprocess` unless otherwise configured.
- `inprocess:` receipt anchors are not on-chain transactions.
- CI e2e uses in-memory adapters; it does not prove Postgres migrations or RPC settlement.
- Compose `app` profile is local reproducibility only — not staging/testnet.
