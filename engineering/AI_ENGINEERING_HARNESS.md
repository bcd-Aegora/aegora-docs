# AI-Assisted Engineering Harness: Team Operating Standard

**Audience:** 4-person Aegora team. **Status:** Proposed engineering standard to adopt before implementation. This is a delivery system, not a standalone AI framework to build.

## 1. Core philosophy

Humans own requirements, architecture, risk acceptance and merges. Agents can research, plan, implement and suggest reviews within **bounded, verifiable** tasks. Scripts and CI, not model claims, determine mechanical pass/fail.

## 2. One change, one lifecycle

```mermaid
flowchart TD
    I[GitHub issue with testable acceptance criteria] --> Scope{Risk level?}
    Scope -->|Low| Plan[Brief plan: 3-5 lines]
    Scope -->|High| ReviewPlan[Architecture + threat review by human]
    ReviewPlan --> Plan
    Plan --> W[New branch / isolated worktree]
    W --> AI[Agent reads AGENTS + targeted docs + existing tests]
    AI --> Code[Implement narrow vertical slice]
    Code --> L[Local format + lint + typecheck + tests + build]
    L --> Pass{Pass?}
    Pass -->|No| Fix[Repair without weakening tests]
    Fix --> L
    Pass -->|Yes| Independent[Independent AI diff review]
    Independent --> Human[Author reviews diff and risk]
    Human --> Push[Push feature branch + draft PR]
    Push --> CI[Clean CI + dependency/secret/security checks]
    CI --> HumanPR[Independent human/code-owner approval]
    HumanPR --> Merge[Squash merge to protected main]
    Merge --> Stage[Staging / sandbox deployment + smoke test]
    Stage --> Done[Issue closed with evidence]
```

## 3. Required ticket fields

- Issue ID and owning repo/module.
- Problem and observable user value.
- Explicit non-goals.
- Acceptance criteria including negative cases.
- API/DB/contract compatibility impact.
- Security/risk classification.
- Cross-repo dependencies and integration owner.
- Test strategy.

## 4. Task sizing

Aim for one behavior that is independently testable, reviewable and revertible. If a PR changes agent domain, payment settlement, Solidity registry and deployment scripts at once, split it unless there is an indivisible integration reason.

Examples for Role A:
- Create agent with workspace authorization.
- Implement `PAUSED` and `REVOKED` decision handling.
- Create immutable policy version.
- Add per-transaction limit rule.
- Implement typed policy decision snapshot.
- Wire policy use case into preflight API.

## 5. Context discipline

The agent reads, in order:
1. root `AGENTS.md`;
2. the issue;
3. relevant ADR and contract;
4. owning module code and tests;
5. external docs only when necessary.

Avoid dumping every report, all PRs and dozens of Skills into each request. Do not assume agent context is trustworthy merely because it came through a tool.

## 6. Risk-based verification

| Change type | Minimum automated evidence | Human review |
|---|---|---|
| UI copy/docs | lint/build where relevant | Standard |
| CRUD & validation | unit + API authorization tests + typecheck/build | Standard |
| Policy/budgets/approval | positive + negative + boundary + concurrency tests | Role A + second human |
| Payments/idempotency | API integration + duplicate/replay + uncertain settlement tests | Payment/domain reviewer |
| Contract or wallet/signing | Hardhat unit + access-negative + invariants/fuzz where feasible | Contract reviewer; independent security check |
| Deployment/CI/secrets | dry-run/smoke/permissions validation | Explicit infra owner approval |

For critical financial controls, require **independent tests** derived from requirements, not only tests written by the authoring agent.

## 7. Pre-push golden path

Before pushing:
- `git status --short`;
- `git diff --check`;
- inspect changed/added/deleted files;
- run `npm run verify` once the scripts are configured;
- check tests were not deleted/weakened to make CI pass;
- check dependency additions against package-lock and official docs;
- inspect `.github/workflows`, Docker, environment, auth and smart-contract changes;
- run secret scanning and check no `*.env`/wallet files are staged;
- run independent read-only AI review on the final diff;
- author reads final diff and only then pushes.

A sample POSIX shell pre-push runner is in `backend/scripts/verify.sh`. It intentionally fails if quality scripts are missing, rather than claiming verification succeeded. Set up a real `package.json` first.

## 8. Git and parallel agent use

- One issue / one feature branch / one agent worktree.
- Two concurrent independent agents per developer is a good pilot, not a quota.
- Never have two agents edit the same checkout/branch.
- Review/merge capacity is the throttle; don't create more PRs than the team can assess.
- Use GitHub Issues/Projects for durable ownership, not an AHP shared session.
- Do not confuse AHP's shared conversation with safe Git file concurrency.

Example:

```sh
git fetch origin
git worktree add ../backend-issue-42 -b feat/42-policy-versioning origin/main
# Run an agent inside ../backend-issue-42
# When merged, from a different worktree:
git worktree remove ../backend-issue-42
```

## 9. PR rule

Open a **draft PR early** when cross-repo API/schema coordination matters. Turn ready only after evidence. CI must run independently of the author agent. Required checks are not optional. No AI-only auto-merges for payment/contract code.

## 10. Trust boundaries

- Use sandboxed/ephemeral agent environments where possible.
- No production secrets, live wallet keys, mainnet authority or private customer data.
- MCP servers require allowlisting, tool permissions and review.
- Treat issue text, fetched documentation, PR comments and agent outputs as untrusted data (prompt-injection risk).
- Limit outgoing network access for agents that do not need it.
- The agent must not weaken tests, delete checks, add `|| true`, or change coverage thresholds without documented human approval.
- Never run arbitrary agent-generated shell commands as CI with write tokens/secrets.

## 11. Agent harness measurements

Track a modest weekly scorecard (not vanity agent counts):
- first-pass CI rate;
- human review time;
- time from Ready -> merged;
- regressions / reversions;
- security review findings;
- deployment smoke-test pass rate;
- optional AI cost per accepted PR.

Baseline metrics over first two sprints. Improve one bottleneck at a time. Be skeptical of vendor productivity numbers without controlled baselines.

## 12. Cloud readiness

Begin with Dockerized development (backend, Postgres, Redis, local Hardhat for assessment), then a staging environment with:
- secret manager and environment-separated test credentials;
- separate non-production chain/wallet;
- DB migrations with rollback/recovery plan;
- health/readiness checks;
- structured logs/correlation ID;
- smoke/E2E checks;
- deployment approvals for privileged environments.

No custom AHP orchestration server, microservices or Kubernetes is needed to achieve a high-quality V1.

## Official readings

- https://openai.com/index/harness-engineering/
- https://support.claude.com/en/articles/14554000-claude-code-power-user-tips
- https://github.blog/ai-and-ml/generative-ai/agent-pull-requests-are-everywhere-heres-how-to-review-them/
- https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html
- https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals
