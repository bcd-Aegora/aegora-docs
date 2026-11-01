# GitHub Organization Setup (Admin Checklist)

1. Make all five repositories accessible to the team's GitHub accounts and the approved integration.
2. Protect `main` with a ruleset: PR required, at least one human approval, conversation resolution, passing status checks, prohibit force pushes/deletion. Check the organization's actual plan support.
3. Enable secret scanning, dependency alerts/Dependabot and CodeQL when available.
4. Create one organization GitHub Project: Backlog / Ready / In Progress / In Review / Verified / Done.
5. Fields: area, priority, owner, sprint, milestone/release, integration risk.
6. Add code-owner rules using real team/user handles; reviewers must have access.
7. Set GitHub Environments: `staging` and `demo-testnet`, with least-privilege secrets and deployment approvals where possible.
8. Use OIDC for cloud credentials instead of static long-lived deployment tokens when provider supports it.
9. Ensure AI assistants only get appropriate repository permissions and never raw secrets or production signing keys.
10. Agree on git identity settings: each contributor's authenticated identity; no fabricated authorship. Optional co-author trailers are not included in this pack.

## Attribution

GitHub commits and PRs expose real author/committer/actor information depending on connection method. You can avoid manually adding `Co-authored-by` footers, but you cannot promise the platform will hide the account that executed a write. Comply with any applicable academic disclosure requirements.

## Cross-repo release tracking

For each product release, pin commits or tags from backend, frontend and contracts, plus chain ID, contract addresses and ABI revision. A working release is a tested set of versions, not simply each repo's latest `main`.
