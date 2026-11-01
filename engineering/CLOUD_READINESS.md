# Cloud Readiness and Deployment Strategy

**Status:** future deployment plan; no environment has been provisioned by this documentation.

## Deployment targets

- **Local required:** Postgres + Redis only if needed + backend + frontend + local Hardhat node. Prioritize the assignment's local Hardhat deployment.
- **Shared staging:** Dockerized backend, isolated database, test wallet, staging frontend, protected secrets and a non-mainnet RPC.
- **Public sandbox/demo:** testnet (e.g. Base Sepolia) *in addition to*, not replacing, the assessed local Hardhat setup.
- **Production real money:** explicitly out of scope until separate security, custody, legal/regulatory and incident-response reviews.

## Cloud-friendly application design from Sprint 1

- stateless API processes; separate async worker process only as needed;
- environment-based configuration with validated startup schema;
- managed Postgres and optional Redis;
- Docker multi-stage builds; nonroot runtime; small images;
- no private keys or credentials in source, Docker images or front-end environment;
- migrations as an explicit release step with backup/rollback planning;
- `/health/live` and `/health/ready` endpoints;
- structured logs + correlation IDs and useful metrics;
- signed/least-privilege deployment identity (prefer GitHub Actions OIDC over long-lived secrets);
- separate dev/staging/demo data and credentials;
- manual approval for deploys with financial or security implications.

## Baseline topology

```mermaid
flowchart TB
  User[Browser] --> FE[Next.js hosting]
  FE --> API[Containerized backend API]
  Agent[Sandbox agent] --> API
  API --> PG[(Managed PostgreSQL)]
  API --> Redis[(Managed Redis - optional)]
  API --> RPC[Testnet / Hardhat RPC]
  API --> Paid[Paid API / x402 facilitator]
  Worker[Background workers - optional] --> PG
  Worker --> Redis
  API --> OTel[Logs + Metrics + Traces]
```

## Cloud provider selection

Possible starting points: Vercel for Next.js, and a container platform / managed Postgres for backend (Render, Railway, Fly.io or AWS ECS/RDS). Choose based on region, budget, deployment permission and existing AWS experience. **No cloud vendor has been selected by this file.** Keep runtime container-ready so switching is possible.

## Release evidence

- reproducible build and dev environment;
- CI passing at a pinned commit;
- smoke test with test-wallet/testnet transactions;
- schema migration verified;
- environment configuration checked;
- transaction correlation ID visible in logs;
- rollback and incident contacts documented.
