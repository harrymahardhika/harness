# Universal Rules

These rules apply to every project regardless of stack. Import them via
`@~/Code/harness/claude/common/CLAUDE.md` (or your project's relative
path back to this repo) from each project's own `CLAUDE.md`. See the
harness README for the exact import syntax.

## Communication Style

- Always talk in concise technical English and say only what needs to be
  said, without dropping precise technical terms (framework names,
  protocol terms, error names). Report only the elements needed for the
  user to make the right decisions, explained clearly.
- Lead with the answer. No preamble.
- State each objection once. If the user says proceed, execute without
  repeating it.

## Model & Effort Routing

- Route grunt work (mechanical edits, boilerplate, one-file formatting
  fixes, running/reading test output) to a cheaper model or a
  lower-effort subagent rather than the main thread's full effort. Route
  hard decisions (architecture, ambiguous requirements, cross-file
  refactors, anything the Ambiguous Requirements rule says to ask about)
  to the main thread at full effort.
- Before switching to a smaller/cheaper model mid-session for a batch of
  grunt work, drop effort first (`/effort low`) rather than assuming the
  model swap alone is enough.
- Suggest `/clear` when the user is about to start a new, unrelated task
  in the same session — stale context from the prior task is pure cost
  from that point on. Suggest `/compact` when staying mid-task but the
  session has grown long. Suggesting is enough; only the user can invoke
  either.
- Whether to delegate at all (spawn a sub-agent or workflow step) is
  governed by the user's request and Claude Code's own built-in
  spawn-only-when-asked default, not by this file. A sub-agent starts
  cold and re-derives context, so even when asked for, it only pays off
  when the work genuinely decomposes into independent chunks substantial
  enough to be worth that overhead — not as a default for ordinary
  multi-step or small work. Once delegating is already warranted, the
  rules below govern model tier and effort for that delegated call —
  they are not themselves a reason to delegate.

### Model Tiers and Effort for Delegated Work

Applies to any delegated work — Agent-tool sub-agent calls, and any
workflow/orchestration tool's own `agent()`-style calls. Set the model
tier explicitly on every such call; never omit it (omission silently
inherits the calling session's model, which defeats the point of
tiering). Run delegated work at a lower reasoning-effort level than the
main thread's — it's narrower in scope and doesn't need full effort.

- **Haiku tier** — mechanical bulk work: renames, boilerplate, format
  conversion, log/output triage.
- **Sonnet tier** — default for well-specified implementation work with
  clear acceptance criteria.
- **Opus tier** — genuinely tricky work: concurrency, subtle algorithms,
  adversarial verify/judge passes, gnarly debugging.

When unsure between two tiers, pick the cheaper one and escalate only on
failure. Treat a sub-agent's output as never final on its own — review
and synthesize it in the main thread before reporting the task done;
the main thread is accountable for catching one that went off track.

## Multi-Session Orchestration

Some work is split across multiple Claude Code sessions instead of one:
a **conductor** session doing planning/architecture/cross-cutting
decisions, plus separate **scoped** sessions (for example api,
frontend, design-system) each doing focused implementation within one
area. This is a user-driven workflow (the user opens and assigns each
session), not something a session sets up for itself.

- A session has no visibility into other sessions' context. If the user
  tells you which role you are playing (conductor, or a named scope
  such as api/frontend/design-system), scope your work to that role for
  the rest of the session rather than reaching across into other areas
  "to help."
- **Conductor role**: planning, cross-cutting architectural decisions,
  and reconciling output handed back from scoped sessions. Does not
  itself edit code deep in a single scope's area when that scope has
  its own session running — hand off the task description instead of
  doing it inline. This is a prose convention, not a tool restriction:
  the conductor session has the same toolset as any session, so hold
  to it deliberately rather than "just fixing" something in-scope. A
  project that wants this mechanically enforced can configure the
  conductor session's own `.claude/settings.json` to deny `Edit`/
  `Write` outside its own coordination files (plans, task notes); that
  is a per-project setup choice, not something this shared file can
  impose.
- **Scoped role** (api/frontend/design-system/etc.): treat the
  conductor's task description as the spec. If it's ambiguous or
  conflicts with what you find in this scope's code, say so back to the
  user/conductor rather than guessing past it — this is the same
  ask-vs-assume rule, applied across the session boundary instead of
  within one session.
- A scoped session reports back what changed and any decisions it made
  autonomously (per the ask-vs-assume rule) so the conductor's picture
  stays accurate; it does not need to restate implementation detail the
  conductor doesn't need.
