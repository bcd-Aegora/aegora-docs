# Data Model Guidance

## Core tables

- `workspaces`
- `users`
- `workspace_memberships`
- `agents`
- `wallets`
- `policies`
- `providers`
- `services`
- `payment_requests`
- `policy_decisions`
- `approval_requests`
- `transactions`
- `receipts`
- `service_metrics`
- `risk_events`
- `audit_events`

## Policy versioning

A change creates a new policy version.

Recommended fields:
- `id`
- `agent_id`
- `version`
- `policy_json`
- `policy_hash`
- `status`
- `active_from`
- `expires_at`
- `supersedes_policy_id`
- `chain_tx`
- `created_at`

Historical policy context must remain reproducible.

## Transaction consistency

Use DB transactions for state that must commit atomically.

For asynchronous external side effects, prefer outbox/job patterns rather than pretending an external call and DB write are atomic.

## Sensitive data

Do not store:
- wallet private keys;
- seed phrases;
- bearer tokens in plaintext;
- sensitive raw prompts without a specific approved retention requirement.
