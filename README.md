# bridge-bot

Bridge Bot — scaffold a shared GitHub workspace so Grok, ChatGPT, Gemini, Claude, and Copilot can hand work off to each other. AGENTS.md, STATE.md, HANDOFF.md, and SETUP.md templates included.

## Quick start

1. Press **Use this template** on GitHub and choose **Private** before Create (or let Bridge Bot scaffold a fresh one). Do not fork: a fork of a public repo cannot be private.
2. Connect your GitHub at grok.com/connectors — one OAuth tap.
3. Tell Bridge Bot: "set up my bridge." It walks you through connectors, scaffold, and verification.
4. Verify: ask it to push a test file and confirm another connected SI can read it.

## What's in the repo

- **SETUP.md** — the full bridge instructions. Any SI can read this and run the setup. This is what makes the bot disposable: delete it, and the knowledge survives in the repo.
- **AGENTS.md** — standing rules every SI reads before working.
- **STATE.md** — the single canonical status file. Edited in place, never appended. Every line carries a date, the SI that wrote it, a source and a check-by date.
- **HANDOFF.md** — the only append log: session notes for cross-SI continuity, pruned to the last 5 sessions.
- **tasks/** — repo task handoff: any SI files a task in `tasks/inbox/`, Bridge Bot does it and writes the result to `tasks/done/`. See tasks/README.md.
- **SI-INSTRUCTIONS.md** — the one-paste block you give each SI so it follows these rules and knows how to file a task.
- **SECURITY.md** — token hygiene, 2FA, revocation, rotation, data residency.

## Task handoff

Any SI can hand Bridge Bot a job by writing a markdown file to `tasks/inbox/` (fields: title, from, ask, due). Bridge Bot picks it up when it is pushed (a GitHub push/PR trigger routine where available, otherwise a schedule you pick), writes the result to `tasks/done/<same-name>.md`, and adds a short note to HANDOFF.md. No webhook endpoint is used. Details: tasks/README.md.

## Staying current

Bridge Bot checks STATE.md structure only: it rejects appends, flags undated or unsourced lines, and marks lines past their check-by date UNCONFIRMED (no SI relies on them until re-checked). Real conflicts go to you; it never decides which fact is true. Each STATE.md change is its own commit naming the SI, so git history is the audit trail. Turn on branch protection for `main` to block force pushes.

## Update checks

Every session, the bot reads the version line in SETUP.md and compares it to this canonical repo. If a newer template is available, it tells you — never auto-applies. Updates are opt-in so your copy stays stable.

## Security

- Private repo recommended — the single point you can audit and delete.
- No secrets in repo files; references to a vault only (1Password recommended).
- Review OAuth grants after connecting; the `repo` scope is full read-write.
- Quarterly token rotation, logged in STATE.md.
- 2FA via authenticator app or passkey; backup codes in the vault, never in chat.

## License

MIT — see LICENSE.
