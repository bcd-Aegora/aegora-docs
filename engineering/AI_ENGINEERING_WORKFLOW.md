# AI-Assisted Engineering Workflow

AI increases throughput; it does not become the source of truth.

## Flow

### 1. Human defines issue
Include:
- problem;
- acceptance criteria;
- constraints;
- relevant ADR/API/schema;
- module/ownership.

### 2. AI reads before writing
Ask the coding agent to:
- read `AGENTS.md`;
- read relevant ADRs/docs;
- inspect existing code/tests;
- propose a bounded plan;
- list expected files to change.

### 3. Implement one vertical slice
Avoid: "build the whole backend."

Prefer:
"Implement policy version creation/retrieval for issue #42. Do not modify payments. Add migration, tests and OpenAPI changes."

### 4. Automated verification
Run:
- formatter;
- lint;
- typecheck;
- unit/integration tests;
- build.

Then inspect diff for:
- unrelated edits;
- architecture-boundary violations;
- missing authorization;
- replay/idempotency issues;
- secret logging;
- failure-path gaps.

### 5. Human review
Human reviewer checks:
- acceptance criteria;
- architecture;
- security;
- migrations;
- tests;
- readability;
- API compatibility.

An AI second review is useful but does not replace accountable human approval.

### 6. Improve the system
If the same review problem repeats:
- put stable repo-wide rules in `AGENTS.md`;
- create a focused Skill for a repeatable multi-step workflow;
- enforce mechanical rules in CI/static analysis.

## AGENTS.md vs Skills

Use `AGENTS.md` for stable rules applying to most work:
- architecture;
- code rules;
- security constraints;
- test expectations.

Create a Skill only when a workflow is repeated and multi-step, such as:
- implementing a backend feature;
- security-reviewing a payment change;
- preparing a release.

Start with `AGENTS.md`; add Skills after real repetition is visible.
