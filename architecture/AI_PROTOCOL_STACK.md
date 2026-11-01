# Protocol Stack: ACP (Editor), AHP, MCP and Commerce ACP

**Status:** Architecture guidance, not a claim that any protocol service has been deployed.

## 1. Acronym disambiguation

| Name | Scope | Role in Aegora | Recommendation |
|---|---|---|---|
| **ACP — Agent Client Protocol** | Editor/IDE ↔ coding agent | Developer tooling | Use an existing supported integration where useful |
| **AHP — Agent Host Protocol** | Multiple clients ↔ shared agent-session host | Optional team coding infrastructure | Document now; pilot only if multi-client session handoff is needed |
| **MCP — Model Context Protocol** | Agent ↔ tool/data provider | Approved GitHub/docs/test-context integrations | Restrict and allowlist tools |
| **ACP — Agentic Commerce Protocol** | Buyer-agent/merchant/PSP commerce and delegated checkout | Future product adapter | Study/preserve adapter boundary; out of V1 settlement scope |
| **x402 V2** | HTTP paid-resource request/response + settlement | Aegora's V1 paid-API demonstration | Build and test as the primary payment path |

## 2. Developer-tool architecture

```mermaid
flowchart TB
    IDE[IDE supporting ACP] <-->|ACP: single client-to-agent| Coding[Codex or other ACP Agent]
    Coding --> Repo[Scoped repository/worktree]
    Coding <-->|MCP tool calls| Tools[Allowlisted GitHub / docs / local-dev tools]
    Coding --> Verify[Local scripts, tests, lint, build]
    Verify --> CI[GitHub Actions / PR review]

    OtherClient[Optional second IDE / CLI / Web client] <-->|AHP only if shared sessions needed| Host[Existing AHP Host]
    IDE -. optional alternative AHP client .-> Host
    Host <-->|ACP or agent-specific backend| Agent2[Agent runtime]
```

Do **not** assume ACP and AHP must run simultaneously. Most teams need only their preferred IDE agent. AHP is an optional collaboration and continuity capability.

## 3. What AHP does and does not solve

AHP provides:
- host-authoritative synchronized session state;
- client subscriptions;
- coordinated tool permission responses;
- reconnect/replay and session continuity;
- display-ready agent-agnostic state.

AHP does **not** provide:
- agent-to-agent business workflows;
- payment authorization;
- shared Git branches, file-locking or safe concurrent code edits;
- distributed transaction consistency;
- automatic quality checks;
- a substitute for GitHub Issues/PRs.

Microsoft's documentation explicitly describes ACP as point-to-point and AHP as multi-client coordination. An AHP host may speak AHP upstream to clients and ACP downstream to a coding agent.

## 4. Recommended developer rollout

### Phase 1 — now
- Every developer chooses one coding environment they can use reliably.
- Set up repository `AGENTS.md`.
- Add repeatable commands and CI.
- Use Git worktrees for independent tasks rather than shared agent sessions.
- Configure MCP only for tools actually needed; grant read-only access where feasible.

### Phase 2 — optional
- Test editor/agent interoperability using a supported ACP client (e.g., JetBrains or Zed) and an agent from its compatible registry.
- Use the client documentation for setup; ACP support is implementation-specific.

### Phase 3 — only on demonstrated need
- Pilot an existing AHP host when developers truly need to hand off or jointly observe the **same live session** across clients/devices.
- Verify its authentication, access control, network exposure, replay privacy, log retention, permission routing and resilience before using real repositories.

## 5. Security boundaries

The coding agent must not be allowed to:
- read production secrets, mainnet signing credentials or personal tokens;
- blindly follow instructions embedded in fetched issues/PRs/web pages;
- deploy from a PR job containing untrusted code with deployment credentials;
- silently relax CI or authorization checks;
- merge its own unreviewed payment/contract changes.

ACP/AHP are transports/session infrastructures, not a trusted authority boundary for financial actions. Tool access still needs least privilege.

## Official references

- https://agentclientprotocol.com/
- https://zed.dev/acp
- https://www.jetbrains.com/help/ai-assistant/acp.html
- https://microsoft.github.io/agent-host-protocol/guide/ahp-and-acp.html
- https://microsoft.github.io/agent-host-protocol/guide/what-is-ahp.html
- https://modelcontextprotocol.io/
