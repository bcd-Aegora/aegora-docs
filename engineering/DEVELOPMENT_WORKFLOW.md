# Development Workflow

## Work lifecycle

`Backlog -> Ready -> In Progress -> In Review -> Verified -> Done`

An issue is Ready only when it has:
- context/problem;
- bounded scope;
- acceptance criteria;
- dependencies;
- owner;
- test expectation.

## Branching

Use trunk-based development with short-lived branches:

- `feat/123-policy-versioning`
- `fix/201-idempotency-race`
- `chore/88-ci-cache`

Avoid member branches and a long-running `develop`.

## Pull request rules

- one coherent behavior change;
- link issue;
- explain behavior and risk;
- identify API/schema/contract changes;
- include verification evidence;
- CI green;
- at least one human review;
- code-owner review for sensitive paths.

Prefer squash merge.

## Commit style

Recommended Conventional Commits:
- `feat(policy): add daily budget rule`
- `fix(preflight): prevent duplicate decision`
- `test(agent): cover revoked state`
- `docs(adr): record policy versioning`
- `chore(ci): cache dependencies`

## Definition of Ready

Before coding:
- acceptance criteria testable;
- architecture uncertainty resolved or ADR proposed;
- API impact identified;
- schema impact identified;
- security impact considered.

## Definition of Done

- behavior complete;
- tests updated;
- lint/typecheck/build pass;
- migrations reproducible;
- OpenAPI updated if needed;
- logs/metrics appropriate;
- docs/ADR updated if needed;
- review complete;
- CI green.
