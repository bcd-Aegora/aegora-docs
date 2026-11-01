# ADR-0002: Use a hybrid on-chain/off-chain data model

- Status: Accepted
- Date: 2026-10-24

## Decision

PostgreSQL stores authoritative operational application data. Blockchain stores only compact verification-relevant commitments and references.

On-chain:
- policy commitments/revocations;
- provider/identity references where justified;
- receipt/evidence anchors;
- settlement-related evidence/events.

Off-chain:
- users/workspaces;
- policy JSON;
- private prompts;
- provider payloads;
- approvals/comments;
- telemetry/analytics.

Sensitive/private content must never be placed on-chain.
