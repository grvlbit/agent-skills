---
name: careful-review
description: Re-read code you just wrote with fresh eyes via a subagent, find bugs and issues, then fix the confirmed ones.
disable-model-invocation: true
argument-hint: "optional: files or area to review (default: everything changed this session)"
---

# Careful Review

Carefully read over all of the new code you just wrote and other existing code you just modified with "fresh eyes," looking super carefully for any obvious bugs, errors, problems, issues, confusion, etc. Then fix the issues.

## 1. Determine scope

- If `$ARGUMENTS` names files or an area, review exactly that.
- Otherwise default to everything changed this session: run `git status --porcelain` and `git diff HEAD`, and include untracked files. List the files in scope before starting.
- If the working tree is clean and no session changes are identifiable, ask the user what to review.

## 2. Fresh-eyes pass (use a subagent)

Launch a subagent to do the reading with genuinely fresh eyes — do not review the code yourself. Give it:

- The list of files in scope, with full paths.
- Instructions to read every in-scope file in full, plus the existing code it touches.
- What to look for, super carefully: logic bugs and wrong assumptions, off-by-one and boundary errors, error-handling gaps, type and shape mismatches, race conditions, dead or duplicated code, naming or structure that confuses, inconsistencies with surrounding code style, and any place the new code and the old code disagree.
- Output format: a numbered list of findings, each as `file:line — severity (critical | minor) — what is wrong — suggested fix`. No praise, no summary of what looks fine.

Do not pass the subagent your own opinions or hints about the code; it should judge independently.

## 3. Verify findings

Check every finding against the code yourself before acting. Drop false positives and note why you dropped them. A subagent reading without full context is useful precisely because it is sometimes wrong — your job here is to be the filter.

## 4. Fix

Fix the confirmed issues with minimal, targeted changes. Keep each fix in the spirit of the original change — no refactors, no drive-by cleanups unless a finding requires it.

## 5. Report

Summarize with four bullets:

- **Reviewed** — the files in scope.
- **Fixed** — one line per fix, with `file:line`.
- **Dropped** — false positives, and why.
- **Needs your call** — anything real but ambiguous or out of scope.
