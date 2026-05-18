# Changelog

All notable changes to specfoundry are documented here. The format is loosely [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.0] — 2026-05-18

### Fixed — wiki cycle sources had no producer (curator confabulation)

`@wiki-curator` (Mode A/B) consumes `docs/wiki/sources/cycles/<id>.md` archives, but nothing in specfoundry ever wrote them: `wiki-init` explicitly refused ("Triad archiving's job"), the curator is forbidden to write `sources/`, and the assumed "triad Phase 8.5" Mode-A hook does not exist in specfoundry (and does not fire on the `superpowers`/self-drive paths). A contextless curator invoked on a sourceless cycle fabricated file paths, keys, and findings — only the two-pass HITL gate prevented bad commits.

The fix makes the **implementing session itself** the single, workflow-agnostic producer of cycle sources:

- **`/specfoundry:implement` final step** is now a mandatory *cycle source capture*: the session writes a grounded `docs/wiki/sources/cycles/<id>-<slug>.md` dump (insights, errors, lessons, implementation choices, owner HITL decisions, REFACTOR tally, public surface touched, spec gaps, a Sources ledger) and appends a `[PENDING]` line to `_pending.md`. It never touches `docs/wiki/wiki/`, never invokes the curator, and is grounded by construction (the writer was present for the cycle).
- **`/specfoundry:wiki` hard pre-Pass-1 guard:** a cycle/PR-scoped invocation aborts when no source archive exists, instead of letting the curator distil from thin context.
- **`@wiki-curator` source-existence clamp (§3a):** Mode A stops with `SOURCE MISSING`; Mode B skips sourceless `[PENDING]` entries under a dedicated heading. Reconstructing a cycle from the diff, transcript, `_log.md`, or inference is now explicitly forbidden.
- **New seeded template** `docs/wiki/sources/cycles/_template.md` (the grounded dump shape, aligned to curator candidate-detection) — wired into `wiki-init`.
- **Wiki schema `v1 → v2`.** `/specfoundry:wiki-init` proposes the new template plus the reworded `CLAUDE.md` / `_pending.md` / `_log.md` / root-CLAUDE.md blocks as a `schema-bump v1→v2` migration; owner-edited files are never overwritten.
- **Consistency sweep:** every "triad Phase 8.5 Mode-A hook" / "TDD orchestrator populates sources" reference across README, AGENTS.md, command wrappers, Copilot prompts, and seeded templates replaced with the session-writes-the-source model. The stale Copilot `wiki-init` input hint (`'agent'`/`'orchestrator'` modes) realigned to the canonical arguments.

This is a backward-compatible behavior fix: no slash-command namespace change.

## [1.2.0] — 2026-05-11

### Changed — **BREAKING**: project renamed `specflow` → `specfoundry`

The plugin previously published as `specflow` at `github.com/batidiane/specflow` has been renamed to `specfoundry` and lives at `github.com/spec-foundry/specfoundry`. The old repository is **archived** and frozen; it remains usable but receives no further changes.

The rename was driven by name collisions with two unrelated tools that share the niche or the SEO surface (SpecStory's "Specflow" methodology at specflow.com, and Tricentis SpecFlow — an EOL'd .NET BDD framework). `specfoundry` is the long-term home.

#### Slash-command namespace

| Before | After |
|---|---|
| `/specflow:init` | `/specfoundry:init` |
| `/specflow:specify` | `/specfoundry:specify` |
| `/specflow:contract` | `/specfoundry:contract` |
| `/specflow:plan` | `/specfoundry:plan` |
| `/specflow:publish` | `/specfoundry:publish` |
| `/specflow:implement` | `/specfoundry:implement` |
| `/specflow:status` | `/specfoundry:status` |
| `/specflow:wiki-init` | `/specfoundry:wiki-init` |
| `/specflow:wiki` | `/specfoundry:wiki` |

The same renames apply to Copilot prompts (`/specflow-*` → `/specfoundry-*`) and to Skill tool IDs (`specflow:<name>` → `specfoundry:<name>`).

#### Project-config and artifact-pipeline paths

