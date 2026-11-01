# Team Skill Strategy: What Belongs Where?

| Artifact | Load/execute mechanism | Use |
|---|---|---|
| `AGENTS.md` | Repository instruction file | Always-needed architecture and safety rules |
| `adr/` | Read when decision is relevant | Why architecture is chosen |
| `engineering/AI_ENGINEERING_HARNESS.md` | Read for workflow setup | End-to-end engineering procedure |
| `.agents/skills/<name>/SKILL.md` | Codex/VS Code-discoverable skill | On-demand repeatable instructions |
| `.claude/skills/<name>/SKILL.md` | Claude Code-discoverable skill | On-demand repeatable instructions |
| `scripts/` | Executable shell/Node | Deterministic verification |
| `.github/workflows/` | GitHub Actions | Non-bypassable CI |
| GitHub issue | Per-task requirement | Scope and acceptance |

**Portability:** `.agents/skills/` is the canonical repository directory in this package (recognized by Codex and VS Code). If a developer chooses Claude Code, mirror the selected Skill folders into `.claude/skills/` as part of tool setup; don't maintain two divergent copies manually. `skills/` alone from the previous package was an illustrative location and may not be auto-discovered.

## Keep five initial skills max

- `implement-backend-feature` (already included)
- `security-review-payment-change` (already included)
- `review-pull-request` (new)
- `database-migration-review` (new)
- `release-readiness` (new)

Only create more skills when a repeated manual process causes real errors/time loss.

## Evaluation discipline

Run each new/edited skill on two representative issues and one adversarial issue. Compare:
- correct invocation;
- acceptance-criteria coverage;
- quality gate pass rate;
- security findings;
- tokens/time consumed.

Skills can contain unsafe instructions or scripts. Audit all third-party skills before installation. Never let a skill overwrite repo policies or grant itself more tool permissions.

## Source

- https://learn.chatgpt.com/docs/build-skills
- https://code.visualstudio.com/docs/agent-customization/agent-skills
- https://www.anthropic.com/engineering/claude-code-best-practices
- https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals
