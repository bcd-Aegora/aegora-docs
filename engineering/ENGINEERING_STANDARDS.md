# Engineering Quality Standards

## Team defaults

- 5 purpose-based repos; no member A/B/C/D repositories.
- Trunk-based development: short-lived feature branches + PRs to protected `main`.
- CODEOWNERS when real GitHub reviewer teams exist; don't create invalid placeholder handles.
- No direct pushes to protected branches; no force push to shared branches.
- Issues contain acceptance criteria and linked tests.
- One human review for ordinary work; domain-aware review for payment/policy/contracts.
- Document material decisions in ADRs.
- At most 2 independent coding agents simultaneously per developer initially; scale only when review capacity permits.
- AI review may supplement, not replace, human review.

## Minimum gates

- Format + lint + typecheck + build.
- Relevant unit/integration/E2E tests.
- `git diff --check`, staged-file review, secret scan, dependency review.
- Clean CI repeats validation.
- Security-sensitive changes get negative tests for unauthorized users, replay, invalid amounts, stale approvals, paused agents, contract access control.
- Stage/testnet deployment and smoke test before demo release.

## Application security

- Authenticate and authorize every sensitive API call.
- Workspace-scoped DB queries; never trust IDs from UI alone.
- Money represented in integer base units or decimal library, not JS binary floating point.
- Explicit idempotency and unique constraints for financial requests; transactionally reserve budgets to avoid concurrent overspend.
- Scope signing permissions; backend policy checks must align with actual settlement authority.
- Store only hashes/non-sensitive references on-chain.
- Prefer fail-closed decisions when trust/risk data is missing, with explicit reason codes.
- Keep raw keys out of the app DB and never expose signing credentials to coding agents.

## No fake quality claims

Never describe a feature as tested, secure, deployed, audited or production-ready unless there is evidence. CI configuration alone is not a test result. Passing static analysis does not make smart contracts audited.
