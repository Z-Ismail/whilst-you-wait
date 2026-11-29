# Whilst You Wait

A Claude Code plugin that explains what Claude is building while you wait.

Before each important step, Claude writes a short note: what it's doing, why, and the trade-off. You read it instead of scrolling, and you end up understanding your own project.

## Example

> **Whilst you wait · Redirects**
> Visits get a 302 (temporary) redirect instead of a 301, because browsers cache 301s forever and you could never change the link. The downside is every visit hits your server, but that also means you can count clicks.

Every decision is also saved to a `DECISIONS.md` file in your project, so you have a record of why things were built the way they were.

## Install

In Claude Code, run:

```
/plugin marketplace add Z-Ismail/whilst-you-wait
/plugin install whilst-you-wait@whilst-you-wait
```

Start a new session. That's it.

## Turn it off

Say `whilst you wait off`. Say `whilst you wait on` to bring it back.

## Good to know

- Notes only appear for real decisions, not for questions or small edits.
- Each note is under 60 words, so it barely adds to Claude's output.
- No setup, no API keys, nothing running in the background.

## License

MIT
