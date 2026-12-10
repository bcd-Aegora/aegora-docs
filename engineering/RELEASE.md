# Release and Deployment Discipline

## Environments

- local;
- CI;
- shared dev/test;
- public sandbox/testnet;
- mainnet only after a separate security/regulatory decision.

## Release gate

- CI green;
- migrations tested;
- no committed secrets;
- deployment addresses pinned;
- env vars documented;
- smoke test complete;
- recovery notes available;
- seed/demo setup reproducible.

## Deployment direction

Backend:
- container image;
- managed PostgreSQL;
- managed Redis;
- secret manager;
- structured logging/error tracking.

Frontend:
- managed Next.js hosting.

Contracts:
- local Anvil (Foundry) chain (`31337`) for local baseline;
- Base Sepolia testnet (`84532`) for public demo;
- deterministic CREATE2 deployment manifest.
