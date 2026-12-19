---
name: review
description: >-
  Review the current changes in a Kiem-bound project with a lean, curated set of
  reviewer lenses, and record findings as a Kiem `review` note plus actionable
  `- [ ]` todos. Use before merging, after finishing a unit, or when the user asks
  for a code review in a repo with a `.kiem` marker. Token-economical: a small
  roster capped at 4 concurrent, right-sized to the diff — not 18 personas.
---

# Kiem review

Review the diff, then record what matters **in Kiem** so findings flow straight
into the project's Todo filter and the next work pass.

## 1. Scope the diff

Determine what changed (e.g. `git diff` against the base branch, plus untracked
files). Right-size the roster to what the diff actually touches.

## 2. Roster (lean — cap 4 concurrent)

Always run the **core three**; add a conditional lens only when the diff touches
its area. Each lens is one focused reviewer; run at most 4 at once.

- **Core (always):** correctness · tests · simplicity (ponytail — flag over-engineering).
  For a docs/prose-only diff (skill files, specs, READMEs — no executable
  surface), reinterpret the tests lens as a verification/edge-case audit of
  the described procedure instead: failure paths, ambiguous branches,
  internal contradictions between sections.
- **Conditional (fire only on a match):**
  - **cross-language parity** — `content.rs`, Pulp's `ContentAnalyzer`, or
    `fixtures/*` changed: verify the Rust and Swift derivations stay byte-identical
    and the shared fixture covers the change.
  - **rust idioms** — `crates/**` changed: clippy-clean, no `unwrap`/`expect` in
    library code, ownership, regex/scalar-index gotchas.
  - **swift / swiftui** — `apple/**` or `pulp/**` changed: `@MainActor`/`@Observable`
    correctness, concurrency, memory, view state.
  - **security** — FFI boundary, P2P/sync, or input parsing touched.
  - **state ownership and interrupted transitions** — async work, retries,
    persistent statuses, timers, optimistic saves, or deployment activation
    changed: apply the checks below to the affected flows across modules.

Don't add lenses beyond these; don't run a lens whose area the diff doesn't touch.

### State ownership and interrupted transitions

Fit this check within the existing reviewer budget: the correctness reviewer
can cover it, with the tests reviewer checking the relevant regression coverage.
Scope it to changed flows and their callers/writers; a whole-project state-machine
inventory is only needed when requested or justified by a broader failure.

Trace **identity → ownership → side effect → guarded completion**. Identify the
entity/source revision, who may change it, allowed states (including unknown and
failure), and the boundary between an external write and local completion. A
small transition table is enough when the lifecycle is hard to follow.

Suspend work at an async boundary, then change/delete the entity, cancel, retry,
or restart. Check whether old work can still write or settle replacement work,
whether events or callers' obligations disappear while work is active, and
whether unknown/failure is mistaken for confirmed success. For persistent work,
check cross-process ownership and crash/replay recovery as well as local flags.

Report a concrete reachable failure sequence and its consequence; distinguish
reproductions from code-path evidence and unverified risks. For demonstrated
defects, request a deterministic interleaving regression (deferred I/O/fake clocks,
isolated database, or activation fault injection as appropriate). Test invariants
such as one owner, idempotent completion, and stale work leaving new state intact.

Prefer a targeted dirty bit, action/version token, shared promise, atomic claim,
or explicit unknown outcome when sufficient. Assess whether the benefit justifies
the change; ordinary UI booleans and already-sound machines need no rewrite or
state-machine framework.

## 3. Record findings in Kiem

- Resolve the project with `kiem project current --json`. If it returns a
  project but `onboarded: false`, pass it explicitly to Kiem note and todo
  operations (`--project proj/<slug>` or the native tool's `project` argument).
  **Do not onboard the repo as a side effect of review.**
  Adding or committing `.kiem` / `AGENTS.md` requires an explicit user request,
  especially in third-party open-source repositories. If the user asks for
  local-only metadata, exclude it with `.git/info/exclude` so it cannot enter
  the review diff.
- Write one `review` note: `kiem note add --type review "<summary + findings>"`.
- **Auto-open the actionable findings as todos** — include `- [ ]` lines in that
  note (they become project todos), or `kiem todo add <note-id> "<fix>"`. This is
  the decided behavior: findings flow into the Todo filter, not an advisory-only
  list.
- Keep advisory/nits in the review note prose; only real fixes become todos.

## Live conversation

For every Kiem note write, report one line as
`Kiem: <status> | <type> | <title> | kiem://note/<id>`. Use `stored`, `updated`,
`removed`, `not stored`, `unknown`, `declined`, or `skipped`; use `—` when no
note exists. Use only tool-returned titles and IDs; render the id as a
`kiem://note/<id>` reference so it is cmd+clickable in the terminal. Commands
still accept either a bare id or a full reference. On read failure, report
`unknown`, stop, and do not invent content. After saving or declining, briefly
summarize scope, findings by severity, validation, and actionable todos.

## Notes

- **Under Pi:** use `kiem_note_add` (with `type: "review"`) and `kiem_todo_add`;
  spawn reviewer lenses with your platform's subagent mechanism, capped at 4.
  Pass `reads: false` to Pi's builtin reviewer because plans live in Kiem, not
  repo-local `plan.md` / `progress.md` files.
- **Under Claude Code:** launch lenses as concurrent subagents. Before fan-out,
  validate available agent names with `subagent action: "list"`; reuse the
  built-in `reviewer` agent with task-specific prompts instead of inventing
  lens-specific agent names.
- **Under Claude Code:** Do **not** use the `Monitor` tool to watch them unless
  you have first loaded its schema with `ToolSearch` and you pass the required
  `description`, `timeout_ms` (milliseconds, not `wait_minutes`), and
  `persistent` fields. Prefer letting the subagent call itself wait and return
  results inline.
- Prefer fewer, sharper reviewers over many shallow ones — the point is signal
  per token.

## Replication

Start with `kiem context --task "<task>" --json` when available. Use
`kiem recall "<terms>" --json` for relevant history. Check source notes.
Include `kiem sync-status --json` health in your normal Kiem response.
Only claim replication for confirmed synced state. Flag pending, stale,
unknown or missing confirmation in chat, including on legacy CLIs. Continue
safe work offline. Follow the projects skill for stale edits and retries.
