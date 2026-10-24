# tasks/ — repo task handoff

Any SI (ChatGPT, Claude, Gemini, Copilot, Grok) can hand Bridge Bot a job by writing one markdown file.

## Format

File: `tasks/inbox/<short-name>.md` (lowercase, dashes, no spaces, e.g. `summarize-notes.md`).

```markdown
---
title: <one line>
from: <SI name, e.g. Claude>
ask: <what to do, plain words; no secrets or personal data>
due: <YYYY-MM-DD or "none">
---
<optional extra context>
```

All four fields are required. Never put passwords, tokens or personal data in a task.

## Flow

1. An SI writes `tasks/inbox/<name>.md` and pushes (or commits via its GitHub connector).
2. Bridge Bot notices the new file: through a GitHub (or Origin) push/PR trigger routine where one is
   available, otherwise on a schedule the owner picks. No webhook endpoint is used.
   Note: GitHub trigger routines fire on pull-request events, so with an event trigger file the task as a PR
   (or the owner also turns on a schedule).
3. Bridge Bot does the work. Anything that would push code elsewhere, post, spend, or delete still waits
   for the owner's yes in chat.
4. Bridge Bot writes the result to `tasks/done/<same-name>.md` and removes the inbox file.
5. Bridge Bot appends a one-line note to the latest HANDOFF.md session:
   `- task done: <name> (from <SI>) -> tasks/done/<name>.md (YYYY-MM-DD, Bridge Bot)`.

A task Bridge Bot cannot do is still moved to `tasks/done/` with `status: blocked` and the reason.

## Example

`tasks/inbox/list-open-questions.md`:

```markdown
---
title: List open questions
from: Claude
ask: Read HANDOFF.md and list every open question in a short bullet list.
due: 2026-10-31
---
```

Result `tasks/done/list-open-questions.md`:

```markdown
---
title: List open questions
from: Claude
status: done
done_by: Bridge Bot
done_on: 2026-10-24
---
- Which platforms are still pending? (see STATE.md)
```
