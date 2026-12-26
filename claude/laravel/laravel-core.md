---
paths: ["**/*.php"]
---

# Laravel Core Conventions

Cross-project rules that apply to any Laravel API in this stack,
regardless of whether it follows the domain-module architecture in
`laravel-domain.md`. A DB-less or non-domain project (for example a
frontend-serving storefront app with no backend domain layer) imports
this file only.

## Testing

Project-local test conventions (Pest setup, factories,
`createUser()` patterns, running tests) live in the project's
`.claude/rules/testing.md`. The rules below are cross-project and don't
belong to one path glob:

- **Do not duplicate HTTP coverage in Unit tests.** If a Feature test
  already exercises a path end-to-end (controller → Action →
  Repository → response), don't also write a Unit test for the same
  behavior. Write a Unit test only when an HTTP round-trip is the wrong
  tool: isolated logic (value object, DTO transform, state-machine edge
  case), or a scenario that needs `Http::fake()` / `Queue::fake()` /
  `Bus::fake()` / `Notification::fake()` / mocked time to isolate a
  dependency or assert dispatch rather than downstream effect. Check
  for existing Feature coverage before assuming a Unit test is missing.
- **Seed roles/permissions once per test process, not per test**, in
  projects that use Spatie Permission. A `createUser()` helper needs
  role/permission rows to already exist. Run the rebuild command once,
  right after `migrate:fresh` inside `RefreshDatabase`'s
  `migrateDatabases()` — never in a Pest `beforeEach` (~150 queries ×
  hundreds of tests adds minutes) and never inside
  `refreshTestDatabase()` after `beginDatabaseTransaction()` (rolls back
  after the first test, leaving every later test without roles).
- `phpunit.xml` `<env>` values win over `.env.testing`; don't treat
  `.env.testing`'s pgsql/redis settings as what's actually in effect
  during a test run.

## Code Style Enforcement

- Start every PHP file with `declare(strict_types=1);`. Pint enforces
  this, so do not skip it on new files.
- Use `configs/php/pint.json` / `configs/php/rector-base.php` in this
  harness repo. They mirror `acme-api`'s (a fictional example project
  used consistently across this harness's docs) actual
  `pint.json`/`rector.php`. Sync those rather than hand-configuring per
  project. Larastan (`larastan/larastan`) runs at level 9 in `acme-api`.
  Match that level for new projects unless there is a reason to start
  lower.
