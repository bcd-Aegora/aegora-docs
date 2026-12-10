# Testing Strategy

## Unit tests
Focus on:
- policy rules;
- state transitions;
- budget calculations;
- reason-code selection;
- canonical hashing.

## Application tests
Focus on:
- create/version policy;
- preflight orchestration;
- approval creation;
- idempotency;
- authorization.

## Integration tests
Focus on:
- PostgreSQL repositories;
- Redis/idempotency;
- API routes;
- blockchain adapter against local Anvil (Foundry).

## E2E
Minimum:
1. create agent;
2. create policy;
3. ALLOW;
4. REVIEW;
5. approve;
6. BLOCK;
7. inspect audit/transaction timeline.

Every fixed critical/demo bug should receive a regression test.
