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

## Index (selected)

| ADR | Topic |
|---|---|
| [0009](0009-decision-vocabulary-allow-review-block.md) | Decision vocabulary `ALLOW` / `REVIEW` / `BLOCK` |
| [0010](0010-controlled-signer-payment-enforcement.md) | Controlled signer + `AegoraPaymentManager` |
| [0011](0011-sync-lifecycle-to-registry.md) | Sync lifecycle changes to `AegoraRegistry` (Accepted — phased) |
| [0012](0012-authentication-model.md) | Authentication model: portable OIDC console BFF, signed demo bridge, no shared human bearer (Proposed) |
| [0013](0013-workspace-invite-email-via-ses.md) | Workspace invite email via Mailgun behind a port (SES kept as alternative), off by default (Proposed) |

Team-wide string vocabulary: [`architecture/NAMING.md`](../architecture/NAMING.md).
