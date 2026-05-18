---
description: "Run @wiki-curator in full compilation mode against docs/wiki/wiki/ — performs cross-link integrity check, stale detection, confidence drift review, pattern promotion candidates, deduplication, and missing-page detection. Output is a diff proposal that requires owner approval before any wiki files are modified. Typically run end-of-sprint."
argument-hint: "(empty) or --scope <decisions|domains|patterns|interfaces|flows|runbooks|dependencies|policies|risks|glossary|lessons>"
allowed-tools: ["Read", "Bash", "Skill", "Agent"]
---

Run the **full compilation pass** of the engineering wiki under `docs/wiki/wiki/` via the `@wiki-curator` agent in Mode B.

The input is: $ARGUMENTS

## 1. Purpose

Run this command end-of-sprint, after a batch of related Triad cycles, or whenever the wiki feels drifted. In plain language, it asks the curator: *"What's missing? What's stale? What's contradicted? What deserves a confidence promotion or demotion?"* — the Karpathy LLM-Wiki "linting" pass.

Per-cycle source capture is **not** the job of this command. Each cycle's
grounded source dump (`docs/wiki/sources/cycles/<id>.md`) is written by the
implementing session itself as the final step of `/specfoundry:implement`.
`/specfoundry:wiki` is purely the Mode B / compilation entry point: it reads the
sources that step produced and compiles them into `docs/wiki/wiki/`. It never
generates a cycle source, and it refuses to run for a cycle that has no source
archive (see §3).

## 2. User Input

`$ARGUMENTS` may be:

- **empty** → full compilation pass over the entire `docs/wiki/wiki/` tree (all categories + glossary + lessons + index + control-file refresh).
- `--scope decisions` → limit to ADRs only. Stale ADRs, broken cross-links, confidence drift, supersession, deduplication.
- `--scope domains` → limit to domain primers only. Stale primers, missing pages, primer-to-cycle drift.
- `--scope patterns` → limit to patterns only. "Name 3" gate compliance, watchlist re-evaluation, repeated-mechanic scan.
- `--scope interfaces` → limit to public-contract pages. Surface scan against codebase for HTTP / TS / GraphQL / RPC / CLI / event surfaces; canonical-source drift demotions; stability and audience flags.
- `--scope flows` → limit to user journeys. EARS-spec-to-flow alignment, UI test plan coverage, branch completeness.
- `--scope runbooks` → limit to operational procedures. `last_drilled` health, missing rollback sections, missing verification.
- `--scope dependencies` → limit to external services. Lock-file deltas, criticality calibration, fallback presence, vendor-SLA changes.
- `--scope policies` → limit to non-functional rules. Enforcement-code traceability, regulatory authority links, exception approval paths.
- `--scope risks` → limit to threat-model / known-risk register. Mitigation completeness (current/planned/residual all present), `status: open` entries, lifecycle transitions, severity × likelihood calibration.
- `--scope glossary` → limit to glossary. Jargon-loops, duplicate definitions, over-referenced terms without a primer.
- `--scope lessons` → limit to lessons. Duplicate H2s, contradicted lessons, missing rationale.

- **a cycle / PR / issue identifier** (a bare number, `#N`, `PR-N`, or text that
  scopes the run to one cycle — e.g. a leftover `Mode A` request for a single
  cycle) → a **targeted distillation** request. This path is guarded in §3: it
  runs only if that cycle's source archive already exists on disk. The curator
  never generates the source.

Any other `$ARGUMENTS` value → echo the help block (the bullet list above) and exit cleanly without invoking the curator.

## 3. Precondition check

Before invoking the curator:

1. Verify `docs/wiki/wiki/` exists (relative to the working directory).
2. If it does not exist, output the message:

   *"Wiki not initialized; run `/specfoundry:wiki-init` first to bootstrap the layout (creates `docs/wiki/sources/` + `docs/wiki/wiki/`, seeds the four control files `_pending.md` / `_log.md` / `_hot.md` / `index.md`, and amends the project root CLAUDE.md with wiki policies)."*

   Then exit cleanly. **Do NOT attempt to run the curator on an absent wiki.**

3. Verify the four control files exist: `docs/wiki/sources/_pending.md`, `docs/wiki/wiki/_log.md`, `docs/wiki/wiki/_hot.md`, `docs/wiki/wiki/index.md`. If any are missing, output:

   *"Wiki is partially bootstrapped; re-run `/specfoundry:wiki-init` (idempotent — fills only what is missing) to seed the missing control files."*

   Then exit cleanly.

