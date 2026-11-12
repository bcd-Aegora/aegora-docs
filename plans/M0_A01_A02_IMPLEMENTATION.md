# M0 Implementation Plan — A-01 + A-02

> For agentic workers: implement task-by-task; do not expand into payments or policy evaluator in this slice.

**Goal:** Establish API error/correlation conventions and workspace-authorized agent lifecycle APIs.

**Architecture:** NestJS modular monolith. Domain state transitions stay framework-free. Persistence behind ports; Prisma adapter for runtime; in-memory adapters for unit/API tests without requiring Postgres.

**Tech Stack:** NestJS 12, Prisma 7, Jest, class-validator, OpenAPI via `@nestjs/swagger`.

## Global Constraints

- npm only; Node.js >= 24.9.0
- Decisions elsewhere use ALLOW/REVIEW/BLOCK (ADR-0009)
- No payment signing in this slice (ADR-0010 is docs-only until payments)
- Integer money only when amounts appear; agents slice stores metadata only
- Never store raw private keys

## Tasks

### Task 1 — ADRs

- [x] ADR-0009 decision vocabulary
- [x] ADR-0010 controlled signer enforcement

### Task 2 — A-01 API conventions

- [x] Domain `AppError` + stable error codes
- [x] Global exception filter returning `{ error: { code, message, correlationId } }`
- [x] Request id attached via middleware (before guards)
- [x] Tests for error shape + existing HTTP foundation still green

### Task 3 — A-02 Agents

- [x] Prisma models: Workspace, WorkspaceMembership, Agent
- [x] Agent domain status transitions (pause/revoke)
- [x] Workspace membership authorization for `X-Workspace-Id`
- [x] Endpoints: create/list/get/update/pause/resume/revoke
- [x] Unit + HTTP tests: cross-workspace deny, pause/revoke enforced

### Task 4 — Verify

- [x] lint, typecheck, unit tests, e2e tests, build

### Follow-on (A-03 done 2026-11-10)

- [x] Immutable policy versions + canonical hash + active pointer
- [x] A-04 pure policy evaluator
- [x] A-05/A-06 preflight + decision persistence
- [x] Human approvals for REVIEW (approve/reject/expiry)
- [x] A-07 test harness (rejected auth + concurrent idempotent preflight)
- [x] A-08 FE contract handoff (OpenAPI export + generated TS types)
- [x] R2 M1 payments scaffold (transaction ledger + stub settle; see `R2_PAYMENTS_SCAFFOLD.md`)
