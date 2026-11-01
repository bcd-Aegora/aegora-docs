# Builder Prompt

Implement the approved issue plan in the current isolated worktree.

Constraints:
- Do not modify unrelated modules.
- Preserve `AGENTS.md` architecture and security invariants.
- Reuse existing utilities; avoid parallel duplicate implementations.
- Do not weaken tests, coverage, workflow checks or access control to make tests pass.
- Add/update appropriate tests and OpenAPI/migrations.
- Run actual formatter, lint, typecheck, tests and build; report observed commands/results.
- Before completion, inspect `git diff` and state remaining limitations.

Never push, merge, deploy or access secrets unless explicitly authorized.
