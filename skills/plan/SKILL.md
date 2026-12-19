---
name: plan
description: >-
  Produce a lean implementation plan for a feature in a Kiem-bound project and
  save it as a Kiem `plan` note (tagged proj/<slug>). Reads current project state
  from Kiem first — existing plans, decisions, open todos — instead of re-deriving
  from code. Use when the user asks to plan or design a feature, "how should we
  build X", or right after a brainstorm, in a repo that has a `.kiem` marker.
  Token-economical: no large agent fan-out.
---

# Kiem plan

The plan is a Kiem **note**, not a repo file. It lives in Kiem tagged
`proj/<slug>`, so it can sync across machines and the
next agent reads it from Kiem — nothing is written to the project directory.

## 1. Read the state first (don't re-derive from code)

- `kiem project current --json` — confirm the project (`proj/<slug>`). If it
  returns `onboarded: false`, use the returned project explicitly
  (`--project proj/<slug>` or the native tool's `project` argument). Do not
  onboard the repo unless the user explicitly asks to add Kiem metadata.
- `kiem notes --type plan` — existing plans (extend one rather than duplicate).
- `kiem notes` — decisions, context, prior learnings.
- `kiem todos` — what's already open.

That is your ground truth. Do at most **one** repo-research pass if the code
itself must be inspected — no multi-agent fan-out for planning.

## 2. Write a lean plan

Keep it decision-dense, not ceremonial. Cover:

- **Goal / problem** and why now.
- **Approach + key decisions** (with rationale), and **scope boundaries** (non-goals).
- **Implementation units** — each a `- [ ]` line so it becomes a project todo.
- **Test scenarios** per feature-bearing unit (specific inputs/outcomes).

## 3. Save it to Kiem

Prefix the markdown with a `status: active` frontmatter fence, then the title
on the next line:

```markdown
---
status: active
---
Plan: <title>
...
```

Write the plan to a file, then `kiem note add --type plan --file plan.md` —
`--file` keeps a body with backticks or `$(...)` intact (inlining raw markdown
as a quoted argument lets the shell interpolate it). The title is still the first
content line (frontmatter doesn't count), and the `- [ ]` unit lines become
open project todos automatically. Keep the plan focused; split genuinely
separate efforts into separate plan notes.

The CLI indexes the frontmatter as note status — not a Kiem-specific field. `active`/
`completed` matches this user's existing convention across their other repos;
**work** flips it to `completed` when the plan's units are all done.

## Live conversation

For every Kiem note write, report one line as
`Kiem: <status> | <type> | <title> | kiem://note/<id>`. Use `stored`, `updated`,
`removed`, `not stored`, `unknown`, `declined`, or `skipped`; use `—` when no
note exists. Use only tool-returned titles and IDs; render the id as a
`kiem://note/<id>` reference so it is cmd+clickable in the terminal. Commands
still accept either a bare id or a full reference. On read failure, report
`unknown`, stop, and do not invent plan content. After saving or declining,
briefly summarize the goal, decisions, scope, implementation units, tests, open
questions, and unchecked status.

## Notes

- **Under Pi:** prefer the native tools — `kiem_notes` (with `type`), `kiem_todos`,
  `kiem_note_add` (with `type: "plan"`). The shell commands are the equivalent for
  any other agent.
- Hand off to **work** to execute the plan; it reads this note back from Kiem.
- Do not spin up reviewer/critic subagents here — planning is a single focused pass.

## Replication

Start with `kiem context --task "<task>" --json` when available. Use
`kiem recall "<terms>" --json` for relevant history. Check source notes.
Include `kiem sync-status --json` health in your normal Kiem response.
Only claim replication for confirmed synced state. Flag pending, stale,
unknown or missing confirmation in chat, including on legacy CLIs. Continue
safe work offline. Follow the projects skill for stale edits and retries.
