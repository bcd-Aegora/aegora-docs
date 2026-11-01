# Research Notes: Real-World AI-Assisted Software Engineering

Reviewed **2026-10-25**. Distinguish **official capability/specification**, **single-team vendor experience**, and **community anecdotes**. Treat vendor benchmark numbers as scoped, not universal guarantees.

## Official specifications

1. ACP (editor/agent): https://agentclientprotocol.com/ — transport/integration, not code quality.
2. Zed ACP: https://zed.dev/acp — practical supported editor integration.
3. JetBrains ACP setup: https://www.jetbrains.com/help/ai-assistant/acp.html — registry/manual agent configuration; verify OS/IDE support.
4. Microsoft AHP: https://microsoft.github.io/agent-host-protocol/guide/ahp-and-acp.html — syncs multi-client sessions, not agent-to-agent tasks.
5. Microsoft AHP 1.0 release: https://github.com/microsoft/agent-host-protocol/releases — protocol version should be pinned/tested per client.
6. Agentic Commerce ACP: https://github.com/agentic-commerce-protocol/agentic-commerce-protocol — merchant checkout and delegated payment protocol.
7. Delegated Payment: https://agentic-commerce-protocol.com/docs/commerce/specs/payment — eligibility/PSP restrictions matter.
8. x402 V2: https://solana.com/docs/payments/agentic-payments/x402 — V2 header differences.

## Engineering teams and technical blogs

9. OpenAI harness engineering (2026-02-11): https://openai.com/index/harness-engineering/ — repository map, mechanical checks, tool feedback loops. Internal speed estimates reflect that project, not a promised multiplier.
10. OpenAI Codex as a platform (2026-08-19): https://developers.openai.com/blog/codex-as-a-platform — agent loop + governed tools.
11. Anthropic Claude Code power user tips: https://support.claude.com/en/articles/14554000-claude-code-power-user-tips — explicitly prioritizes verification, then planning, automation, permissions and parallelism.
12. GitHub PR review guidance (2026-05-07): https://github.blog/ai-and-ml/generative-ai/agent-pull-requests-are-everywhere-heres-how-to-review-them/ — watch for weakened CI, duplicated utilities and review-load bottlenecks.
13. Vercel AGENTS.md evaluation (2026-01-27): https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals — local Next.js eval result, not a broad law of prompt design.
14. OWASP Secure Coding with AI (2026): https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html — agent permission, prompt-injection, supply chain and CI threats.
15. VS Code Skill discovery: https://code.visualstudio.com/docs/agent-customization/agent-skills — repo skill locations differ by harness.

## Community signals (anecdotal, not controlled evidence)

16. Reddit: https://www.reddit.com/r/codex/comments/1wyzbib/claude_code_codex_users_what_does_your_actual/ — author describes excess overhead from repeatedly cycling different agents between author/reviewer. Takeaway: keep review passes bounded and prefer deterministic tests to endless AI-to-AI loops.

## Practical consensus for Aegora

- Use one canonical repo context map and relevant ADRs, not giant repeated prompts.
- Give every coding agent narrow scoped work and local verification commands.
- Pair AI authoring with independent human/security review.
- Separate model permissions from production deploy/wallet permissions.
- Prefer small parallel worktrees over a large multi-agent orchestration platform.
- Add AHP only for real session-sharing pain, and ACP-Commerce only if a credible merchant/PSP integration emerges.


## GitHub organization and skill placement — 2026 verification

- GitHub default community health files: https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file
- GitHub App repository access: https://docs.github.com/en/apps/using-github-apps/installing-a-github-app-from-a-third-party
- Codex repository skill location: https://learn.chatgpt.com/docs/build-skills
- AHP vs ACP: https://microsoft.github.io/agent-host-protocol/guide/ahp-and-acp.html
