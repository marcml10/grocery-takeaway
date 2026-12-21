---
name: pr-slice-and-plan
description: Turns a fixed Main Orchestrator brief into one scoped PR plan (branch name, Change-Set ID, target files, test plan, rollback note). Lists follow-up PRs instead of bundling them. Do not trigger for reviewing existing diffs (use diff-review-protocol).
---

# PR Slice & Plan

## Rules
1. **One PR per run:** Implement only the first vertical slice needed to satisfy the assigned brief.
2. **If the brief is too large:** List the split (`PR 1`, `PR 2`, `PR 3`), implement ONLY `PR 1`, get it verified, and stop for the next dispatch.
3. **Required Plan Header (before editing):**
   - Change-Set ID & Branch Name (`<type>/<ticket-id>-<kebab-desc>`)
   - Allowed files/modules to touch
   - Acceptance criteria mapped to verification checks
   - Rollback note (how to undo safely)
   - Explicit out-of-scope items (including CI/ESLint/tsconfig guardrails)
