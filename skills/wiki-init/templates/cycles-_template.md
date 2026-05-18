---
title: "Cycle <ISSUE-OR-PR> — <short slug>"
issue: <github-issue-number-or-PR-number>
slug: <kebab-case-slug>
contract: <CONTRACT-### or "(none)">
requirements: [<REQ-### ...> or empty]
date: <YYYY-MM-DD>
workflow: <triad | superpowers | self-drive | other>
commits: [<short-sha ...> or empty]
---

<!--
  GROUNDED CAPTURE. This file is written by the IMPLEMENTING SESSION
  (`/specfoundry:implement` final capture step) from first-hand cycle facts —
  what was actually built, what actually broke, what was actually decided.

  It is NOT written by @wiki-curator. The curator only READS this file later,
  end-of-sprint, to compile `sources/` → `wiki/`. If you are the curator and
  this file is missing or empty: STOP. Do not reconstruct it from the diff,
  the conversation, or inference. Surface SOURCE MISSING.

  Rule for the writer: if a claim has no basis in this session, OMIT it.
  Never infer, never round up, never invent file paths, keys, or findings.
  Every section may legitimately be "(none observed this cycle)".
-->

# Cycle <ISSUE-OR-PR> — <short slug>

## 1. Summary

What shipped, in 2–4 sentences. State the GOAL as delivered, not as planned.
Name the primary files/modules touched. Ground every sentence in §9.

## 2. Implementation choices

Decisions taken during the cycle with > 3-month consequences (ADR fuel). One
bullet per decision:

- **<decision>** — chose <X> over <alternative(s)> because <one-line rationale>.
  Source: <file path / commit / contract clause>.

If no consequential decision was made: `(none this cycle)`.

## 3. Errors & surprises

Test failures hit, dead ends, debugging detours, anything that did not work
first try. This is the raw material lessons are distilled from — be honest, not
tidy.

- <what broke> → <what it turned out to be> → <how it was resolved>.

## 4. Lessons learned

Generalizable rules. Strong signal: an anti-pattern caught by `@code-reviewer`
or `@security-auditor`, or a REFACTOR decision that generalises beyond this
cycle. Each lesson gets a `Why:` line.

- **<memorable name>** — <one-paragraph rule>. **Why:** <cite the cycle fact>.

## 5. Owner HITL decisions

Outcomes of the REFACTOR gate and any OWNER DECISION items resolved at a HITL
pause. Quote the owner's wording where it matters (ADR fuel).

- <decision> — owner said: "<verbatim or close paraphrase>".

## 6. Public surface touched

Only what this cycle actually added/changed. `(none)` per line is valid.

- **Interfaces:** <HTTP route / exported type / CLI cmd / event payload + canonical-source file> | (none)
- **Flows:** <user journey added/changed + EARS REQ-###> | (none)
- **Dependencies:** <external service/package added/changed + criticality> | (none)
- **Policies:** <non-functional rule added/changed + enforcement file> | (none)
- **Risks:** <`@security-auditor` finding / accepted risk + severity> | (none)

## 7. REFACTOR audit

Copy the audit tally verbatim from the REFACTOR gate:

```
New issues recommended: <count>
```

For each count > 0 item: one-line justification for why it could not be fixed
inline. Record SCOPE-001..006 dispositions (fixed inline / SKIP-untouched /
SKIP-style / spec-gap-to-specify).

## 8. Open questions / spec gaps

Gaps that should re-enter the pipeline via `/specfoundry:specify` — NOT filed as
standalone issues here. `(none)` if clean.

- <gap> → route: `/specfoundry:specify`.

## 9. Sources

The grounding ledger. Every claim above must trace to a line here.

- Issue / PR: #<n> — <title>
- Contract: <CONTRACT-### or "(none)">
- Requirements: <REQ-### ... or "(none)">
- Commits: <short-sha ...>
- Files touched: <path>, <path>, ...
