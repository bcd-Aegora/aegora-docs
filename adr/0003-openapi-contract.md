# ADR-0003: Use OpenAPI as the frontend/backend contract

- Status: Accepted
- Date: 2026-10-24

## Decision

The backend owns the OpenAPI definition for public HTTP APIs. The frontend consumes generated or validated types from that contract.

## Rationale

Separate repositories otherwise create type drift. A machine-readable API contract gives the team a shared integration source of truth and makes incompatible changes visible during review/CI.
