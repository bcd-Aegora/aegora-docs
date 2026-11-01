# Role A — First Sprint / First Vertical Slice

**Objective:** `Create Agent → Version Policy → Preflight Decision → Persist Evidence`. Integrate a real provider/risk/payment adapter only after this slice is working. No smart-contract deployment is required to validate the first pure policy use case.

## Issues (suggested)

| ID | Feature | Acceptance | Risk |
|---|---|---|---|
| A-01 | Domain/API conventions | DTO validation, typed errors, correlation ID; OpenAPI stub | Medium |
| A-02 | Workspace-authorized agent CRUD | Cross-workspace request blocked; pause/revoke enforced | High |
| A-03 | Immutable policy versions | v1/v2 history; active pointer; stable canonical hash | High |
| A-04 | Pure policy evaluator | 3 decisions + typed reasons; all boundaries tested | High |
| A-05 | Preflight orchestration | Idempotent request; same request = same decision ID | Critical |
| A-06 | Decision persistence/audit | request fingerprint, policyVersion, actor and timestamps | High |
| A-07 | Test harness | unit, integration, rejected auth + concurrency tests | High |
| A-08 | FE contract handoff | OpenAPI schema; generated TS type consumed by FE | Medium |

## Explicit non-goals

- No raw signing keys in DB.
- No on-chain enforcement claims without actual execution control.
- No x402/ACP-Commerce support claim based on mocked UI.
- No LLM deciding ALLOW/REVIEW/BLOCK.

## Contract interface expectations

Member B (contracts): hash/registry ABI semantics and deployment manifest.
Member C (frontend): agent/policy UI consumes generated API types; no local policy authority.
Member D (integration/risk): typed risk snapshot and x402 adapter contract.

## Done criteria

- All eight A-items demonstrated through APIs/tests.
- At least one ALLOW, REVIEW and BLOCK trace.
- A revoked agent fails preflight.
- Out-of-workspace agent lookup fails.
- Duplicate requests do not reserve twice or generate duplicate authorizations.
- A sample historical decision resolves its exact policy version.
- CI green after clean install.
- No developer can bypass review for sensitive code.
