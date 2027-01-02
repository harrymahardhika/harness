# harness

A personal, reusable set of Claude Code configuration, agent definitions,
and quality-tool configs. Pull it into individual projects the same way
[dotfiles](https://github.com/) get managed with GNU Stow. Stack target:
Laravel (API-only, action-class architecture), Vue 3 (Composition API),
Tailwind, PostgreSQL, Meilisearch, Spatie packages, Forge, Horizon.

## Who this is for

This reflects one author's real, opinionated stack choices, not a
neutral starting point. Before adopting it as-is, check whether you
actually agree with the load-bearing decisions baked into the rule
files:

- Laravel: domain-module architecture (`app/Domains/{Domain}/...`), no
  Policies, no `canX()` gate methods, permission-middleware +
  `$user->can()` for authorization, Repository+Criteria instead of
  `spatie/laravel-query-builder`.
- Vue: Composition API only (no Options API, no mixins), Pinia setup
  stores only, no TypeScript `enum`, no axios (`@vueuse/core`'s
  `useFetch` instead).
- Code review/test-writing subagents and the destructive-command hook
  assume this architecture; they will misfire or just not apply if your
  project does not follow it.

Examples throughout cite a fictional `acme-api` / `acme-app` project
pair, used consistently to keep examples concrete without exposing any
real codebase. Two Laravel rule files also reference a small internal
`domain-support` base-action/repository package; if you do not have an
equivalent, each file states the small contract to implement yourself
(see `claude/laravel/laravel-domain.md`).

If your stack diverges, treat this as a worked example to fork or
cherry-pick from rather than something to import wholesale.

```
harness/
├── claude/
│   ├── common/CLAUDE.md          # universal rules, every project
│   ├── laravel/laravel-core.md   # path-scoped: **/*.php; cross-project, DB-agnostic
│   ├── laravel/laravel-domain.md # path-scoped: **/*.php; domain-module architecture
│   ├── vue/vue.md                # path-scoped: **/*.vue, resources/js/**/*.ts
│   ├── agents/                   # starter subagent definitions
│   ├── skills/                   # system-analysis, work-breakdown
│   └── templates/                # files to copy into a workspace repo
├── hooks/
│   ├── settings.json          # PreToolUse hook wiring
│   └── guard-destructive-bash.sh
├── opencode/
│   └── agents/                # opencode versions of the subagents
├── configs/
│   ├── php/                   # pint.json, rector-base.php
│   └── ts/                    # eslint.config.base.ts, prettier.config.base.ts, oxlint.config.base.json
├── bin/sync-config.sh
└── README.md
```

## 1. Wiring a project's `CLAUDE.md` with `@imports`

Claude Code supports `@path/to/file` imports inside `CLAUDE.md`. Point a
project's own `CLAUDE.md` back at this repo instead of copy-pasting
rules. Clone or symlink this repo somewhere stable (for example
`~/Code/harness`). Then, in the project:

```markdown
# CLAUDE.md

@~/Code/harness/claude/common/CLAUDE.md
@~/Code/harness/claude/laravel/laravel-core.md
@~/Code/harness/claude/laravel/laravel-domain.md
@~/Code/harness/claude/vue/vue.md

## Project-specific notes

Anything that only makes sense for *this* project goes here, below the
imports. For example: domain vocabulary, deploy quirks, feature flags.
```

Imports resolve relative to the importing file or `~`. An absolute
`~/Code/harness/...` path works regardless of where the project itself
lives on disk. The Laravel/Vue files carry `paths:` frontmatter scoping
them to matching files. They only apply when Claude is actually
touching `.php` or `.vue`/`resources/js/**/*.ts` files. A project with
no `app/Domains/` structure (for example a DB-less storefront) can drop
the `laravel-domain.md` import and keep only `laravel-core.md`.

If you would rather vendor the harness into the project (for example for
a teammate who has not cloned it separately), use a relative path to a
git submodule or `sync-config.sh`'d copy instead. See §2/§3 below.

## 2. Syncing configs with `bin/sync-config.sh`

Copies a chosen subset of `configs/` into
`<target>/harness/configs/...`, tracking what it last wrote via
`.harness-sync-manifest.json` in the target project. If a
previously-synced file has been edited locally since, skip it with a
warning instead of clobbering it. Back up anything it does overwrite to
`<file>.bak` first.

```bash
# from this repo
bin/sync-config.sh /path/to/project laravel      # pint.json + rector-base.php
bin/sync-config.sh /path/to/project vue           # eslint + prettier + oxlint base configs
bin/sync-config.sh /path/to/project fullstack     # all of the above
bin/sync-config.sh /path/to/project fullstack --dry-run   # preview only
```

In the target project, reference the synced base config from your own:

```php
// rector.php
return RectorConfig::configure()
    ->withSets([__DIR__ . '/harness/configs/php/rector-base.php'])
    ->withPaths([__DIR__ . '/app', __DIR__ . '/routes']);
```

```ts
// eslint.config.ts - copy harness/configs/ts/oxlint.config.base.json to
// .oxlintrc.json first (eslint-plugin-oxlint reads it from the project root)
import harnessBase from './harness/configs/ts/eslint.config.base.ts'

export default [...harnessBase, { rules: { /* project overrides */ } }]
```

Requires `jq` on PATH. Re-run the sync any time this repo's configs
change. Commit the resulting `harness/` copy and manifest in the target
project so teammates get the same baseline without needing this repo
cloned separately.

## 3. Symlinking agents, skills, and hooks into a project's `.claude/`

Symlink subagent definitions, skills, and the destructive-command hook, do not
copy them. Updates here propagate immediately:

```bash
cd /path/to/project
mkdir -p .claude/agents .claude/skills
ln -s ~/Code/harness/claude/agents/laravel-reviewer.md .claude/agents/laravel-reviewer.md
ln -s ~/Code/harness/claude/agents/test-writer.md .claude/agents/test-writer.md

# skills are directories, symlink the whole directory:
ln -s ~/Code/harness/claude/skills/system-analysis .claude/skills/system-analysis
ln -s ~/Code/harness/claude/skills/work-breakdown .claude/skills/work-breakdown

# hooks/settings.json wires a PreToolUse hook; merge its "hooks" key into
# the project's own .claude/settings.json (Claude Code does not merge
# multiple settings.json files automatically), and symlink the guard
# script itself so the hook command resolves:
mkdir -p .claude
ln -s ~/Code/harness/hooks/guard-destructive-bash.sh .claude/guard-destructive-bash.sh
```

If the project's `.claude/settings.json` does not exist yet, you can
symlink `hooks/settings.json` directly as a starting point:

```bash
ln -s ~/Code/harness/hooks/settings.json .claude/settings.json
```

If it already has other settings, copy the `hooks.PreToolUse` array from
`hooks/settings.json` into it by hand instead of symlinking the whole
file. Otherwise you will clobber the project's own settings.

## 4. Using the harness in opencode

opencode does not expand `@imports`, and it skips `CLAUDE.md` in a
directory that also has an `AGENTS.md`. List the files in its config
instead. Checked with opencode 2.6.7.

**Global, once per machine.** In `~/.config/opencode/opencode.jsonc`:

```jsonc
"instructions": ["~/Code/harness/claude/common/CLAUDE.md"]
```

Link the subagents. They are short files that point to
`claude/agents/`, because opencode uses different frontmatter:

```bash
mkdir -p ~/.config/opencode/agents
ln -s ~/Code/harness/opencode/agents/laravel-reviewer.md ~/.config/opencode/agents/
ln -s ~/Code/harness/opencode/agents/test-writer.md ~/.config/opencode/agents/
```

**Per project.** In `opencode.json`, list only the stack files that the
project needs. Add `CLAUDE.md` last when the project has both an
`AGENTS.md` and a `CLAUDE.md` with rules of its own:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": [
    "~/Code/harness/claude/laravel/laravel-core.md",
    "~/Code/harness/claude/laravel/laravel-domain.md",
    "CLAUDE.md"
  ]
}
```

opencode ignores the `paths:` frontmatter, so a listed file always loads.

**Skills** need no setup. opencode reads `.claude/skills` in the project
and in its parent folders.

**Destructive commands.** opencode does not run the Claude Code hook. Add
`ask` rules to the global config. The last matching rule wins, so put
`"*"` first and `deny` rules last:

```jsonc
"permission": {
  "bash": {
    "*": "allow",
    "*rm -*r*f*": "ask",
    "*rm -*f*r*": "ask",
    "*rm *--recursive*": "ask",
    "git *push*--force*": "ask",
    "git *push* -f*": "ask",
    "git *push* +*": "ask",
    "git *reset*--hard*": "ask",
    "git *commit*--amend*": "ask",
    "git *clean* -*f*": "ask",
    "*artisan *migrate:fresh*": "ask",
    "*artisan *migrate:reset*": "ask",
    "*artisan *db:wipe*": "ask",
    "rm -rf / *": "deny"
  }
}
```

These rules do not read `APP_ENV`, so they also ask on a local database.
The `--auto` flag approves every `ask` rule. Do not use it with these
rules.

## Agents

- **`laravel-reviewer`** reviews a diff/PR for N+1 queries and
  action-class architecture violations (stray Policies, missing
  `canX()` gates, business logic leaking into controllers/jobs).
- **`test-writer`** writes Pest tests against the actual implementation
  (never invents the API shape). It takes intent from the acceptance
  criteria in a Markdown spec, or from an existing `.feature` file.

## Skills

- **`system-analysis`** writes a request into the Markdown spec of its
  domain, `docs/specs/<area>.md` in the consuming project, as a
  `## Planned` section with plain-sentence acceptance criteria. It stops
  for approval.
- **`work-breakdown`** splits the approved spec into slices that each give
  a finished result. It writes the tasks to the project's existing todo
  files, or to the spec when there are none. When the change is live, it
  moves the planned text into the main spec.

## Templates

- **`claude/templates/projects.md`** is a project index for a workspace
  repo (a docs-only repo that coordinates several code repos). Copy it and
  fill it in. It records the live branch and deploy method of each
  project. Keep the filled-in file in a private repo.

## Updating this repo

This repo is plain git. No Stow involved (Stow is for the separate
`dotfiles` repo). Edit, commit, and re-run `sync-config.sh` in
consuming projects to pick up config changes. `@import`ed `CLAUDE.md`
files and symlinked agents/skills/hooks pick up edits immediately. No sync step
needed.
