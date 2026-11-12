# Aegora Canonical Naming

**Status:** accepted team vocabulary  
**Owners:** Role A (API/docs), Role B (contracts), Role C (frontend labels)

Use these names in code, OpenAPI, ABIs, UI domain types, tests, and issues.  
Prefer clarity and one vocabulary everywhere. Product/docs names win over older drafts when they conflict.

## 1. Governance decisions (ADR-0009)

| Canonical (API / DB / UI) | Meaning |
|---|---|
| `ALLOW` | Within policy; payment may proceed |
| `REVIEW` | Human approval required; must not settle yet |
| `BLOCK` | Refused; must not settle |

- Enum name in code: `Decision`
- Never treat `REVIEW` as `ALLOW`
- Do not introduce alternate decision enums in APIs or UI domain types
- Pure evaluator: `evaluatePolicy` in backend `modules/policies/domain` (no I/O)
- Reason codes include hard blocks plus `APPROVAL_REQUIRED` / `ALLOW_WITHIN_POLICY`

## 2. Preflight

| Canonical | Meaning |
|---|---|
| `preflight` | Governance evaluation **before** signing/settlement |
| `POST /v1/preflight` | HTTP endpoint that returns a `Decision` + reason codes |

## 3. Agent lifecycle

| Canonical status | Meaning |
|---|---|
| `ACTIVE` | May request spend subject to policy |
| `PAUSED` | Temporarily fail-closed in preflight |
| `REVOKED` | Terminal; no new policies; preflight fail-closed |

## 4. Policy versions

| Canonical status | Meaning |
|---|---|
| `ACTIVE` | Current version used by preflight |
| `SUPERSEDED` | Historical immutable version retained for evidence |

- Field: `policyHash` — SHA-256 of canonical policy JSON
- Money fields: integer **base units as decimal digit strings** (e.g. `"1000000"`), never floats

## 5. Human approval outcomes

These are **not** preflight decisions:

| Canonical | Meaning |
|---|---|
| `PENDING` | Waiting for a human |
| `APPROVED` | Human authorized this request |
| `REJECTED` | Human refused this request |
| `EXPIRED` | Approval window elapsed |

## 6. Smart contracts (ADR-0010)

| Canonical contract | Responsibility |
|---|---|
| `AegoraRegistry` | Agent/provider/policy references, status, hard-limit commitments, evidence anchors |
| `AegoraPaymentManager` | Bound payment authorizations, replay protection, governed settlement gate |

Do not introduce separate top-level `PolicyRegistry` / `ProviderRegistry` / `ReceiptRegistry` contracts.

Env vars:

- `AEGORA_REGISTRY_ADDRESS`
- `AEGORA_PAYMENT_MANAGER_ADDRESS`

## 7. Workspace scoping

| Canonical | Meaning |
|---|---|
| `X-Workspace-Id` | Required header for workspace-scoped APIs |
| `userSubject` | OIDC subject of the caller |
| `workspaceId` | Workspace primary key |

## 8. Error envelope

```json
{
  "error": {
    "code": "AGENT_NOT_FOUND",
    "message": "Agent not found",
    "correlationId": "…"
  }
}
```

- Header / correlation field: `x-request-id` / `correlationId`
- Stable machine `code` values live in backend `ErrorCodes`

## 9. When naming conflicts appear

1. Prefer this file + ADRs over older README sketches.
2. Prefer `aegora-docs` over local repo PRD copies.
3. Choose the clearer engineering name; update this file and keep a single enum in code.
