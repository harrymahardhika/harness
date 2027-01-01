---
name: system-analysis
description: Analyse a feature request or change and write a short Markdown spec (scope, affected code, contract changes, business rules, acceptance criteria, open questions) before any implementation. Use when the user asks for system analysis, a spec, or requirements, or when a change spans several scopes (api, frontend, design-system) or changes an API contract or data model. Skip for small, single-scope changes.
---

# System Analysis

Turn a request into a spec that the user can approve. Do not write
implementation code or a task list in this skill. `work-breakdown` makes
the task list from the approved spec.

## Choose the spec location

- Use the location that the user names. Otherwise use
  `docs/specs/<feature>.md`, with `<feature>` in kebab-case.
- When several sibling repos share a `docs/` directory in their parent
  folder, put the spec there. Otherwise use the `docs/` directory of the
  current repo.
- When the session starts in a folder that holds several repos and has no
  shared `docs/` directory, look for existing specs inside those repos.
  Put the new spec in the repo that owns the API contract (usually the
  api repo). Do not put it in the parent folder, because nothing there
  is under version control. When the owner is not clear, ask.
- When a spec for this feature already exists, update it. Do not write a
  second one.

## Workflow

1. Read the project's `CLAUDE.md`, the related docs, and the code that
   the request touches. Include existing `.feature` files for the area.
2. Trace the current behaviour end to end: route, controller, action,
   model, and the UI that uses them. Cite `path:line` for each claim
   about current behaviour. Mark anything you did not verify as an
   assumption.
3. When the code, the docs, and the request disagree, record the
   conflict. Do not pick a winner silently.
4. Ask the user about decisions that block the design. Send them as one
   batch, each with a recommended answer. Never guess at business logic
   (pricing, permissions, financial calculations).
5. When a simpler approach meets the goal, state it before you write the
   spec.
6. Write the spec. Then give the user the path, the key decisions, and
   the open questions. Do not paste the full spec into the chat.
7. Stop and wait for approval. Set `Status: approved` only after the
   user approves.

## Spec format

Keep the spec as short as the change allows. Delete each section that
does not apply. Do not fill it with "N/A".

```markdown
# <Feature>

Status: draft
Date: YYYY-MM-DD

## Problem and goal

Who has the problem, and what is different when this ships.

## Scope

In: ...
Out: ...

## Current behaviour

What the code does today, with `path:line` references.

## Design

The chosen approach, and why it beat the main alternative.

### Data model

Tables, columns, indexes, and how existing rows migrate.

### API contract

Method, path, request, response, and error cases.

### Permissions

Who can do what, by permission name.

### UI

Screens and states: loading, empty, error, success.

## Business rules

- BR1: one testable rule per line.

## Acceptance criteria

- AC1: A support agent can assign an open ticket to another agent.
- AC2: Assigning a closed ticket fails, and the ticket does not change.
- AC3: A user without the assign permission receives a 403.

## Failure cases and risks

What can go wrong, and how the system responds.

## Rollout

Release order, backfill, and how to undo it.

## Open questions

- Q1: question, recommended answer, and what it blocks.
```

## Rules

- Write acceptance criteria as plain sentences with stable IDs (`AC1`,
  `AC2`). Each one states a single result that a person or a test can
  check. Cover failures and permissions, not only the success path.
- Do not use Gherkin (`Given`/`When`/`Then`), and do not write or edit
  `.feature` files. Use the existing ones as a source of intent. Convert
  them only when the user asks.
- Keep the IDs stable after approval. Tasks and tests refer to them.
- When the project already keeps a document for the contract or schema
  (for example `docs/api-contract.md`), link to it and describe only the
  change.
- Follow the architecture rules of the project. Do not design a layer
  that they forbid.
- When an approved spec changes, set it back to `Status: draft`, and
  tell the user which criteria changed.
