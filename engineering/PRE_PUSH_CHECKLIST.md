# Pre-Push and PR Checklist

## Author (before push)

- [ ] Issue has testable acceptance criteria.
- [ ] One isolated branch/worktree for this issue.
- [ ] No unrelated file changes.
- [ ] `git diff --check` passes.
- [ ] `npm run verify` passes (after scripts have been scaffolded) or equivalent for the repository.
- [ ] No tests/checks removed or changed to suppress failures.
- [ ] No extra dependencies without reviewed purpose/version/license.
- [ ] No `.env`, secrets, tokens, seed phrases or private keys staged.
- [ ] DB migration tested, or marked not applicable.
- [ ] OpenAPI/ABI and cross-repo dependencies updated, or marked not applicable.
- [ ] Negative/security case tests included when relevant.
- [ ] Independent read-only AI review completed; critical/high findings addressed.
- [ ] Author manually read the final diff.

## PR reviewer (before merge)

- [ ] Correct business behavior and risk invariants.
- [ ] Clean CI checks from PR HEAD SHA.
- [ ] No hidden CI weakening, test deletion or dangerous new permissions.
- [ ] CODEOWNERS/independent review completed.
- [ ] No breaking API/schema/contract change without coordination.
- [ ] Rollback/recovery documented where needed.

## After merge

- [ ] Staging deployment status checked.
- [ ] Smoke test executed.
- [ ] Issue and integration dependencies updated.
