---
name: system-analysis
description: Analyse a feature request or change and write it into the Markdown spec of its domain (scope, affected code, contract changes, business rules, acceptance criteria, open questions) before any implementation. Use when the user asks for system analysis, a spec, or requirements, or when a change spans several scopes (api, frontend, design-system) or changes an API contract or data model. Skip for small, single-scope changes.
---

# System Analysis

Turn a request into a spec that the user can approve. Do not write
implementation code or a task list in this skill. `work-breakdown` makes
the task list from the approved spec.

A spec describes one area of the product, not one feature. It states how
the area works now. A change that is not built yet sits in its own
`## Planned` section, so the rest of the file stays true.

## Choose the spec file

Use the location that the user names. Otherwise use
`docs/specs/<area>.md`, in kebab-case. Choose the area in this order:

1. **The domain that owns the behaviour.** `app/Domains/Ticket` maps to
   `docs/specs/ticket.md`. The spec covers the whole product behaviour of
   the domain, with its screens. Do not write a separate frontend spec.
2. **A feature inside a very large domain**, when one file is too long to
   review: `docs/specs/assignment/work-order.md`. Ask before you split a
   domain.
3. **A flow across domains** (for example `checkout`), only when its rules
   belong to no single domain.
4. **A topic outside all domains** (for example `i18n` or `seo`). Use
   this also for a project without domain modules.

Write each rule in one file only. Link to it from the others. Do not
write a spec for a domain that has no rules of its own.

Choose the `docs/` directory as follows:

- When several sibling repos share a `docs/` directory in their parent
  folder, use that one. Otherwise use the `docs/` directory of the repo
  that owns the API contract (usually the api repo).
- When the session starts in a folder that holds several repos and has no
  shared `docs/` directory, look for existing specs inside those repos.
  Do not put a spec in the parent folder when nothing there is under
  version control. When the owner is not clear, ask.

When a spec for the area exists, update it. Do not write a second one.

## Workflow

1. Read the project's `CLAUDE.md`, the related docs, and the code that
   the request touches. Include existing `.feature` files for the area.
2. Trace the current behaviour end to end: route, controller, action,
   model, and the UI that uses them. Cite `path:line` in your analysis
   for each claim about current behaviour. Mark anything you did not
   verify as an assumption.
3. When the code, the docs, and the request disagree, record the
   conflict. Do not pick a winner silently.
4. Ask the user about decisions that block the design. Send them as one
   batch, each with a recommended answer. When every recommendation is
   safe to draft with, write the section first and ask at the approval
   stop instead. Never guess at business logic (pricing, permissions,
   financial calculations): ask about it before you draft.
5. When a simpler approach meets the goal, state it before you write the
   spec.
6. Write the change as a `## Planned` section in the spec. For a new
   spec, also describe the current behaviour that the change touches. Do
   not document the rest of the domain unless the user asks.
7. Give the user the path, the key decisions, and the open questions. Do
   not paste the full spec into the chat. Show the text of a criterion
   next to its ID. The first time, explain that `AC` is an acceptance
   criterion and `BR` is a business rule.
8. Stop and wait for approval. Set `Status: approved` only after the
   user approves. Then delete `### Open questions`, and keep each answer
   that someone can question later under `### Design`.

## Spec format

Keep the spec as short as the area allows. Delete each section that does
not apply. Do not fill it with "N/A".

```markdown
# Ticket

What this area does, and for whom.

## Business rules

- TICKET-BR1: one testable rule per line.

## Acceptance criteria

- TICKET-AC1: A support agent can assign an open ticket to another agent.
- TICKET-AC2: Assigning a closed ticket fails, and the ticket does not
  change.
- TICKET-AC3: A user without the assign permission receives a 403.

## Contract

Endpoints, data model, and permissions, or a link to the document that
holds them.

## Design notes

- Why a choice was made, in one line, when the project has no decisions
  log.

## Planned: Merge duplicate tickets

Status: draft
Date: YYYY-MM-DD

### Problem and goal

Who has the problem, and what is different when this ships.

### Scope

In: ...
Out: ...

### Design

The chosen approach, and why it beat the main alternative. Cover the data
model, API contract, permissions, and UI states that change.

### Rules and acceptance criteria

- TICKET-BR2: ...
- TICKET-AC4: ...
- Replaces TICKET-AC2: ...

### Failure cases and risks

What can go wrong, and how the system responds.

### Rollout

Release order, backfill, and how to undo it.

### Open questions

- Q1: question, recommended answer, and what it blocks.
```

## Rules

- Write acceptance criteria as plain sentences. Each one states a single
  result that a person or a test can check. Cover failures and
  permissions, not only the success path.
- Prefix each ID with the area (`TICKET-AC1`). Continue from the highest
  ID in the file, and never reuse or renumber an ID. Tasks and tests
  refer to them.
- Do not use Gherkin (`Given`/`When`/`Then`), and do not write or edit
  `.feature` files. Use the existing ones as a source of intent. Convert
  them only when the user asks, with the steps below.
- When the project already keeps a document for the contract or schema
  (for example `docs/api-contract.md`), link to it and describe only the
  change.
- Follow the architecture rules of the project. Do not design a layer
  that they forbid.
- When an approved `## Planned` section changes, set it back to
  `Status: draft`, and tell the user which criteria changed. Keep it
  approved when the user approves the exact change in the conversation.

## Convert a `.feature` file

1. Write each scenario as one or more criteria in the spec of its area.
   Keep each example value that defines a limit or an edge case.
2. Compare each scenario with the code and its tests. Describe what the
   code does. Report each difference to the user, and do not hide it in
   the spec. When the user decides that the code is wrong, write the
   correct behaviour in a `## Planned` section as a fix.
3. List the tested behaviour that no scenario covers. Recommend which
   items to add as criteria (a limit or rule that a user can notice) and
   which to leave to the tests. Add only what the user approves.
4. Show the user a table that maps each scenario to its criterion IDs and
   their text. A scenario without an ID needs a reason.
5. After the user approves the table, delete the `.feature` file and
   update the docs that refer to it.

An area can have more than one `.feature` file, for example one for the
api and one for the screens. Convert them together when you can.
Otherwise link the spec to the remaining file, and tell the user.
