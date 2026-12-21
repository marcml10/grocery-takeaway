---
name: git-and-commit-hygiene
description: Enforces branch naming, clean diffs, Conventional Commits, and human-gated commit/push/merge boundaries across all 4 repos. Do not trigger for read-only reviews or pure architecture Q&A.
---

# Git & Commit Hygiene

## Current Stage (CI in Progress)
- You MAY create/switch to a feature branch (`feat/...`, `fix/...`, `refactor/...`, `chore/...`).
- You MUST stop with **uncommitted working-tree changes** for Reviewer inspection.
- Do NOT run `git commit`, `git push`, `gh pr create`, `git merge`, `git tag`, or modify `main`.

## Diff Hygiene
- Never touch `.env`, secrets, credentials, `node_modules/`, or `dist/` (unless build verification explicitly requires regenerating `dist/`).
- Never modify `.github/workflows/*`, `tsconfig.json` strictness, or ESLint boundary rules during a feature task.
- Keep diffs minimal and focused on the assigned scope—no drive-by refactors.