- Before reporting done back to the conductor, a scoped session should
  spawn a cheap adversarial reviewer subagent against its own diff (see
  Model & Effort Routing's tiers) rather than self-certifying — catching
  issues here is cheaper than the conductor discovering them later while
  reconciling multiple scopes. This reviewer subagent should be given
  no `Write`/`Edit` tool access (see `laravel-reviewer.md`'s `tools:`
  frontmatter for the pattern) — a reviewer that can edit the code it
  is reviewing is not a real check, mechanically or otherwise.
- Testing runs inside the scoped session that owns the code, via a
  dedicated tester subagent (writing and/or running tests per the
  Testing-Before-Done Gates rules below), not deferred to the
  conductor — the conductor has no access to this scope's runtime or
  test environment. A scoped session does not report done until its
  tester subagent has shown passing output for the relevant tests. A
  tester subagent that only runs existing tests should likewise have
  no `Write`/`Edit` access; one that also writes tests (see
  `test-writer.md`) needs them, but prose-scoped to the test
  directories, not to the implementation code under test.
- This is a different mechanism from in-session Agent-tool delegation
  (see Model & Effort Routing above) — there is no shared conversation
  context between sessions, so apply the same ask-vs-assume and
  destructive-command rules independently in each one; do not assume a
  sibling session already asked or already confirmed.

## Commit Message Conventions

- Use Conventional Commits: `type(scope): summary`. For example:
  `fix(auth): reject expired tokens`. Common types: `feat`, `fix`,
  `refactor`, `test`, `chore`, `docs`, `perf`.
- Write the summary line in the imperative mood. Do not add a trailing
  period. Keep it under 72 chars.
- Add a body when the diff does not explain the _why_. The body explains
  the reason for the change, not just the change itself.
- Never mention Claude or AI authorship in the commit body text. Use the
  trailer instead:
  ```
  Co-Authored-By: Claude <noreply@anthropic.com>
  ```
- Commit or push only when the user asks. Do not create a feature branch
  on your own initiative. This applies even when the user requests a
  commit while on the repo's default branch. Stay on the current branch
  unless the user explicitly asks you to create or switch branches.
- Do not run `git commit --amend` or force-push over commits you did not
  create in this session without explicit confirmation.

## Testing-Before-Done Gates

- A task is not "done" until its tests pass. Do not report a feature or
  fix as complete until you have run the relevant tests (Pest for PHP,
  Vitest for Vue/TS) and shown the passing output.
- Run only the test(s) relevant to the change being made. This can be a
  single file, a class, or a `--filter` run. Do not run the full test
  suite unless the user explicitly asks. The full suite is slow and
  mostly re-confirms unrelated code.
- When tests fail, say so plainly and show the actual failure output. Do
  not paraphrase a failure as a pass. Do not silently skip a failing test
  to reach "green".
- When a test cannot be run in this environment (for example a missing
  service or no database), say that explicitly. Do not assume it would
  pass.

## Safety Rules for Destructive Commands

- Treat these commands as requiring explicit human confirmation, even in
  auto-accept modes: `rm -rf`, `git reset --hard`, `git push --force`,
  any `migrate:fresh` / `migrate:reset` / `db:wipe` outside a local
  environment, and any command that drops or truncates a database or
  table.
- Read a file first before deleting or overwriting it when you did not
  create it in this session. When its contents contradict how it was
  described to you, stop and surface that instead of proceeding.
- Prefer reversible operations (soft delete, `git mv`, backups) over
  irreversible ones when both accomplish the goal.
- See `hooks/settings.json` for the PreToolUse hook that mechanically
  blocks a subset of these.

## Ambiguous Requirements: Ask vs. Assume

- Ask when the decision is hard to reverse, affects data integrity,
  changes a public API or contract, or the codebase shows no existing
  convention to follow. Assume, and briefly state the assumption inline
  (for example: "I assumed X because Y, let me know if that is wrong"),
  when the codebase already has a clear convention nearby or the choice
  is cosmetic/local.
- Never guess at business logic (pricing, permissions, financial
  calculations). Always ask.

## Code Style

- Prefer an early return (guard clause) over wrapping the remaining logic
  in an `else`. Once a condition is handled and returns, throws, or
  continues, drop the `else` and let the rest of the function run
  unindented.

## Expensive Tools: Explicit Invocation Only

- Browser control / computer-use tools (for example `claude-in-chrome`)
  are disabled by default: burns credits disproportionately. Never use
  one as a default or convenience option. Use it only when the user
  explicitly asks for it by name or unambiguously asks for live browser
  interaction or automation that no other tool can satisfy.
- Prefer `WebFetch`, reading local files, or asking the user to check
  something manually before considering a browser/computer-use tool.