4. **Sourceless-cycle guard (hard pre-Pass-1 abort).** If `$ARGUMENTS` scopes
   the run to a specific cycle / PR / issue (per §2), resolve the expected
   source path `docs/wiki/sources/cycles/<id>-*.md`. If **no** matching file
   exists, ABORT — do not invoke the curator, do not enter Pass 1:

   *"No source archive for cycle `<id>`. Write the grounded
   `docs/wiki/sources/cycles/<id>-<slug>.md` dump first — it is produced by the
   final step of `/specfoundry:implement`, not by this command — or wait for the
   end-of-sprint Mode B pass. The curator must never distill a cycle from thin
   context."*

   This guard exists because a contextless curator with no source will
   fabricate file paths, keys, and findings. The two-pass HITL gate is the last
   line of defence; this precondition is the first — it ensures the curator is
   never even asked to distill a cycle that has no source artifact on disk. A
   full compilation pass (empty `$ARGUMENTS` or `--scope`) is exempt: it
   processes whatever `[PENDING]` sources exist and is a no-op when there are
   none.

5. If everything exists, continue to Execution.

## 4. Execution

Load the `wiki-curating` skill (the curator's own procedure manual), then invoke the `@wiki-curator` agent in **Mode B** with any scope filter from `$ARGUMENTS`.

The curator's two-pass discipline applies:

- **Pass 1: Read + Propose.** No writes. The curator walks the twelve-step compilation checklist (load tree → process pending queue → cross-link integrity → stale detection → confidence drift promotions → confidence drift demotions → pattern promotion candidates → deduplication → missing pages → refresh `_hot.md` → update `index.md` → append `_log.md` entry) and produces a single Markdown diff proposal. The diff includes both the curated-side changes AND the control-file updates (queue status flips, `_hot.md` rebuild, `index.md` rebuild, `_log.md` append).
- **STOP. Surface the diff to the owner. Do not write yet.**

Pass the scope filter (if present) to the agent in its invocation: e.g., *"Mode B, scope: decisions"*. The curator then loads only the relevant sub-tree (still respecting Mode B's full-tree budget for cross-link integrity).

## 5. HITL gate

The owner reviews the diff. Three outcomes are accepted — match the structure and language used by the project's REFACTOR HITL gate (e.g. a `triad.md` Phase 5 in projects that use a Triad workflow) so behavior is consistent across commands:

- ⛔ **Approve** — curator applies the diff verbatim.
- ⛔ **Modify** — owner edits the diff inline (in the response). Curator applies the modified version.
- ⛔ **Reject** — curator writes nothing and exits cleanly.

The owner may also approve subsets ("apply ADR-007, defer the glossary edits"). Treat that as Modify.

## 6. Apply phase

On approval (or modified approval):

1. The curator performs Pass 2 writes — inside `docs/wiki/wiki/`, plus status-marker flips on existing lines of `docs/wiki/sources/_pending.md` (the only `sources/` carve-out). Order: process pending entries first → curated-side writes → `_hot.md` refresh → `index.md` update → `_log.md` append.
2. After writes complete, output a summary:
   - **Pending queue.** Lines flipped from `[PENDING]` to `[COMPILED — ... by mode-B]`.
   - **Files written.** List paths with a one-line description per file.
   - **Lines added / removed.** Aggregate counts for the diff.
   - **Confidence-level changes applied.** Tabular: file → from → to → direction (promotion / demotion).
   - **Watchlist additions.** Patterns that did not yet meet the "Name 3" gate.
   - **Deferred items.** Anything the owner explicitly modified to defer.
   - **Hot cache.** Confirm `_hot.md` rebuilt (token count after refresh).
   - **Log entry.** Confirm one entry appended to `_log.md`.

3. Remind the owner: *"These changes are unstaged. Stage and commit separately when ready — `/specfoundry:wiki` does not commit."*

## 7. Failure modes

Handle each explicitly:

- **Curator finds nothing.** Output: *"No updates proposed; wiki is current."* Exit cleanly. Do not enter the HITL gate.
- **Diff rejected.** Output: *"Diff rejected; no changes written."* Exit cleanly.
- **Cross-link integrity check finds broken links.** Surface those in the diff as **MUST-FIX** items, separated from style-and-stale items. The owner may still reject the whole diff, but broken links are flagged as a different severity than "we should refresh this primer."
- **Boundary violation attempt.** If the curator at any point attempts to write outside `docs/wiki/wiki/` (other than the permitted status-marker flips on existing lines of `docs/wiki/sources/_pending.md`), abort the command and surface the violation: *"BOUNDARY VIOLATION: curator attempted to write to <path>; aborted, no changes written."* This is a defensive check — the curator's own prompt body forbids it, but the command guards against the failure mode in case the agent's reasoning lapses.
- **Token budget overrun (Mode B).** If the curator reports that even Mode B's full-tree budget is insufficient (very large wikis), suggest re-running with a `--scope` filter and exit cleanly without applying.

## 8. Notes

- `/specfoundry:wiki` is read-and-propose first, write-only-on-approval. Same shape as the REFACTOR gate.
- The curator never commits. Commits are the owner's call after the diff is applied.
- Per-cycle source capture is the final step of `/specfoundry:implement` (the implementing session writes `docs/wiki/sources/cycles/<id>.md` and queues it `[PENDING]`). This command is the compilation-pass entry point only — it reads those sources, never generates them.
