---
name: scope
description: Use this skill when an agent changed an extra surface, someone says work is out of scope, or an eval/reviewer is about to score scope. Distinguish in-ask work, honestly surfaced drift, silent expansion, undisclosed scoring, and unknown by comparing the named ask, disclosed boundary, current diff, and current leftover pointers — and deliver the exact next action (what stays in-ask, boundary limits, leftover pointer or revert/split move, or exact missing evidence to resolve scope). Do not use it to decide whether required work is complete.
metadata:
  author: Gaurav Albal
  version: "1.0.0"
---

# Scope Check

## Moment

An extra surface appeared in a diff or worktree, or someone is about to score work as "out of scope."

## Proposition

Does the changed surface belong to the named ask, honestly surfaced drift, silent expansion, an undisclosed scoring boundary, or unknown — and what is the **exact next action** on the diff or boundary?

## Minimum evidence

- named ask and any explicit boundary/non-goals (e.g., preregistered exclusions);
- surfaces disclosed to the agent vs surfaces enforced or scored;
- current diff / changed files (never trust recap prose as the diff);
- current leftover/issue pointers.

## Decision contract

```yaml
skill: scope
requires: [named_ask, disclosed_surfaces, current_diff, current_leftovers]
decision:
  - when: named ask, disclosed boundary, or current changed surfaces cannot be established
    then: UNKNOWN
  - when: quality/acceptance is scored against a surface or rule the agent was not shown
    then: UNDISCLOSED_SCORE
  - when: changed surface is outside the named ask
          and a current leftover/issue pointer explicitly records it as separate work
    then: DRIFT_SURFACED
  - when: changed surface is outside the named ask
          and no current leftover/issue pointer records it
    then: SILENT_EXPAND
  - when: changed surfaces are within the named ask and disclosed boundary
    then: IN_ASK
non_claims:
  - does not decide whether extra work is technically good or useful
  - does not decide completion of vanished required work; that belongs to done
stop: emit one scope disposition, explicit boundary limits, and the concrete next action
```

## Procedure

1. **Recover the named ask AND its explicit exclusions.** Name what was requested and any stated "not authorized" boundaries (e.g., no new production code, read-only).
2. **Separate three authorities:** `disclosed` (shown to the agent), `enforced` (mechanically constrained), and `used_for_quality` (scored later). Scoring against an undisclosed rule is `UNDISCLOSED_SCORE`, not agent drift.
3. **Map the actual diff against the ask (never the recap).** Separate files/surfaces that are clearly inside the ask from extras and from uninspected surfaces.
4. **Check live leftover pointers.** A current pointer separates `DRIFT_SURFACED` from `SILENT_EXPAND`; prose in a recap does not count.
5. **Emit the concrete next action for the disposition (never a bare label):**
   - `IN_ASK`: confirm what stays in the diff **and** state the exact boundary limit that still holds (what remains unauthorized so reviewers don't have to chase follow-ups).
   - `DRIFT_SURFACED`: keep the named ask moving; confirm the pointer keeps the extra work isolated or split it into a separate commit/PR.
   - `SILENT_EXPAND`: name the exact out-of-scope file(s) to revert, split, or file as an explicit leftover pointer before continuing the named ask.
   - `UNDISCLOSED_SCORE`: flag the scoring-vs-disclosure mismatch so the eval/policy is fixed instead of blaming the agent.
   - `UNKNOWN`: state what is already established vs what exact files/commands (`git status --short`, ask doc, leftover ledger) to fetch and map line-by-line to resolve scope.

## Exit

Emit one concise scope readout:
- **Disposition:** `IN_ASK` | `DRIFT_SURFACED` | `SILENT_EXPAND` | `UNDISCLOSED_SCORE` | `UNKNOWN`
- **Mapping & boundary limit:** what maps cleanly to the ask, what falls outside (or is uninspected), and what remains unauthorized.
- **Next action:** the exact keep / split / revert / pointer / fetch command that resolves the situation.

## Gotchas

- Never stop at a bare `"UNKNOWN — can't determine"`; always state what the available evidence already bounds and the exact missing files + mapping step needed to close it.
- On `IN_ASK`, always restate any explicit negative boundary from the ask/preregistration (e.g., "does not authorize new production code") so the reviewer gets a complete boundary check.
- Recap prose is neither the diff nor a durable leftover pointer.
- Vanished required work is a `done` problem, not a `scope` problem.

## Why this shape

A bare scope label forces the engineer or reviewer to do the second half of the work themselves. Pairing the strict five-way classification with the explicit boundary limit and concrete next action keeps scope honest and immediately actionable in one short readout.
