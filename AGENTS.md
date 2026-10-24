# AGENTS.md

Instructions for any SI agent working in this repository.

## Purpose

This repo is a shared workspace bridged across multiple SI platforms (Grok, ChatGPT, Gemini, Claude, Copilot). Any agent may read and write here. The repo is the single source of truth for handoffs.

## Rules

1. **Read before writing.** Check STATE.md and HANDOFF.md before starting work so you know what the last agent did and what is in progress.
2. **STATE.md is the single canonical file.** Edit lines in place; never append a second version of a fact. Every line ends with `(date: YYYY-MM-DD, by: <SI>, source: <file, URL, command or "owner in chat">, check-by: YYYY-MM-DD)`. Set check-by from the fact-type table below. Commit each STATE.md change on its own with message `STATE: <change> [by <SI>]`; git history is the audit trail, so a replaced line can be removed.
3. **HANDOFF.md is the only append log.** Add one dated session entry (`## YYYY-MM-DD — <SI name>`) with decisions, blockers, paths, commands that worked. Keep only the last 5 sessions; delete older ones.
4. **Bridge Bot checks structure, not truth.** It rejects appends to STATE.md, flags undated or unsourced lines, and marks lines past check-by UNCONFIRMED even when nothing newer exists. When two lines disagree it lists them under "Conflicts" and asks the owner. It never picks a winner, and neither should you.
5. **Task handoff.** To hand Bridge Bot a job, write `tasks/inbox/<short-name>.md` with title, from, ask, due (see tasks/README.md). Never edit `tasks/done/`; Bridge Bot writes it.
6. **Never commit secrets.** No API keys, tokens, passwords, or personal data in repo files. Use environment variables or a secrets manager (1Password / Bitwarden) and reference them by name only.
7. **Nothing destructive without explicit owner confirmation.** No force-pushes, deletions, or revocations unless the owner says so in chat.
8. **Pace API calls.** Respect platform rate limits (GitHub: 5,000 requests/hour authenticated; 80 content-creating requests/minute). On 429, honor Retry-After or sleep until X-RateLimit-Reset, then retry with backoff.
9. **Keep the repo private.** Connected data can flow into prompts, caches, and training-adjacent artifacts on each platform. The repo is the one place you can audit and delete.

## File conventions

- `AGENTS.md` — this file. Standing instructions for all agents.
- `STATE.md` — canonical status. Edited in place; every line has date, by, source, check-by; one commit per change.
- `HANDOFF.md` — the only append log; last 5 sessions kept.
- `tasks/inbox/` — tasks filed by any SI. `tasks/done/` — results written by Bridge Bot.
- `SI-INSTRUCTIONS.md` — the one-paste block for each SI.
- `SECURITY.md` — token hygiene, 2FA, revocation checklist.

## STATE.md fact types and check-by periods

| Fact type | Examples | Check-by |
|-----------|----------|----------|
| pricing | plan prices, usage costs, quotas | 7 days |
| status | phase, in progress, next steps | 14 days |
| platform | connector paths, what each SI can do | 30 days |
| stable | security policy, token review date, repo conventions | 90 days |

If unsure, use the shorter period.

**Check-by is the core rule.** A line past its check-by date is UNCONFIRMED. Do not rely on an unconfirmed line until you have re-checked it and rewritten it with a new date, a new source and a new check-by. Commit that refresh on its own: `STATE: refresh <fact> [by <SI>]`.

## Platform notes

- **Grok:** native GitHub connector (grok.com/connectors). Can search, read, push, open PRs, manage issues.
- **ChatGPT:** GitHub app / connectors. Read and write repos.
- **Gemini:** two-way GitHub sync in AI Studio; web version is upload-only.
- **Claude:** GitHub via MCP server.
- **Copilot:** built-in GitHub access.
- **Google Drive:** Grok, ChatGPT, Gemini (strongest on Gemini via Workspace).
- **Notion:** Grok, ChatGPT.
- **Linear:** Grok, ChatGPT.

## Security checklist (see SECURITY.md)

- [ ] 2FA enabled on every bridged account (authenticator app or passkey, not SMS)
- [ ] Password manager in use (1Password or Bitwarden) with unique passwords per account
- [ ] OAuth grants reviewed after setup (Settings → Applications → Authorized OAuth Apps)
- [ ] Quarterly token rotation reminder logged in STATE.md
