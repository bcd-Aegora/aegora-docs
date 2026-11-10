# Aegora Architecture

## Architecture style

Aegora uses a **Hybrid On-chain/Off-chain Architecture**.

The backend uses a **Modular Monolith with Hexagonal (Ports-and-Adapters) Architecture**. Background operations use event-driven workers.

## System view

```mermaid
flowchart LR
    Human[Owner / Approver / Provider] --> Web[Next.js Console]
    Agent[AI Agent] --> SDK[Aegora SDK / Gateway]
    Web --> API[Aegora Backend]
    SDK --> API

    API --> PG[(PostgreSQL)]
    API --> Redis[(Redis / Queue)]
    API --> Chain[Solidity Contracts]
    API --> Pay[x402 Adapter]
    Pay --> Provider[Paid API / MCP Service]
    Pay --> Wallet[Scoped Test Wallet]
    Redis --> Worker[Workers]
    Worker --> PG
    Worker --> Chain
```

## Backend module view

```mermaid
flowchart TB
    Transport[HTTP / Webhook / Job Adapters]
    subgraph Core[Aegora Modular Monolith]
      Identity[Identity & Workspaces]
      Agents[Agents]
      Policies[Policies]
      Preflight[Preflight]
      Approvals[Approvals]
      Providers[Providers & Services]
      Risk[Risk]
      Trust[Trust]
      Payments[Payments]
      Tx[Transactions & Receipts]
      Audit[Audit]
    end

    Transport --> Agents
    Transport --> Policies
    Transport --> Preflight
    Transport --> Approvals
    Transport --> Providers

    Preflight --> Agents
    Preflight --> Policies
    Preflight --> Risk
    Preflight --> Trust
    Preflight --> Approvals
    Preflight --> Payments
    Payments --> Tx
    Tx --> Audit

    Core --> Ports[Ports]
    Ports --> DB[(PostgreSQL Adapter)]
    Ports --> Cache[(Redis Adapter)]
    Ports --> Blockchain[Blockchain Adapter]
    Ports --> X402[x402 Adapter]
```

## Dependency rule

`Transport -> Application -> Domain -> Ports <- Infrastructure Adapters`

Modules may call another module's public application interface. They may not reach into another module's internal repository/ORM implementation.

## Data placement

### PostgreSQL
Authoritative application state:
- users/workspaces;
- agents;
- wallet metadata;
- policies;
- providers/services;
- payment requests;
- decisions;
- approvals;
- transactions;
- receipts;
- metrics;
- risk events;
- audit events.

### Redis
Ephemeral coordination only:
- idempotency;
- velocity windows;
- queue jobs;
- short-lived locks;
- justified caches.

### Blockchain
Compact verification-relevant evidence and governed settlement:
- `AegoraRegistry` — agent/provider/policy references, status, commitments;
- `AegoraPaymentManager` — bound payment authorizations and settlement gate;
- receipt/evidence anchors and transaction events/references.

Never store sensitive prompts, full service responses or PII on-chain.  
Canonical names: [NAMING.md](NAMING.md). Enforcement model: [ADR-0010](../adr/0010-controlled-signer-payment-enforcement.md).

## Why not microservices

The team has four developers and one tightly coupled product. Microservices would add distributed failure modes, duplicated CI/CD, networking, service discovery, secrets and observability overhead.

A modular monolith preserves explicit boundaries while keeping delivery reliable. A module can be extracted later if a real independent scaling/release/ownership need appears.
