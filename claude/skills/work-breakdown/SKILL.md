---
name: work-breakdown
description: Break an approved spec or a clearly defined change into ordered, self-contained tasks with scope, dependencies, acceptance criteria, and a check for each. Use when the user asks for a work breakdown, task list, or implementation plan for work that spans several tasks, scopes, or sessions. Skip for a change that fits in one task.
---

# Work Breakdown

Turn an approved spec into tasks that a session can do without more
context. Do not start the implementation in this skill.

## Workflow

1. Find the spec (`docs/specs/<feature>.md`, here or in a `docs/`
   directory shared by sibling repos). When there is no spec and the
   request is unclear, suggest `system-analysis` first. When the request
   is already clear, continue without a spec and state your assumptions.
2. When the spec is still a draft, or an open question blocks a task,
   tell the user before you continue.
3. Read the code that each task touches. Name real paths. Do not guess
   at file names.
4. Split the work with the slicing rules below.
5. Write the tasks under `## Tasks` in the spec file. Without a spec,
   write `docs/specs/<feature>.md` with a short goal, plain-sentence
   acceptance criteria, and the tasks.
6. Check coverage: each acceptance criterion maps to at least one task,
   and each task maps to a criterion or enables a task that does.
7. Give the user the task order, what can run in parallel, and the main
   risk. Then stop and wait for approval.

## Slicing rules

- Prefer thin end-to-end slices that each give a result the user can
  check. Do not finish one whole layer before the next one starts.
- Settle a shared contract (API shape, types, schema) in the first task.
  The api and frontend scopes can then work in parallel.
- Put the riskiest or least certain task early.
- Give each task one scope (for example api, frontend, or design-system)
  and one repo.
- Size a task to fit one focused session and one reviewable diff. Split
  a large task. Merge a task that has no check of its own.
- Keep tests in the same task as the behaviour they cover. Do not add a
  "write tests" task at the end.
- Two tasks that edit the same files do not run in parallel.
- Put each destructive or hard-to-reverse step (for example a column
  drop) in its own task, with its undo step.

## Task format

```markdown
## Tasks

Order: T1, then T2 and T3 in parallel, then T4.

### [ ] T1: Add ticket assignment endpoint

- Scope: api (`acme-api`)
- Depends on: none
- Covers: AC1, AC2, AC3
- Size: M
- Model tier: Sonnet
- Touches: `app/Domains/Ticket/Actions/`, `routes/api.php`
- Do: what to build, and the decisions already made.
- Not included: what belongs to another task.
- Check: `./vendor/bin/pest tests/Feature/Domains/Ticket`
- Risk: only when there is a real one.
```

## Rules

- Write each task so that a session with no context can do it from the
  task and the linked spec.
- Use S, M, or L for size. Do not give hours, days, or story points
  unless the user asks.
- Choose the model tier from "Model Tiers and Effort for Delegated Work"
  in the common rules.
- Make the check a real command or a specific manual step. "Works
  correctly" is not a check.
- Tick a task only after its check passes.
- Do not open sessions, spawn agents, or make issues from the list
  unless the user asks.
