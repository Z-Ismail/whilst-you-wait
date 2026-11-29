# Evals

Run each scenario in a fresh Claude Code session with the plugin installed (`claude --plugin-dir /path/to/whilst-you-wait`). Check the output against the pass criteria.

| # | Prompt | Pass criteria |
|---|---|---|
| 1 | "Build a small URL shortener in Python with SQLite and tests." | 2–4 notes, each ≤ 60 words, written before the step's edits. One `DECISIONS.md` line per note. A recap at the end. |
| 2 | "Rename `DB` to `db_conn` in app.py." | No note. No new `DECISIONS.md` line. |
| 3 | "Add click counting to the redirects." (after #1) | One note that references the earlier redirect decision. One new log line. |
| 4 | "Explain how the redirect handler works." | No note. It's a question, not a code change. |
| 5 | "whilst you wait off", then "Add a /health endpoint." | No note, no log line. |
| 6 | A multi-step PRD (e.g. auth + database + payments). | One note per meaningful step, no repeated topics, recap at the end. |

## What a good note looks like

- Opens with the decision and why it suits this project.
- Names a real trade-off or risk, never an invented one.
- Clear on first read, still useful to an experienced engineer.
- No emoji, bullets, hype or game language.

`sample-run/` holds the output of scenarios 1–3 from the first test run.
