# Security Engineering Baseline

## Threat assumptions

Assume:
- AI agents can be wrong or compromised;
- providers can be malicious;
- retries happen;
- credentials can leak;
- blockchain state is public;
- settlement does not prove service quality.

## Mandatory controls

- deterministic policy authority;
- transaction and aggregate limits;
- provider controls;
- pause/revoke;
- workspace authorization;
- idempotency/replay defense;
- audit trail;
- no raw keys in DB;
- secret management;
- hashes/non-sensitive references on-chain;
- rate limiting where exposed.

## Sensitive reviews

Require explicit review for:
- authorization;
- policy rules;
- approvals;
- wallets/signing;
- payment orchestration;
- smart-contract permissions;
- replay/idempotency.

Never commit `.env`, private keys, mnemonics, provider secrets or production tokens.

## Local OIDC (Auth0)

Human console login against Auth0: [AUTH0_LOCAL_OIDC.md](AUTH0_LOCAL_OIDC.md). Do not put Auth0 client secrets in the browser or in git.
