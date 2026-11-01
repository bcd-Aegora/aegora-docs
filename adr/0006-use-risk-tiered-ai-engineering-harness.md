# ADR-0006: Use a risk-tiered AI engineering harness

- Status: Accepted for team workflow
- Date: 2026-10-25

## Decision

Adopt issue-first, plan-before-edit for high-risk tasks, isolated branches/worktrees, deterministic verification, independent diff review, protected PR/CI gates and staging smoke tests.

## Alternatives rejected

- Direct AI pushes to main.
- Agent-generated feature and tests as sufficient approval.
- A permanently running multi-agent framework before any application code.
- Heavy human plan approval on trivial documentation tasks.

## Consequences

- More traceability and lower integration uncertainty.
- Some review/CI overhead is intentional for financial code.
- Start with 5 skills at most; script repeated checks; revise workflow using observed metrics.
