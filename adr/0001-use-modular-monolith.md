# ADR-0001: Use a modular monolith for the backend

- Status: Accepted
- Date: 2026-10-24

## Context

Aegora contains policy, risk, trust, payments, approvals, providers and receipts, but the first implementation is owned by four developers and must deliver a tightly integrated DApp.

## Decision

Use one deployable backend with explicit domain modules and Ports-and-Adapters boundaries.

## Why

A modular monolith gives:
- simple deployment;
- simpler transactions;
- easier local development;
- clear internal ownership;
- lower integration overhead.

Microservices would add networking, distributed failure modes, duplicated CI/CD, more secrets and observability work.

## Consequence

Cross-module calls must use public module interfaces. No module may import another module's private infrastructure/repository implementation.
