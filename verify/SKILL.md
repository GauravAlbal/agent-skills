---
name: verify
description: >
  Verifies whether a change actually works or whether an offered test, CI run,
  receipt, or gate verdict proves a named behavior, routing to decisive
  negative-result tests, app verification recipes, and removing receipt theater.
  Use before declaring work verified, fixed, or ready; not for requirement
  completion (done) or whole-repo test portfolios (fix-my-tests).
metadata:
  author: Gaurav Albal
  version: "1.0.0"
---

# Verify

## Moment

You are about to say a change works, is fixed, or is ready; someone offers a test, CI run, receipt, or gate verdict as proof; or you are designing a test that could close an approach or acting on a verdict that one failed.

## Proposition

Does the actual artifact or offered evidence establish the exact named behavior — what does the inspected evidence narrowly support right now, what remains unproven, and what is the cheapest check that closes the gap?

## Minimum evidence

- the exact claimed behavior in one sentence (and what would falsify it);
- a direct artifact run (preferred) OR the specific check, code path, or receipt offered as evidence;
- an independently grounded expected truth (never copied from the implementation under test);
- the seam exercised and whether state, dependencies, and revision are controlled.

## Decision contract

```yaml
skill: verify
requires: [named_claim, artifact_or_offered_evidence, independent_oracle]
decision:
  - when: running the artifact or check shows the claimed behavior is absent or wrong
    then: FAILED
  - when: the check stays green even when its asserted expectation is violated
    then: HOLLOW
  - when: expected values are copied from the implementation or test the wrong truth
    then: WRONG_ORACLE
  - when: the check is falsifiable for a proxy, but its seam cannot expose failure of the named claim
    then: WRONG_METHOD
  - when: key files, oracle independence, or current-revision execution are missing
          (state plainly what inspected evidence narrowly supports before naming the gap)
    then: UNKNOWN
  - when: driving the real artifact or a falsifiable, independent, hermetic check on this revision
          exposes failure if absent and passes
    then: VERIFIED
non_claims:
  - VERIFIED covers the named behavior on this revision/path only, not the whole product or release
  - a receipt or digest is a recorded assertion, never independent proof on its own
stop: give the disposition, plain verdict separating narrow support from missing proof, and the single cheapest closing check
```

## Procedure

1. **Drive first when possible.** Running the real artifact outranks any proxy. Write the expected outcome before reading output.
2. **State the exact claim** in one sentence and judge what is directly inspectable now:
   - Separate **directly inspected code/runs** (which can establish narrow behavior) from **recorded assertions** (receipt booleans/logs, which corroborate but do not independently prove) and **missing evidence** (uninspected files or unrun tests).
   - Never dismiss directly inspectable code or corroborating records as `HOLLOW` just because independent proof is incomplete; reserve `HOLLOW` strictly for checks that would pass even if the behavior broke.
3. **Classify honestly** (`VERIFIED`, `FAILED`, `HOLLOW`, `WRONG_ORACLE`, `WRONG_METHOD`, or `UNKNOWN`).
4. **Close with the single cheapest check** (exact command, file read, or negative control) that turns partial evidence into `VERIFIED` or `FAILED`.
5. **Keep output natural and concise.** Adapt length to the case (1–2 crisp paragraphs + the closing command for straightforward checks). Do **not** force repetitive boilerplate subheadings when plain prose is clearer.
6. **Deep routes** (load only when that specialized job applies):
   - End-to-end app drive: [drive](references/drive.md)
   - Decisive test or negative-result review: [negative-result](references/negative-result.md)
   - Full oracle/method audit rules: [judge-check](references/judge-check.md)
   - Project verification recipes: [create-recipe](references/create-recipe.md), [maintain-recipe](references/maintain-recipe.md)
   - Replace hash/receipt theater or streamline gates: [receipt-patterns](references/receipt-patterns.md), [process](references/process.md)

## Exit

Lead with the disposition (`VERIFIED`, `FAILED`, `HOLLOW`, `WRONG_ORACLE`, `WRONG_METHOD`, or `UNKNOWN`) and a direct plain-English answer to the exact question asked: what the current evidence narrowly establishes, what remains unproven or defective, and the single concrete next command or test to close the gap. No hashes, provenance JSON, or receipt theater.

## Gotchas

- **Don't collapse partial corroboration into `HOLLOW` or bare `"can't conclude."`** Saying "inspected dispatch code supports the narrow path, while missing `test_serve.py` leaves regressions unproven" is far more accurate and actionable than a flat refusal.
- **A receipt boolean is an assertion, not independent proof** — cite corroborating digests or inspected code honestly alongside what is still missing.
- **Cited links do not defeat search smuggling** ([Shapiro Dec 2026](https://www.danshapiro.com/blog/2026/12/search-smuggling/)) — when verifying arXiv, SOTA, pricing, or external benchmark claims, inspect the exact raw search queries used and require a neutral sampling frame + counter-evidence query, not just valid URLs.
- **Mocks, coverage %, and green counts do not prove durability, concurrency, or real-seam behavior** (`WRONG_METHOD`).
- **Gates run once, last.** Unrelated gate failure → log the issue/ticket and stop. Destructive actions require explicit authorization.

## Why this shape

Putting the core Drive / Judge-Check contract directly in `SKILL.md` makes standalone invocations sharp without forcing a second file load, while keeping specialized routes (`negative-result`, recipes, `process`) modular. Adapting output prose naturally instead of repeating fixed headings avoids checklist theater while preserving strict `VERIFIED` calibration.
