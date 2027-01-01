---
name: work-breakdown
description: Break an approved spec or a clearly defined change into slices that each give a finished result, with self-contained tasks added to the project's existing todo files. Use when the user asks for a work breakdown, task list, todos, or implementation plan for work that spans several tasks, scopes, or sessions. Skip for a change that fits in one task.
---

# Work Breakdown

Turn an approved spec into slices and tasks. A **slice** is a part of the
feature that a person can use or check when it is done. A **task** is the
work for one session in one scope (for example api, frontend, or
design-system) and one repo. Do not start the implementation in this
skill.

## Choose where the tasks go

- **The project has todo files** (for example `docs/TODO_BACKEND.md`):
  write the slice map in the spec, and the task details in the todo
  files. Follow their existing format, sections, and ID series. Continue
  from the highest ID in use, and never reuse or renumber an ID.
- **The project has no todo files:** write the tasks with checkboxes
  under each slice in the spec. Do not add a todo file.

Look for todo files in this repo and in a `docs/` directory that sibling
repos share in their parent folder. When the session starts in a folder
that holds several repos and has no shared `docs/` directory, look for
specs and todo files inside those repos. Put each task in the todo file
of the repo that does the work. When that repo has none, use the todo
file that already tracks its work, or ask.

Keep the done state in one place
only. When the tasks are in todo files, the slice map has no checkboxes.

## Workflow

1. Find the spec in the same places. When there is no spec and the
   request is unclear, suggest `system-analysis` first. When the request
   is already clear, write `docs/specs/<feature>.md` with a short goal
   and plain-sentence acceptance criteria, and state your assumptions.
2. When the spec is still a draft, or an open question blocks a task,
   tell the user before you continue.
3. Read the code that the work touches, and the open tasks in the todo
   files. Name real paths. Reuse an open task that already covers the
   work.
4. Split the work with the slicing rules below.
5. Show the user the slice map and the new tasks. Stop and wait for
   approval. Do not edit the spec or the todo files before that.
6. After approval, write them. Change only the lines that this feature
   needs.
7. Check coverage: each acceptance criterion maps to at least one task,
   and each ID in the slice map exists in a todo file.

## Slicing rules

- Name a slice for its result ("Buyer can withdraw from an order"), not
  for a layer ("Backend").
- Order slices so that the riskiest or least certain one comes early.
- Mark each slice `uphill` when it still has unknowns, or `downhill`
  when only execution is left. Name the unknown of an uphill slice.
- Settle a shared contract (API shape, types, schema) in the first task
  of a slice. The other scopes can then work in parallel.
- Mark a nice-to-have task with `~`. Cut these first when time runs out.
  Never mark a task `~` when an acceptance criterion depends on it.
- Size a task to fit one focused session and one reviewable diff. Split
  a large task. Merge a task that has no check of its own.
- Keep tests in the same task as the behaviour they cover.
- Two tasks that edit the same files do not run in parallel.
- Put each destructive or hard-to-reverse step (for example a column
  drop) in its own task, with its undo step.

## Slice map format

In the spec, when the project has todo files:

```markdown
## Slices

### 1. Buyer can withdraw from an order (downhill)

Done when: AC1, AC2, AC3

- B-230 api: store the withdrawal, email both sides
- FS-200 store: public form and confirmation (needs B-230)
- ~ FA-73 admin: filter orders by withdrawal

### 2. Refund follows the withdrawal (uphill: partial refunds)

Done when: AC4

- B-231 api: refund the full amount from the order page
```

When the project has no todo files, use `T1`, `T2` as IDs, and write
each task in the task format below under its slice.

## Task format

Use the style of the todo file. When it has none, use this one:

```markdown
- [ ] **B-230** Store the withdrawal and email both sides. What to
      build, and the decisions already made. Covers AC1, AC2.
      Check: `./vendor/bin/pest tests/Feature/Orders`. _Needs:_ none.
```

Add "Not included" or "Risk" only when there is something real to say.

## Rules

- Write each task so that a session with no context can do it from the
  task and the linked spec. Link the spec in the task.
- Keep business rules in the spec. Refer to them by ID (`BR1`, `AC1`).
  Do not copy them into the task.
- Make the check a real command or a specific manual step. "Works
  correctly" is not a check.
- Do not give hours, days, or story points unless the user asks.
- Tick a task only after its check passes. A slice is done when its
  tasks are ticked, apart from cut `~` tasks, and its acceptance
  criteria pass. Mark it `(done)` in the slice map.
- When work shows that a slice is wrong, update the map and tell the
  user.
- Do not open sessions, spawn agents, or make issues from the list
  unless the user asks.
