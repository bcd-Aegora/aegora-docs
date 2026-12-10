<p align="center">
  <img src="https://github.com/bcd-Aegora/aegora-frontend/raw/main/public/aeri/aegora-brand-mark.png" alt="Aegora" width="128" />
</p>

# Aegora — Product and Engineering Documentation

**Status:** planning baseline and implementation specification. A feature written here is a requirement, not proof that a repo has shipped it. Current runbooks live in each product repo's `README.md`.

This is the **canonical source of truth** shared by the five Aegora repositories. Do not maintain independent conflicting PRDs in the backend and frontend.

## Read in this order

1. [Product requirements](PRD.md)
2. [System architecture](architecture/ARCHITECTURE.md)
3. [Canonical naming](architecture/NAMING.md)
4. [Interface ownership](architecture/INTERFACES.md)
5. [Agent/commerce protocols](architecture/AI_PROTOCOL_STACK.md)
6. [Architecture decisions](adr/README.md)
7. [Team engineering workflow](engineering/DEVELOPMENT_WORKFLOW.md)
8. [AI-assisted engineering](engineering/AI_ENGINEERING_HARNESS.md)
9. [Role A plan](plans/ROLE_A_FIRST_SPRINT.md)
10. [Deployment strategy](engineering/CLOUD_READINESS.md)

## Repo ownership

- [`aegora-backend`](https://github.com/bcd-Aegora/aegora-backend): backend modules, API, database, workers, SDK and adapters
- [`aegora-frontend`](https://github.com/bcd-Aegora/aegora-frontend): Next.js UI
- [`aegora-contracts`](https://github.com/bcd-Aegora/aegora-contracts): Solidity/Foundry (Protocol V2) and deployments
- [`.github`](https://github.com/bcd-Aegora/.github): organization-wide GitHub policies

## Documentation rule

New requirements change the PRD; important design choices change an ADR; public API changes update the API specification in the owning repo; Solidity changes update the ABI/deployment manifest. Avoid duplicating authoritative data across repos.

## Coding agents

See [`AGENTS.md`](AGENTS.md). The same **Explain after coding** section is mirrored in each Aegora product repo so any coding agent (not only Cursor) keeps that teaching-style recap behavior.
