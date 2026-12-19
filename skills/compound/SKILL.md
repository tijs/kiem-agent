---
name: compound
description: >-
  Document a just-solved problem as a Kiem `solution` note so the project's
  long-term memory compounds instead of scattering into repo files. Use right
  after fixing a non-trivial bug, resolving a tricky integration, or making a
  decision worth remembering, in a repo with a `.kiem` marker.
---

# Kiem compound

Turn a solved problem into durable, searchable project memory — a Kiem `solution`
note tagged to the project, so the next agent (or you, on another machine) finds
it instead of re-solving it.

## When

After something non-obvious was solved: a subtle bug, a root cause that took real
digging, a gotcha that will bite again, a decision with non-obvious rationale.
Skip it for trivial fixes — memory has a carrying cost too.

If the recent run solved more than one non-trivial problem, list the candidates
and ask which to compound. Do not guess.

## Capture (small and purposeful)

One note, covering:

- **Problem** — the symptom, briefly.
- **Root cause** — what was actually wrong (the part worth remembering).
- **Fix** — what resolved it.
- **How to avoid / detect next time** — the reusable lesson.

Write the note to a file, then
`kiem note add --type solution --file solution.md` — `--file` keeps a body with
backticks or `$(...)` intact (inlining raw markdown as a quoted argument lets
the shell interpolate it). The first line is the title; keep
it scannable in the app.

## Live conversation

For every Kiem note write, report one line as
`Kiem: <status> | <type> | <title> | kiem://note/<id>`. Use `stored`, `updated`,
`removed`, `not stored`, `unknown`, `declined`, or `skipped`; use `—` when no
note exists. Use only tool-returned titles and IDs; render the id as a
`kiem://note/<id>` reference so it is cmd+clickable in the terminal. Commands
still accept either a bare id or a full reference. On read failure, report
`unknown`, stop, and do not invent note content. After saving or declining,
briefly summarize the problem, root cause, fix, reusable lesson, and follow-up
todos.

## Notes

- **Under Pi:** use `kiem_note_add` with `type: "solution"`.
- Before writing, `kiem notes --type solution` to check an existing note already
  covers it — update rather than duplicate.
- One solution per note; link related ones by mentioning their titles.

## Replication

Start with `kiem context --task "<task>" --json` when available. Use
`kiem recall "<terms>" --json` for relevant history. Check source notes.
Include `kiem sync-status --json` health in your normal Kiem response.
Only claim replication for confirmed synced state. Flag pending, stale,
unknown or missing confirmation in chat, including on legacy CLIs. Continue
safe work offline. Follow the projects skill for stale edits and retries.