| Before | After |
|---|---|
| `.specflow/config.md` | `.specfoundry/config.md` |
| `.specflow/skills/` (Copilot install layout) | `.specfoundry/skills/` |
| `.specflow/agents/` (Copilot install layout) | `.specfoundry/agents/` |
| `.specflow.lock` | `.specfoundry.lock` |
| `docs/specflow/ears/` | `docs/specfoundry/ears/` |
| `docs/specflow/contracts/` | `docs/specfoundry/contracts/` |
| `docs/specflow/plans/` | `docs/specfoundry/plans/` |
| `docs/specflow/published/` | `docs/specfoundry/published/` |

#### `AGENTS.md` marker comments

The installer's marker-merge region in `AGENTS.md` changed:

```diff
- <!-- BEGIN specflow (managed by install.sh — edits between markers will be overwritten) -->
- <!-- END specflow -->
+ <!-- BEGIN specfoundry (managed by install.sh — edits between markers will be overwritten) -->
+ <!-- END specfoundry -->
```

### Migration steps for existing users

#### Claude Code plugin

1. `/plugin uninstall specflow@specflow`
2. `/plugin marketplace add spec-foundry/specfoundry`
3. `/plugin install specfoundry@specfoundry`
4. Update any project `.claude/settings.json` blocks that reference the marketplace by name:
   ```diff
   - "extraKnownMarketplaces": {
   -   "specflow": { "source": { "source": "github", "repo": "batidiane/specflow" } }
   - },
   - "enabledPlugins": { "specflow@specflow": true }
   + "extraKnownMarketplaces": {
   +   "specfoundry": { "source": { "source": "github", "repo": "spec-foundry/specfoundry" } }
   + },
   + "enabledPlugins": { "specfoundry@specfoundry": true }
   ```

#### GitHub Copilot installer

Re-run the installer against any project that previously installed via `install.sh`:

```bash
curl -fsSL https://raw.githubusercontent.com/spec-foundry/specfoundry/main/install.sh | bash -s -- --force
```

Then, in each affected project, perform these one-time manual renames (the installer will not move existing user content for you):

1. **Rename your config directory.** If `.specflow/` exists at the project root, rename it: `git mv .specflow .specfoundry`. The new commands read `.specfoundry/config.md`.
2. **Rename your artifact tree.** If `docs/specflow/` exists, rename it: `git mv docs/specflow docs/specfoundry`. EARS, contracts, plans, and publish receipts live under the new path.
3. **Delete stale Copilot prompts.** The installer drops new files at `.github/prompts/specfoundry-*.prompt.md`, but the old `specflow-*.prompt.md` files are not removed automatically. After verifying the new prompts work, delete the old ones: `rm .github/prompts/specflow-*.prompt.md`.
4. **Manually delete the old `BEGIN specflow ... END specflow` block in `AGENTS.md`.** The new installer cannot find or refresh the old-format markers, so it appends a fresh `BEGIN specfoundry` block on top. Once the new block is in place, delete the old one by hand and commit. (One-time clean-up; future re-runs will refresh the new block in place.)
5. **Rename the lockfile.** If `.specflow.lock` exists, delete it — the installer writes a fresh `.specfoundry.lock`.

#### GitHub Projects field values

If your project's GitHub Project has custom fields whose values reference `specflow` (e.g., column names, label values), update them to `specfoundry`. The `kanban` skill reads field names from `.specfoundry/config.md`, so adjusting the config there propagates downstream.

### Compatibility & known issues

- **Old plugin keeps working.** Until you finish the migration, the archived `specflow` plugin remains functional against the now-frozen repo. There is no forced cutover.
- **No data loss path.** No automated step in this rename touches your `docs/`, `.specflow/`, or project content; the renames listed above are user-driven.
- **Mixed installs:** running the new installer in a project that still has `BEGIN specflow` markers in `AGENTS.md` will produce a duplicate marker block. Delete the old block manually (see migration step 4).

[1.2.0]: https://github.com/spec-foundry/specfoundry/releases/tag/v1.2.0
