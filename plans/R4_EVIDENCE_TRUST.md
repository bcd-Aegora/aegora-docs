# R4 Evidence and Trust

**Status:** M1–M4 done  
**Objective:** Persist settlement receipts, wire real provider trust, and expose an audit timeline so demo evidence is not FE mock-only (PRD F11–F13).

## M1 — Off-chain receipt ledger

- [x] `receipts` table keyed by `payment_request_id` / `transaction_id`
- [x] Deterministic `receiptHash` from canonical evidence fields (request fingerprint, policy, settlement, amounts)
- [x] Create receipt when settle reaches `SETTLED` (idempotent on payment request)
- [x] `GET /v1/receipts/:id` and `GET /v1/receipts/by-payment-request/:paymentRequestId` (`payments:read`)
- [x] Unit + payments settle coverage; OpenAPI export + FE sync

## M2 — Evidence anchor (honest modes)

- [x] `EvidenceAnchorPort` with `inprocess` (local mark) and optional `rpc` (`AegoraRegistry.anchorEvidence`)
- [x] Persist `anchorStatus` / `anchorReference` on receipt; never claim on-chain without rpc mode
- [x] Fail-closed: missing registry config → leave unanchored, do not invent tx hashes
- [x] `EVIDENCE_ANCHOR_MODE=inprocess|rpc|off` (default inprocess); settle does not fail on anchor failure

## M3 — Provider trust + metrics

- [x] Replace preflight `StubTrustAdapter` with catalog-backed trust (`providers.verified` + status)
- [x] Record basic service settlement metrics (success/fail counts) for reliability views
- [x] Keep fail-closed: unknown provider → unverified
- [x] `GET /v1/services` includes `settledCount` / `failedCount` / `lastOutcomeAt`
- [x] Provider **evidence profile** at preflight: successes, failures, ownership bind (`payTo`), admin verification — snapshotted on `policy_decisions.trust_evidence` and returned on preflight / audit timeline (cindy-dev)

## M4 — Audit timeline API + FE

- [x] `GET /v1/audit/timeline/:paymentRequestId` reconstructing request → preflight → approval → payment → receipt
- [x] `GET /v1/receipts` workspace list for evidence views
- [x] FE Trust / transaction detail consumes live receipts (retire illustrative-only anchors where live data exists)

## Honesty

- A receipt hash is off-chain evidence until an anchor mode records a mark or registry call.
- `EVIDENCE_ANCHOR_MODE=inprocess` stores `inprocess:<hash>` — not a chain transaction.
- `EVIDENCE_ANCHOR_MODE=rpc` without registry/RPC config leaves `UNANCHORED` (no invented tx hash).
- `PAYMENT_ADAPTER=stub` settlement references are not chain payments.
- Provider `verified` is workspace catalog state, not an external KYC claim.
