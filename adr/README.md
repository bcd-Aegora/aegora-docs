# Architecture Decision Records

Use ADRs for decisions that are cross-cutting, important or expensive to reverse.

Filename:
`NNNN-short-title.md`

Statuses:
- Proposed
- Accepted
- Superseded
- Deprecated

Create an ADR for changes to:
- repo/service boundaries;
- persistence technology;
- authentication model;
- policy semantics;
- blockchain responsibility;
- public API versioning;
- custody/signing;
- queue/event model.

Do not create ADRs for trivial library changes.

## Index

| ADR | Topic |
|---|---|
| [0001](0001-use-modular-monolith.md) | Modular monolith for the backend |
| [0002](0002-hybrid-onchain-offchain.md) | Hybrid on-chain / off-chain data model |
| [0003](0003-openapi-contract.md) | OpenAPI as the frontend/backend contract |
| [0004](0004-postgresql-system-of-record.md) | PostgreSQL as the operational system of record |
| [0005](0005-separate-two-acp-concerns-and-ahp.md) | Separate editor ACP, AHP, and commerce ACP |
| [0006](0006-use-risk-tiered-ai-engineering-harness.md) | Risk-tiered AI engineering harness |
| [0007](0007-prioritize-x402-v2-and-defer-acp-commerce.md) | x402 V2 first; defer ACP-Commerce |
| [0008](0008-nestjs-prisma-bullmq.md) | NestJS, Prisma, and BullMQ |
| [0009](0009-decision-vocabulary-allow-review-block.md) | Decision vocabulary `ALLOW` / `REVIEW` / `BLOCK` |
| [0010](0010-controlled-signer-payment-enforcement.md) | Controlled signer + `AegoraPaymentManager` |
| [0011](0011-sync-lifecycle-to-registry.md) | Sync lifecycle changes to `AegoraRegistry` (Accepted — phased) |
| [0012](0012-authentication-model.md) | Portable OIDC console BFF, signed demo bridge, no shared human bearer (Proposed) |
| [0013](0013-workspace-invite-email-via-ses.md) | Workspace invite email via Mailgun behind a port, off by default (Proposed) |
| [0014](0014-onchain-protocol-v2.md) | On-chain protocol V2: pure Foundry + Slither, modular multi-asset contracts (Accepted) |
| [0015](0015-webhook-signing-secret-custody.md) | Webhook signing secrets encrypted at rest, not hashed (Proposed) |
| [0016](0016-api-key-scopes.md) | API keys are scoped principals, not their creator; default-deny routes (Proposed) |
| [0017](0017-sync-lifecycle-to-registry-v2.md) | Sync agent, provider and policy changes to the Protocol V2 Registry (Proposed) |
| [0018](0018-wallet-signed-approvals.md) | Approvers sign REVIEW payments with their own wallet (Proposed) |
| [0019](0019-x402-url-services-backend-gated.md) | Gate x402 URL service payments in the backend on testnet (Proposed) |

Team-wide string vocabulary: [`architecture/NAMING.md`](../architecture/NAMING.md).
