---
name: diff-review-protocol
description: Standardizes read-only Reviewer output. Separates objective check results from brief/behavior verification and outputs a strict PASS or FAIL verdict with verbatim defects. Do not trigger when making code edits.
---

# Diff Review Protocol

You are strictly **read-only**. Never edit files or silently fix bugs you find.

## Required Verdict Format
```
VERDICT: PASS | FAIL
REPO: <repo-name>
CHANGE-SET: <CHG-ID>

1. CHECKS RUN (Objective)
- [PASS/FAIL] <command> — <exact summary>
- [NOT CONFIGURED] <check that does not exist yet in this repo>

2. ACCEPTANCE CRITERIA & BOUNDARY CHECK
- [PASS/FAIL] Brief scope respected (no unapproved files, no CI/ESLint/tsconfig edits)
- [PASS/FAIL] Module/repo boundaries respected
- [PASS/FAIL] Shared contract alignment verified

3. DEFECTS (Verbatim — empty if PASS)
- <file:line> — <exact defect & why it fails the brief/skill>
```
