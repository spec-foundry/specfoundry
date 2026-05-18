---
agent: agent
description: "Implement a specfoundry task using TDD. Reads the Prompt Contract, moves the task to In Progress, and delegates to the TDD workflow."
tools: ['search/codebase', 'edit/editFiles', 'search/fileSearch', 'search/changes', 'read/problems', 'web/githubRepo']
---

# /specfoundry-implement

Implement a specfoundry task using TDD. Read the Prompt Contract, move the task to **In Progress (Triad Active)**, drive RED → GREEN → REFACTOR, pause at the REFACTOR gate for human review, then leave the task in **HITL Review**.

**Input:** `${input:task:GitHub issue number or CONTRACT-### ID (e.g. '49' or 'CONTRACT-001')}`

## Preconditions

1. Check `.specfoundry/config.md`. If present, read it. If missing, warn but continue — implementation can work without config, just without project-specific defaults.
2. If the input is empty, ask: *"Which task should I implement? Provide a GitHub issue number or CONTRACT-### ID. Run `/specfoundry-status` to see what's ready."*

## Resolve the task

- **If the input is a number** (issue number) — run `gh issue view <number> --repo <owner>/<repo> --json body,title,labels,milestone,projectItems` and extract the Prompt Contract from the body.
- **If the input is `CONTRACT-###`** — read the latest receipt under `docs/specfoundry/published/` to find the matching issue number; if no receipt exists, read the contract doc directly under `docs/specfoundry/contracts/`. Extract the Prompt Contract.

## Validate state (reject out-of-order implementations)

- **Done** → STOP. *"This task is already complete."*
- **In Progress (Triad Active)** → ask: *"This task is already In Progress. Resume?"*. Continue on yes.
- **HITL Review** → STOP. *"This task is awaiting HITL review, not implementation."*
- **Icebox** → warn: *"This task hasn't been moved to To Do yet. Implement anyway?"*. Continue on yes.
- **To Do (Ready)** → proceed.

## Kanban transition

Move the task to **In Progress (Triad Active)** using the procedure in `#file:skills/kanban/SKILL.md`. Auto-move — no confirmation needed; invoking `/specfoundry-implement` is the confirmation.

## TDD workflow

The Prompt Contract maps to TDD as: **FAILURE CONDITIONS** → RED tests, **CONSTRAINTS** → architectural boundaries, **FORMAT** → file outputs, **GOAL** → acceptance criterion. The contract's CONSTRAINTS already carry SCOPE-001..006 from `.specfoundry/config.md`.

Workflow selection (in order):

a. **If `/triad` is available** in the project — invoke it with the full Prompt Contract (including SCOPE-001..006) as the task specification. **Preferred.**
b. **Else if `superpowers:test-driven-development` is available** — fall back to it with the same input.
c. **Else (Copilot-only fallback)** — self-drive RED → GREEN → REFACTOR using `#search/fileSearch` to locate or create test files, `#search/changes` and `#read/problems` to inspect the diff and lint output, and `#edit/editFiles` to apply changes. Same rigour as triad: write failing tests first, make them pass with the smallest change, then refactor under SCOPE-001..006.

## REFACTOR gate (SCOPE-001..006 enforcement)

At REFACTOR, apply:

- < 30 min finding touching files already in the PR diff → **fix inline** (present to HITL as *applied*, not as follow-up).
- Finding in a file **outside the PR diff** → **SKIP** (note as *out of scope — untouched file* in the audit report; no follow-up issue).
- Style preference with no correctness impact → **SKIP permanently**.
- Genuine spec gap → **pause and surface to owner** for `/specfoundry-specify` routing.
- Audit report MUST end with `New issues recommended: [count]` — target 0. Every count > 0 item needs a justification.
- Before recommending any new issue, run `gh issue list --search "<keywords>" --state open` (SCOPE-003).

## HITL gate

1. Move the task to **HITL Review** using `#file:skills/kanban/SKILL.md`.
2. Present the REFACTOR plan with the `New issues recommended: [count]` tally and the SCOPE-003 dedupe check output.
3. STOP and wait for owner approval.

## After approval

- Task stays in **HITL Review** until the user marks it Done after merge.
- Print: *"Task #{number} is in HITL Review. After merging, run: `/specfoundry-status move {number} Done`"*.

## Cycle source capture (mandatory final step)

After the task is marked Done, the **implementing session itself** writes a grounded cycle-source dump. This session has first-hand context of what was built, what broke, and what was decided — so it, and only it, can capture the cycle without inventing. This is a raw `sources/` capture, **not** a curated wiki write.

**Hard rules:** MUST NOT write under `docs/wiki/wiki/`; MUST NOT invoke `@wiki-curator` or `/specfoundry-wiki`; every claim MUST be grounded in the real cycle — if a fact has no basis, OMIT it (never infer file paths, keys, or findings).

1. If `docs/wiki/` is not initialized, print *"Wiki not initialized; run `/specfoundry-wiki-init` to enable cycle capture."* and skip the rest cleanly — do NOT fail the cycle.
2. Write `docs/wiki/sources/cycles/<issue-or-PR>-<slug>.md` using the seeded `docs/wiki/sources/cycles/_template.md` shape if present: summary, implementation choices + alternatives, errors & surprises, lessons learned, owner HITL decisions from the REFACTOR gate, public surface touched (interfaces/flows/deps/policies/risks), the verbatim `New issues recommended: [count]` tally with SCOPE-001..006 dispositions, open spec gaps, and a Sources ledger (issue #, CONTRACT-###, REQ-###, commit SHAs, files touched). Empty sections are `(none this cycle)` — never padded with invention.
3. Append one line under the live-queue marker of `docs/wiki/sources/_pending.md`:
   ```
   - YYYY-MM-DD — cycles/<issue-or-PR>-<slug>.md — [PENDING]
   ```
   Optionally add `[PENDING] <type> · issue #N · date:` candidate bullets.
4. Print: *"Cycle <id> captured and queued `[PENDING]`. Compilation `sources/` → `wiki/` is the job of `/specfoundry-wiki` (Mode B), run end-of-sprint."*

This capture lives in `/specfoundry-implement` because not every cycle runs through `/triad` and there is no "Phase 8.5" archiving hook — `/specfoundry-implement` is the single, workflow-agnostic producer of `sources/cycles/*.md`. Never silently skip it. The curator is never invoked here; it runs only end-of-sprint via `/specfoundry-wiki` (Mode B), under two-pass HITL, and refuses to run for any cycle with no source archive on disk.

## Reference

- Kanban transitions: `skills/kanban/SKILL.md`.
- Contract structure: `skills/contract-writer/SKILL.md`.
- Repo-wide rules: `AGENTS.md`.
