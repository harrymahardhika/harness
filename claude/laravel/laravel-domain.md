---
paths: ["**/*.php"]
---

# Laravel Domain-Module Conventions

This file reflects the actual architecture used in `acme-api` (a
fictional example project used consistently across this harness's docs:
a domain-module Laravel API on PHP 8.3 / Laravel 13 / PostgreSQL). Treat
it as the standard for new domain-module Laravel projects in this
stack. Import this alongside `laravel-core.md`. A project with no
`app/Domains/` structure (for example a frontend-serving storefront app)
imports only `laravel-core.md`.

## Domain-Module Architecture

Organize code by domain, not by technical layer. Keep everything for a
domain together under `app/Domains/{DomainName}/`:

```
app/Domains/Ticket/
├── Actions/        # AbstractAction / AbstractAsyncAction subclasses
├── Controllers/
├── Models/
├── Repositories/    # Repository + Criteria (see below)
├── Requests/
├── DTO/             # spatie/laravel-data objects
├── Enums/           # incl. Permission enum for this domain
├── Exceptions/       # domain-specific exception classes
├── States/          # spatie/laravel-model-states, if the domain has a status machine
└── Notifications/
```

Keep non-domain code (`app/Console`, `app/Http/Middleware`,
`app/Providers`, `app/Services`, `app/Support`) outside `Domains/`. When
adding a new feature, ask "which domain does this belong to" before
picking a directory. Do not fall back to a flat `app/Http/Controllers` +
`app/Models` layout.

## Action Classes

Put business logic in Action classes. Extend `AbstractAction` (sync) or
`AbstractAsyncAction` (queued). In this stack those base classes come
from a small internal package (`domain-support` below); if you don't
have an equivalent, write your own — the contract is small: a sync
`AbstractAction` with a `handle(): mixed` template method invoked via
`dispatch_sync()`, and an `AbstractAsyncAction` variant implementing
`ShouldQueue` invoked via `dispatch()`. Dispatch these via Laravel's
`Dispatchable` bus. Do not call them as plain services or
instantiate-and-invoke them directly.

```php
final class AssignTicket extends AbstractAction
{
    public function __construct(
        private readonly Ticket $ticket,
        private readonly int $assigneeId,
    ) {}

    public function handle(): Ticket
    {
        return DB::transaction(function (): Ticket {
            throw_if($this->ticket->status instanceof Closed, TicketException::cannotAssignClosed());
            // ...
            return $this->ticket;
        });
    }
}
```

- Constructor-inject everything the action needs. `handle()` takes no
  arguments and does the work. Wrap `handle()` in `DB::transaction()`
  when it writes.
- Invoke with `dispatch_sync(new AssignTicket($ticket, $assigneeId))`
  from sync contexts (controllers, tests). Use `dispatch(new SomeAsyncAction(...))`
  for queued work. Queued actions extend `AbstractAsyncAction`, which
  already implements `ShouldQueue`.
- There is no separate `app/Jobs` directory. Queued work is an
  `AbstractAsyncAction`, not a standalone job class, whether or not the
  project runs Horizon. Horizon (used by some projects in this stack,
  not others) only changes how the queue is monitored/dispatched — it
  does not change where business logic lives.
- Throw business-rule violations as domain exceptions with
  `throw_if()`/`throw_unless()` inside the action. For example:
  `TicketException::cannotAssignClosed()`. Do not use generic `abort()`
  calls.

## Authorization: Permission Middleware + Inline Checks

There are **no Laravel Policies** and **no static `canX()` gate
methods** on action classes. Authorize with the two mechanisms below.

1. **Route-method-level**, via a `requiresPermissions()` call in the
   controller constructor (from the `HasPermissionMiddleware` trait).
   Map a `Permission` backed enum to controller methods:

   ```php
   public function __construct()
   {
       $this->requiresPermissions([
           Permission::BROWSE_TICKETS->value => ['index'],
           Permission::READ_TICKET->value => ['show'],
           Permission::EDIT_TICKET->value => ['update'],
           Permission::ASSIGN_TICKET->value => ['assign'],
       ]);
   }
   ```

   This applies Spatie Permission's `permission:` route middleware per
   method. Every domain controller needs this in its constructor. A
   controller with no `requiresPermissions()` call is a red flag, not an
   oversight to leave alone.

