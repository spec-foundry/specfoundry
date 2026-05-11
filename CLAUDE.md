# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is the **source repository for the `specfoundry` plugin** — not a project that consumes specfoundry. The brand, paths, slash-commands, install URL, and local directory are all `specfoundry`. The plugin was previously named `specflow` and lives at `github.com/spec-foundry/specfoundry` (mirror-cloned from the original `batidiane/specflow` repo, which is now archived); git history may surface the old name.

`specfoundry` is a Specification-Driven Development toolkit that ships two ways from a single source of truth:

- **Claude Code plugin** — installed via `/plugin install specfoundry@specfoundry`. Surfaces nine `/specfoundry:*` slash-commands.
- **GitHub Copilot customization layer** — installed by `install.sh`. Surfaces matching `/specfoundry-*` Copilot prompts and a `wiki-curator` custom agent.

Both runtimes share the same canonical skill bodies. There is no per-platform fork.

## Canonical sources vs. platform wrappers

The single most important invariant in this repo:

| Layer | Path | Role |
|---|---|---|
| **Canonical** | `AGENTS.md` | Agent-neutral instructions (also the file installed at target root). |
| **Canonical** | `skills/<name>/SKILL.md` (+ `references/`) | One skill per pipeline step. The actual procedure. |
| **Canonical** | `agents/wiki-curator.md` | The wiki curator agent body. |
| **Claude wrapper** | `commands/<cmd>.md` | Thin slash-command wrapper. Loads the canonical skill via `Skill` tool. |
| **Copilot wrapper** | `.github/prompts/specfoundry-<cmd>.prompt.md` | Thin Copilot prompt. References the canonical skill via `#file:skills/<name>/SKILL.md`. |
| **Copilot wrapper** | `.github/agents/wiki-curator.agent.md` | Thin Copilot agent wrapper for the wiki curator. |

Wrappers never inline skill bodies. When editing behavior, **change the canonical skill**; the wrappers pick it up automatically. The 1:1 naming convention is enforced by `scripts/sync-to-copilot.sh` (presence check only — body drift is structurally impossible because the Copilot side uses `#file:` references rather than copies).

When `install.sh` runs with `--platform=copilot` (the default), it stages the canonical files and rewrites `#file:skills/` → `#file:.specfoundry/skills/` (and same for `agents/`) before copying into the target. The source repo always keeps the unprefixed paths.

## The nine pipeline commands

Commands `init`, `specify`, `contract`, `plan`, `publish`, `implement`, `status`, `wiki-init`, `wiki` — each one is a thin wrapper that loads a same-named skill (`project-initializer`, `ears-engineer`, `contract-writer`, `roadmap-planner`, `github-publisher`, `kanban` (for both `implement` and `status`), `wiki-init`, `wiki-curating`). When the user invokes a slash-command and behavior needs to change, edit the skill, not the wrapper.

## Commands you will actually run

There is no build, no test suite, and no linter — the entire repo is markdown plus two shell scripts.

```bash
# Verify Claude ↔ Copilot structural parity (presence check, no body diff).
# Exit 0 = in sync; exit 1 = missing or orphan wrapper.
scripts/sync-to-copilot.sh

# List the wrapper files that should exist (useful when adding a new command/agent).
scripts/sync-to-copilot.sh --list

# Dry-run the installer against the current dir without writing.
bash install.sh --dry-run

# Install into a target project (use --platform=both for a vendor-into-repo case).
bash install.sh --platform=both --target=/path/to/project
```

Whenever you add, remove, or rename a file under `commands/` or `agents/`, run `scripts/sync-to-copilot.sh` and resolve the diff by adding/removing the matching wrapper under `.github/prompts/` or `.github/agents/`.

## Install model (important context for editing `install.sh`)

`install.sh` is the moral equivalent of `/plugin install` for the Copilot side. Three things make it non-trivial:

- **`AGENTS.md` is marker-merged**, not overwritten. specfoundry content lives between `<!-- BEGIN specfoundry ... -->` / `<!-- END specfoundry -->`. The first append writes `AGENTS.md.bak`; subsequent runs refresh only the marked region in place. Do not change the marker strings — older installs depend on them.
- **`.github/` files are installed per file**, never as a directory wipe. The allowlist `GITHUB_FILES` in `install.sh` is the only set of paths the installer touches. Workflows, CODEOWNERS, issue templates, and unrelated prompts are never read or modified. When you add a new `commands/<cmd>.md`, you must also: (1) create the matching `.github/prompts/specfoundry-<cmd>.prompt.md`, and (2) add it to the `GITHUB_FILES` array in `install.sh`.
- **Vendored skill paths are layout-dependent.** `copilot` layout hides skills under `.specfoundry/skills/` and rewrites `#file:` references at install time. `claude` and `both` layouts keep canonical paths and skip the rewrite. Only the `copilot` branch calls `rewrite_file`.

## Architectural invariants you must respect

These come from `AGENTS.md` and the pipeline design. They cascade into every Prompt Contract and into every wiki write, so violations propagate.

