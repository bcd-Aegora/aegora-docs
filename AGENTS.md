# AGENTS.md — Aegora Docs

This repository is the canonical product and engineering source of truth. Prefer updating PRD, ADRs, and architecture docs here instead of inventing conflicting copies in other repos.

## Explain after coding

Whenever you finish writing or changing code (or project structure/docs that affect how the system works), end with a short teaching-style recap the user can reuse in interviews or reviews:

1. **What changed** — files/folders touched, in plain language.
2. **Why** — the problem or goal this solves.
3. **Logic / how it works** — the important control flow, data flow, or design decision (not a line-by-line dump).
4. **Key terms** — briefly define anything non-obvious (e.g. ABI, `.gitkeep`, registry) if introduced in that change.

Keep it clear and exam-friendly. Prefer concrete examples from the change over generic theory. Do this even for small cleanups when they affect understanding of the project.