2. **Inline row/field-level checks**, using `$user->can()` directly
   against the same `Permission` enum. Use these for authorization that
   cannot be expressed as a blanket per-method rule:

   ```php
   abort_if($authUser->isNot($user) && ! $authUser->can(Permission::EDIT_USER->value), 403);
   ```

3. **Business-rule guards** (as opposed to permission checks) are
   `throw_if()`/`throw_unless()` against domain exceptions inside the
   Action class itself. See above. Do not put business-rule branching in
   the controller or the permission check.

`Permission` enums are backed PHP enums, one per domain. See the
project's `.claude/rules/permissions.md` for where roles/permissions
live and how they're synced.

## Repository + Criteria (not Spatie Query Builder)

This stack does not use `spatie/laravel-query-builder`. Filtering/sorting
goes through a hand-rolled Repository + Criteria pair from the same
small internal `domain-support` package mentioned above (bring your own
equivalent if you don't have one — the contract is a base `Repository`
class taking a `Criteria` object that maps request filters to query
methods) — see the project's `.claude/rules/repositories.md` for the
field-to-method wiring convention. Set `$searchableColumns` and
`$useScout` on the repository when the domain is Meilisearch-indexed;
`search()` picks Scout vs. a Postgres `ilike`/`LOWER() LIKE` fallback
automatically.

## PostgreSQL Conventions

- Use `snake_case` columns and plural table names (`tickets`,
  `ticket_comments`).
- Define foreign keys with `$table->foreignId('user_id')->nullable()->constrained()->nullOnDelete();`
  Use Laravel's `foreignId()`/`constrained()` helpers, with the `_id`
  suffix.
- **Postgres does not auto-index foreign keys** (unlike MySQL). Add an
  explicit `$table->index('user_id')` (or fold it into
  `foreignId()->constrained()->index()` chaining) for every foreign key
  column, or joins/lookups on it will full-scan.
- Prefix boolean columns with `is_` (for example `is_blocked`). Cast
  them to `'boolean'` in the model's `casts()`.
- **Never put boolean fields in `$fillable`** (not even in a
  guarded/`safe` input rule). Assignment is always direct property
  access, `$model->is_active = true;`. Never use
  `Model::create($request->validated())` to carry a boolean through mass
  assignment. This keeps mass-assignment surfaces free of toggleable
  flags.
- **Timestamps are timezone-aware**: use `$table->timestampsTz()` and
  `$table->softDeletesTz()`, never the plain (non-`Tz`) variants. Extra
  event timestamps follow `{event}_at`, also `timestampTz()`.
- Use plain `string` columns for status/enum-like columns. Back them
  with either a PHP backed enum or a
  `spatie/laravel-model-states` state machine on the model side. Do not
  use native Postgres `ENUM` types:
  ```php
  $table->string('employment_status')->default(EmploymentStatus::ACTIVE->value);
  ```
  Use `spatie/laravel-model-states`
  (`App\Domains\{Domain}\States\{Model}\...`) when the column has real
  state-machine transitions (for example Ticket's
  `Open → InProgress → Closed`). Check with `instanceof` and move with
  `$model->status->transitionTo(InProgress::class)`. Use a plain backed
  enum when it is just a fixed set of values with no transition logic.
- Add explicit `$table->index(...)` on any column a Repository filters
  on.
- Name migration files: `YYYY_MM_DD_HHMMSS_create_x_table.php`.

## Spatie Packages Not Part of This Stack

- **`spatie/laravel-query-builder`** and
  **`spatie/laravel-medialibrary`** are **not** part of this stack. Do
  not reach for them. Filtering goes through Repository+Criteria (see
  above). File/attachment handling is a custom domain model
  (`app/Domains/Attachment/*`), not Media Library.
