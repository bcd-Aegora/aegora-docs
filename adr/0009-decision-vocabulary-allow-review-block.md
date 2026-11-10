# ADR-0009: Use ALLOW / REVIEW / BLOCK as the API decision vocabulary

- Status: Accepted
- Date: 2026-11-10
- Decision owners: Aegora team (Role A)

## Context

Aegora needs one clear governance outcome enum across API, database, OpenAPI, and UI. Longer or dual vocabularies create integration bugs and confuse demos.

## Decision

Public APIs, OpenAPI, persisted `policy_decisions`, and UI domain types use only:

- `ALLOW` — within policy; payment may proceed
- `REVIEW` — human approval required; must not settle yet
- `BLOCK` — refused; must not settle

`REVIEW` is never treated as payment authorization. Settlement requires a separate valid human approval when the decision is `REVIEW`.

Human approval outcomes (`APPROVED` / `REJECTED` / …) are a different enum and must not be mixed with preflight decisions.

## Options considered

### Longer auto/require/reject style names

Pros:

- More literal “workflow” wording

Cons:

- Harder to read in logs and UI
- Conflicts with frontend/docs vocabulary already using ALLOW/REVIEW/BLOCK

### Support two enums forever

Pros:

- None lasting

Cons:

- Doubles tests and OpenAPI surface without product value

## Consequences

Positive:

- One deterministic enum across backend, frontend, and evidence rows
- Clear fail-closed semantics for `BLOCK` and non-settling `REVIEW`

Trade-offs:

- External write-ups that used other labels should cite this ADR as the product vocabulary

## Validation

- OpenAPI `Decision` enum contains only `ALLOW` | `REVIEW` | `BLOCK`
- Policy evaluator unit tests assert all three outcomes
- Frontend `lib/domain/decision.ts` remains the display source of truth for labels
