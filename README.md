# Whilst You Wait

**Understand what Claude is building while you wait for it.**

You prompt, Claude works, you wait. Most of us fill that gap with a scroll. By the end of the build, the code works, but you can't say why it's shaped the way it is.

Whilst You Wait is a Claude Code plugin that uses the wait. Before each meaningful step, Claude writes a short, plain-English note: the decision, why it suits your project, and the trade-off or risk. Every decision is also logged to a `DECISIONS.md` in your repo, so you finish the build able to explain it.

## What it looks like

From a real run building a small URL shortener:

> **Whilst you wait · Short codes**
> Codes are seven random characters from letters and digits rather than a counter, so links can't be guessed by counting upwards. Random codes can collide, so the insert retries with a fresh code when the database rejects a duplicate.

> **Whilst you wait · Redirects**
> Visits get a 302, a temporary redirect, rather than a 301, because browsers cache 301s forever and you could never change or retire a link. The cost is that every visit hits your server, which also means you can count clicks later.

At the end of a multi-step task:

> **Whilst you wait · Recap**
> Built: a URL shortener with random codes, SQLite storage and 302 redirects. Biggest trade-off: SQLite keeps it simple but limits concurrent writes. Check first: the collision retry and the 404 path for unknown codes.

And your repo gets a decision log:

```markdown
# Decisions

- **Data model:** one SQLite row per link keyed by short code, because lookups are a single indexed read and it needs no server.
- **Short codes:** 7 random base62 characters with retry on collision, because sequential IDs let anyone enumerate every link.
- **Redirects:** 302 instead of 301, because browsers cache 301s permanently and links could never be changed or retired.
```

## Install

In Claude Code:

```
/plugin marketplace add Z-Ismail/whilst-you-wait
/plugin install whilst-you-wait@whilst-you-wait
```

Start a new session and it's on. No config, no API keys, no extra model calls.

## Usage

Just work as normal. Notes appear for steps where a real choice is made, and stay out of the way for questions, code reading and small edits.

- **Turn it off for a session:** say `whilst you wait off`
- **Turn it back on:** say `whilst you wait on`
- **Remove it:** `/plugin uninstall whilst-you-wait`

## How it works

It's a skill plus one hook:

- `skills/whilst-you-wait/SKILL.md`: the note format, writing style, examples, and when to skip.
- `hooks/hooks.json`: a `SessionStart` hook that tells Claude the skill is installed, so it's used on every coding task rather than only when Claude happens to match it.

Claude writes the notes itself as part of its normal turn. Nothing runs in the background.

## Cost

Notes are capped at 60 words and log lines at 25. Small changes get one note at most. On a real-sized feature, that's a few percent of Claude's output. On tiny tasks the relative cost is higher, which is why those get at most one note. The skill adds roughly 600 tokens to context when it loads.

## Contributing

Issues and pull requests are welcome, especially example notes from real builds that read well (or badly). The `evals/` folder has the scenarios used to test changes.

## License

MIT