### Scope Discipline (SCOPE-001..006)
Project `.specfoundry/config.md` files carry these constraints, and every contract injects them verbatim into its CONSTRAINTS section. The REFACTOR gate of `/specfoundry:implement` enforces them and demands `New issues recommended: [count]` (target 0) at the end of every audit. When editing skills or contract templates, do **not** weaken these:

- **SCOPE-001** Fix findings inline if < 30 min and the files are in the PR diff.
- **SCOPE-002** Zero new issues per PR is the target; every new issue needs a one-line justification.
- **SCOPE-003** `gh issue list --search "<keywords>" --state open` before creating any issue.
- **SCOPE-004** Style preferences are SKIP, not DEFER.
- **SCOPE-005** Spec gaps re-enter the pipeline via `/specfoundry:specify`, never as standalone issues.
- **SCOPE-006** Vendor docs override contract FORMAT; flag the deviation in the PR.

### Two-pass HITL on every wiki write
`/specfoundry:wiki`, `/specfoundry:wiki-init`, and the wiki-curator agent always: (1) read + propose a Markdown diff, (2) wait for owner approve/modify/reject, (3) apply only the approved diff. The single exception is flipping `[PENDING] → [COMPILED]` markers on existing lines of `docs/wiki/sources/_pending.md`. Never combine the two passes, and never write under `docs/wiki/wiki/` without a prior diff proposal in the conversation.

### Never invent facts
If a claim cannot point to a source — cycle report under `docs/wiki/sources/`, REQ-### in an EARS doc, CONTRACT-### in a published receipt, file in the codebase, or documented spec — do not write it. Flag the gap. Spec gaps route through `/specfoundry:specify` → `/specfoundry:contract`, not through ad-hoc invention.

### Format consistency outranks novelty
Imitate templates exactly: wiki per-category `_template.md` files, Prompt Contracts (4 sections, exact order: GOAL / CONSTRAINTS / FORMAT / FAILURE CONDITIONS), EARS (6 patterns, no others), plan hierarchy (Vision → Epic → Feature → Task, no new tiers). A new format idea is an OWNER DECISION, never a silent change.

### FORMAT must name binding sites
A Prompt Contract's FORMAT section names both the artifact file **and** its binding site whenever an artifact needs separate registration to become reachable (route on a mux, screen on a router, scheduled job on a scheduler, event subscription, migration list entry, CLI command registration). An artifact without its binding ships unreachable. This rule is enforced by `skills/contract-writer/SKILL.md`; preserve it when editing.

## Pipeline shape (for context when editing skills)

The pipeline is a chain of markdown artifacts where each step reads what the previous step wrote:

```
docs/specfoundry/
  ears/         ← /specfoundry:specify writes (EARS requirements)
  contracts/    ← /specfoundry:contract writes (Prompt Contracts, traces to REQ-###)
  plans/        ← /specfoundry:plan writes (Vision → Epic → Feature → Task hierarchy)
  published/    ← /specfoundry:publish writes receipts mapping CONTRACT-### → GH issue#
```

Plus the engineering wiki, which is upstream of product docs / ops docs / compliance docs:

```
docs/wiki/
  sources/      ← append-only raw record (cycles, decisions, _pending.md queue)
  wiki/         ← curated derivative — ONLY @wiki-curator writes here
```

`sources/` is immutable raw input; `wiki/` is the curated derivative. If the curated layer drifts, recovery is rebuild-from-sources. Inside `wiki/`, the four control files are load-bearing:

- `_pending.md` (in `sources/`) — compilation queue. Curator may only flip `[PENDING] → [COMPILED]` on existing lines.
- `_log.md` — append-only audit trail of every curator run.
- `_hot.md` — `< 500` token briefing; refreshed only by Mode B (end-of-sprint compilation).
- `index.md` — full catalog, re-listed on every Mode B run.

The mandatory read order for any agent consulting the wiki at runtime is `_hot.md` → `index.md` → specific files. This is enforced by `docs/wiki/wiki/CLAUDE.md` (auto-loaded by Claude Code inside the wiki tree).

## Tool surface translation

Skills are written in Claude Code tool vocabulary (`Read`, `Write`, `Edit`, `Bash`, `Skill`, `Grep`, `Glob`). Non-Claude runtimes translate at the tool level — never by rewriting the skill body. The translation table lives in `AGENTS.md § Tool surface translation`. When adding new skill steps, keep using Claude Code tool names so the Copilot/Codex/Gemini translation stays mechanical.

## Versioning

Plugin version lives in `.claude-plugin/plugin.json` (currently `1.2.0` — bumped from `1.1.0` for the `specflow` → `specfoundry` namespace rename, which is a breaking change for existing users of the old slash-command namespace). The marketplace manifest is `.claude-plugin/marketplace.json`. `package.json` is a stub for npm tooling discovery and does not drive anything. The installer pins by `--ref=<branch|tag|sha>` and writes a `.specfoundry.lock` at the target with `ref + commit + platform + timestamp`.

## Reference

- Full pipeline narrative and install instructions: `README.md`
- Per-step procedures: `skills/<name>/SKILL.md`
- Cross-runtime contract: `AGENTS.md` (also the file deployed at target root)
- Wiki curator procedure: `agents/wiki-curator.md` + `skills/wiki-curating/SKILL.md`
