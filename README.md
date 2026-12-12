<p align="center">
  <img src="https://github.com/bcd-Aegora/aegora-frontend/raw/main/public/aeri/aegora-brand-mark.png" alt="Aegora" width="128" />
</p>

# Aegora Product and Engineering Documentation

This repository owns the product requirements, cross-repo architecture and architecture decision records (ADRs). Requirements and ADRs describe intended behavior and decision status. For the current implementation and runnable commands, use the owning repository's README.

## Find the right document

| Topic | Start here |
| --- | --- |
| Product scope, roles and permissions | [PRD](PRD.md) and [canonical naming](architecture/NAMING.md) |
| System boundaries and persistence | [System architecture](architecture/ARCHITECTURE.md), [data model](architecture/DATA_MODEL.md) and [interface ownership](architecture/INTERFACES.md) |
| API and commerce integrations | [API contract](architecture/API_CONTRACT.md) and [agent protocol stack](architecture/AI_PROTOCOL_STACK.md) |
| Human identity and workspace onboarding | [Authentication ADR](adr/0012-authentication-model.md), [local Auth0 setup](engineering/AUTH0_LOCAL_OIDC.md) and [first-run design](specs/2026-12-02-oidc-first-run-workspace-ux-design.md) |
| On-chain enforcement and evidence | [Protocol V2 ADR](adr/0014-onchain-protocol-v2.md), [V2 design](specs/2026-12-09-onchain-protocol-v2-design.md) and [audit package](engineering/PROTOCOL_V2_AUDIT_PACKAGE.md) |
| V2 Registry sync and wallet approvals | [ADR-0017](adr/0017-sync-lifecycle-to-registry-v2.md) and [ADR-0018](adr/0018-wallet-signed-approvals.md), both marked Proposed in the decision records |
| Delivery and operations | [Development workflow](engineering/DEVELOPMENT_WORKFLOW.md), [testing](engineering/TESTING.md), [release](engineering/RELEASE.md) and [incident response](engineering/INCIDENT_RESPONSE_AND_OPS.md) |

See the [ADR index](adr/README.md) for the full decision history and [AGENTS.md](AGENTS.md) for contributor instructions.

## Ownership across repositories

| Repository | Owns |
| --- | --- |
| [aegora-backend](https://github.com/bcd-Aegora/aegora-backend) | API and OpenAPI export, persistence, policy decisions, workers, settlement adapters and SDK |
| [aegora-frontend](https://github.com/bcd-Aegora/aegora-frontend) | Console, browser-facing proxy and API client generated from backend OpenAPI |
| [aegora-contracts](https://github.com/bcd-Aegora/aegora-contracts) | Solidity Protocol V2, exported interfaces and deployment manifests |
| [.github](https://github.com/bcd-Aegora/.github) | Organization profile, GitHub templates and shared contribution policies |

Update the PRD when product requirements change. Record significant design decisions in an ADR. Keep API changes in the backend OpenAPI contract and contract changes in the Solidity repository's exported artifacts. Link to those sources when describing their behavior here.
