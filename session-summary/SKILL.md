---
name: session-summary
description: Write a session recap file with key actions, real cost and token stats, efficiency insights and process improvements.
disable-model-invocation: true
argument-hint: "optional: slug for the session file"
---

# Session Summary

Create `session_{slug}_{timestamp}.md` in the repository root (working directory if not in a repo). Slug comes from `$ARGUMENTS`, else a 2–4 word kebab-case description of what this session was about. Timestamp is `YYYYMMDD-HHMM` from the session start.

## Gather real stats first — do not guess

In OpenCode, the current session ID is in `$OPENCODE_SESSION_ID`:

```bash
opencode api get /api/session/$OPENCODE_SESSION_ID
```

returns `cost` (USD) and `tokens` (`input`, `output`, `reasoning`, `cache.read`, `cache.write`). Turn count comes from the messages:

```bash
opencode api get /api/session/$OPENCODE_SESSION_ID/message
```

Count the entries where `type` is `"user"` — that is the number of conversation turns.

If running in a different harness, use its session stats when available; otherwise write "not available in this harness". Never invent numbers.

## Content

1. **Header** — date, repo and branch, model used, session ID.
2. **Recap of key actions** — one bullet per significant action, in order: decisions made, major changes, fixes. One line each.
3. **Session cost** — total input / output / reasoning / cache tokens, and total cost in USD.
4. **Efficiency insights** — where the time and tokens actually went: rework, failed attempts, detours, redundant context, slow tooling. Be honest: a "perfect" session means you did not look hard enough.
5. **Process improvements** — concrete changes to the workflow or tooling that would have made this session faster or cheaper.
6. **Conversation turns** — total number of user turns.
7. **Highlights** — anything interesting, surprising, or worth remembering for future sessions.

## Rules

- Dense bullets over prose; keep the whole file under ~150 lines.
- This is a postmortem, not a changelog — spend the words on why things went the way they did.
