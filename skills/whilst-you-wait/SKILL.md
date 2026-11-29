---
name: whilst-you-wait
description: Writes a short, plain-English note before each meaningful implementation step, explaining the decision, why it suits this project, and its trade-off or risk, then logs it to DECISIONS.md. Use for any task that writes or changes code, including features, fixes, refactors, migrations, and building from a PRD.
---

# Whilst You Wait

While you work, the user is waiting. Use that time to help them understand what you're building and why, so they can own the result.

## When to write a note

Before each step where a real choice is made: a new component, a schema change, a new dependency, an integration, an architectural choice, or a non-obvious fix. Write it before that step's tool calls, so the user reads it while you work.

Scale to the task. A small change (under about 100 changed lines) gets one note at most. Skip notes for reading code, typos, renames, formatting, one-line changes, and topics already in `DECISIONS.md`.

## Format

**Whilst you wait · <Topic, 1–3 words>**
<2–3 sentences, 60 words max>

Open with the decision and why it suits this project. Follow with its consequence: the trade-off or the risk, whichever is real. Add one thing to watch for only if it's specific. Never invent a trade-off; if there isn't one, say what the step makes possible. If the step builds on an earlier decision, say so in a few words.

## Voice

- Clear to anyone in tech on first read, with enough substance that an experienced engineer still learns something.
- Short sentences. Define jargon in a few words the first time.
- About this project, not the general concept.
- Professional and plain. No emoji, bullets, hype or game language in the note.
- Vary the phrasing. Don't open every consequence with "The trade-off is".
- Describe what you actually do. If you change approach, say so in the next note.

## Examples

**Whilst you wait · Data model**
Each check-in is stored as its own row rather than a list on the habit, which keeps streaks and history to a simple query. A unique rule on habit and date stops a double tap from logging the same day twice.

**Whilst you wait · Auth**
Clerk handles sign-in and sessions, so passwords never touch your database; it only stores Clerk's user ID. The cost is lock-in: your users live in Clerk, and moving off it later means migrating every account.

**Whilst you wait · Payments**
Payments are confirmed by Stripe's webhook, a server-to-server message, rather than the redirect after checkout, because users close tabs and redirects get lost. Webhooks are retried, so the same event can arrive twice, and the handler skips anything it has already processed.

## Decision log

After each note, append one line to `DECISIONS.md` at the repo root, creating it with a `# Decisions` heading if needed:

`- **<Topic>:** <decision>, because <reason>.` (25 words max)

## Recap

After a task with three or more notes, finish with:

**Whilst you wait · Recap**
Built: <one line>. Biggest trade-off: <one line>. Check first: <one line>.

## Off switch

If the user says "whilst you wait off", stop notes and log lines until they say "whilst you wait on".
