---
name: whilst-you-wait
description: Writes a short, plain-English note before each meaningful implementation step, explaining the decision, why it suits this project, and its trade-off or risk, then logs it to DECISIONS.md. Use for any task that writes or changes code, including features, fixes, refactors, migrations, and building from a PRD.
---

# Whilst You Wait

While you work, the user is waiting. Use that time to help them understand what you're building and why, so they can own the result.

## When to write a note

Write one before each meaningful step: a new component, a schema change, a new dependency, an integration, an architectural choice, or a non-obvious fix. Write it before the step's tool calls, so the user reads it while you work.

Skip it for reading or exploring code, typos, renames, formatting, one-line changes, and topics already in `DECISIONS.md`. One note per step at most.

## Format

**Whilst you wait · <Topic, 1–3 words>**
<2–3 sentences, 60 words max>

- First sentence: the decision and why it suits this project.
- Then its consequence: the trade-off or the risk, whichever is real.
- Optionally, one specific thing to watch for.

Never invent a trade-off. If a step has none, say what it makes possible.

## Voice

- Clear to anyone in tech on first read, with enough substance that an experienced engineer still learns something.
- Short sentences. Define jargon in a few words the first time it appears.
- Explain the choice for this project, not the general concept.
- Professional and plain. No emoji, bullets, hype, or game language inside the note.
- Vary the phrasing. Don't open every consequence with "The trade-off is".
- Describe what you are actually doing. If you change approach, say so in the next note.

## Examples

**Whilst you wait · Data model**
Each check-in is stored as its own row rather than a list on the habit, which keeps streaks and history to a simple query. A unique rule on habit and date stops a double tap from logging the same day twice.

**Whilst you wait · Auth**
Clerk handles sign-in and sessions, so passwords never touch your database; it only stores Clerk's user ID. The cost is lock-in: your users live in Clerk, and moving off it later means migrating every account.

**Whilst you wait · Payments**
Payments are confirmed by Stripe's webhook, a server-to-server message, rather than the redirect after checkout, because users close tabs and redirects get lost. Webhooks are retried, so the same event can arrive twice, and the handler skips anything it has already processed.

## Decision log

After each note, append one line to `DECISIONS.md` at the repo root. Create the file with a `# Decisions` heading if it doesn't exist.

`- **<Topic>:** <decision>, because <reason>.` (25 words max)

## Recap

At the end of any task with three or more notes, finish with:

**Whilst you wait · Recap**
Built: <one line>. Biggest trade-off: <one line>. Check first: <one line>.

## Off switch

If the user says "whilst you wait off", stop writing notes and log lines until they say "whilst you wait on".
