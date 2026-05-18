---
description: "Implement a specfoundry task using TDD. Reads the Prompt Contract, moves the task to In Progress, and delegates to the TDD workflow."
argument-hint: "GitHub issue number or CONTRACT-### ID (e.g. '49' or 'CONTRACT-001')"
allowed-tools: ["Read", "Bash", "Skill", "Agent"]
---

Load the `specfoundry:kanban` skill for task transitions, then delegate to the TDD workflow.

The input is: $ARGUMENTS

Before running:
1. Check if `.specfoundry/config.md` exists in the working directory.
   - If it exists: read it.
   - If it does not exist: warn but continue — implementation can work without config.

2. If $ARGUMENTS is empty, ask: "Which task should I implement? Provide a GitHub issue number
   or CONTRACT-### ID. Run `/specfoundry:status` to see what's ready."

3. Resolve the task:
   **If $ARGUMENTS is a number (issue number):**
   - Fetch the issue body: `gh issue view {number} --repo {owner}/{repo} --json body,title,labels`
   - Extract the Prompt Contract from the issue body

   **If $ARGUMENTS is a CONTRACT-### ID:**
   - Read the latest receipt file from `docs/specfoundry/published/` to find the issue number
   - If no receipt exists, read the contracts doc directly from `docs/specfoundry/contracts/`
   - Extract the Prompt Contract

4. Verify the task is in a valid state for implementation:
   - If it's in "Done": STOP — "This task is already complete."
   - If it's in "In Progress": Ask — "This task is already In Progress. Resume?"
   - If it's in "HITL Review": STOP — "This task is awaiting HITL review, not implementation."
   - If it's in "Icebox": Warn — "This task hasn't been moved to To Do yet. Implement anyway?"

5. Move the task to "In Progress (Triad Active)" using `specfoundry:kanban` (auto-move, no confirmation needed).

6. Extract the Prompt Contract sections and delegate to the TDD workflow:

   **Handoff to TDD:**
   The Prompt Contract's FAILURE CONDITIONS become the RED phase test specifications.
   The CONSTRAINTS become the architectural boundaries.
   The FORMAT defines the exact file outputs.
   The GOAL is the acceptance criterion.

   **Scope Discipline (REFACTOR phase rules — pass verbatim to the orchestrator):**
   The contract's CONSTRAINTS block already carries SCOPE-001..006 from `.specfoundry/config.md`.
   The TDD orchestrator MUST apply these rules at the REFACTOR gate:

   - A finding fixable in < 30 min touching files already in the PR diff → **fix inline**.
     Present to HITL as "applied," not as a follow-up.
   - A finding in a file outside the PR diff → **SKIP**. Note as "out of scope (untouched
     file)" in the audit report. Do not recommend a follow-up issue.
   - A style preference with no correctness impact → **SKIP permanently**. Do not surface
     at HITL gate.
   - A genuine spec gap → **pause and surface to owner** for `/specfoundry:specify` routing.
     Do not file a standalone issue.
   - REFACTOR audit report MUST end with `New issues recommended: [count]` — target 0.
     Each count > 0 item must include a justification for why it cannot be fixed inline.

   **Skill resolution (check in this order):**
   a. If the project has a `/triad` command available — invoke `/triad` with the full Prompt
      Contract (including SCOPE-001..006) as the task specification. This is the preferred
      implementation workflow.
   b. Only if `/triad` does NOT exist — fall back to `superpowers:test-driven-development`
      with the full Prompt Contract as the task specification.

7. When TDD reaches the REFACTOR gate (human approval needed):
   - Move the task to "HITL Review" using `specfoundry:kanban`
   - Present the REFACTOR plan to the user — including the `New issues recommended: [count]`
     tally. If count > 0, require a one-line justification per item before approval.
   - Before presenting any recommended new issue, confirm the orchestrator ran
     `gh issue list --search "<keywords>" --state open` (SCOPE-003). If not, run it now.
   - STOP and wait for approval

8. After REFACTOR approval and completion:
   - The task stays in "HITL Review" until the user explicitly marks it Done
   - Print: "Task #{number} is in HITL Review. After merging, run:
     `/specfoundry:status move {number} Done`"

9. Cycle source capture (mandatory final step — runs regardless of TDD workflow):

   After the task is marked Done, the **implementing session itself** writes a
   grounded cycle-source dump. This session has first-hand context of what was
   actually built, what broke, and what was decided — so it, and only it, can
   capture the cycle without inventing. This step is a raw `sources/` capture,
   NOT a curated wiki write.

   **Hard rules for this step:**
   - It MUST NOT write anywhere under `docs/wiki/wiki/`.
   - It MUST NOT invoke `@wiki-curator` or `/specfoundry:wiki`.
   - Every claim MUST be grounded in this session's real facts. If a fact has no
     basis in the cycle, OMIT it. Never infer file paths, keys, or findings.

   Procedure:

   a. If `docs/wiki/` is not initialized, print one line — *"Wiki not
      initialized; run `/specfoundry:wiki-init` to enable cycle capture."* —
      then skip (a) the rest of this step cleanly. Do NOT fail the cycle.

   b. Write `docs/wiki/sources/cycles/<issue-or-PR>-<slug>.md`. Use the seeded
      `docs/wiki/sources/cycles/_template.md` shape if present. Fill it from the
      real cycle: summary, implementation choices + alternatives, errors &
      surprises, lessons learned, owner HITL decisions from the REFACTOR gate,
      public surface touched (interfaces/flows/deps/policies/risks), the
      verbatim `New issues recommended: [count]` audit tally with SCOPE-001..006
      dispositions, open spec gaps, and a Sources ledger (issue #, CONTRACT-###,
      REQ-###, commit SHAs, files touched). Sections with nothing to report are
      written `(none this cycle)` — never padded with invention.

   c. Append one line to `docs/wiki/sources/_pending.md` under the live-queue
      marker:

      ```
      - YYYY-MM-DD — cycles/<issue-or-PR>-<slug>.md — [PENDING]
      ```

      Optionally add inline candidate bullets the curator can act on later, of
      the form `[PENDING] <type> · issue #N · date:` (e.g.
      `[PENDING] ADR · issue #49 · 2026-05-18: chose Zustand over Redux`).

   d. Print: *"Cycle <id> captured to `docs/wiki/sources/cycles/<id>-<slug>.md`
      and queued `[PENDING]`. Compilation `sources/` → `wiki/` is the job of
      `/specfoundry:wiki` (Mode B), run end-of-sprint."*

   This capture lives in `/specfoundry:implement` (not in any specific TDD
   workflow) because not every cycle runs through `/triad`, and there is no
   "Phase 8.5" archiving hook — `/specfoundry:implement` is the single,
   workflow-agnostic producer of `sources/cycles/*.md`. Never silently skip it.
   The cycle is incomplete until the source dump exists and is queued.

   The curator is never invoked here. It runs only end-of-sprint via
   `/specfoundry:wiki` (Mode B), under two-pass HITL, against the sources this
   step produced — and it refuses to run for any cycle that has no source
   archive on disk.
