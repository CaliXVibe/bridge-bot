# STATE.md

The single canonical status file. Rewrite lines in place; never append a second version of a fact.
Every line ends with `(date: YYYY-MM-DD, by: <SI>, source: <where it came from>, check-by: YYYY-MM-DD)`.
Check-by periods by fact type are in AGENTS.md. Commit every STATE.md change on its own, with the
author SI in the message (`STATE: <change> [by <SI>]`), so git history is the audit trail and a
replaced line can simply be removed. A line past check-by is UNCONFIRMED: re-check it, give it a new date and source, commit that alone. Bridge Bot checks structure only; real
conflicts go under "Conflicts" for the owner to decide.

## Status

- Phase: scaffolded, templates only (date: 2026-10-09, by: Grok, source: repo scaffold, check-by: 2026-10-23)

## In progress

- None yet (date: 2026-10-09, by: Grok, source: repo scaffold, check-by: 2026-10-23)

## Next steps

- Connect GitHub on each bridged platform (date: 2026-10-09, by: Grok, source: SETUP.md, check-by: 2026-10-23)
- Complete the security checklist in SECURITY.md (date: 2026-10-09, by: Grok, source: SECURITY.md, check-by: 2026-10-23)
- File the first task in tasks/inbox/ (date: 2026-10-09, by: Grok, source: tasks/README.md, check-by: 2026-10-23)

## Quarterly rotation reminder

- Next token review: 2027-01-09 (date: 2026-10-09, by: Grok, source: SECURITY.md, check-by: 2027-01-07)

## Connected platforms

- Grok: pending, grok.com/connectors then GitHub (date: 2026-10-09, by: Grok, source: owner in chat, check-by: 2026-11-08)
- ChatGPT: pending, GitHub app (date: 2026-10-09, by: Grok, source: owner in chat, check-by: 2026-11-08)
- Gemini: pending, Google AI Studio two-way sync (date: 2026-10-09, by: Grok, source: owner in chat, check-by: 2026-11-08)
- Claude: pending, MCP server (date: 2026-10-09, by: Grok, source: owner in chat, check-by: 2026-11-08)
- Copilot: pending, built-in (date: 2026-10-09, by: Grok, source: owner in chat, check-by: 2026-11-08)

## Conflicts

Bridge Bot lists real conflicts here for the owner. Nobody else resolves them.
