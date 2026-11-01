# ADR-0004: Use PostgreSQL as the operational system of record

- Status: Accepted
- Date: 2026-10-24

## Decision

Use PostgreSQL for durable application/financial state. Redis is non-authoritative and used for queues, short-lived idempotency/velocity state and justified caches.

## Consequence

Durable transaction evidence must not exist only in Redis.
