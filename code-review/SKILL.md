---
name: code-review
description: >
  Use to review a diff before it ships: check it against a fixed seven-item
  rubric (acceptance criteria, correctness, callers, tests, safety, leftovers,
  repo rules) and return APPROVE or CHANGES_REQUIRED with only blocking
  findings, each with file:line and a concrete failing case. One pass; no
  style, structure-preference, naming or hypothetical findings. Not for plan
  review or repo-wide audits.
metadata:
  author: Gaurav Albal
  version: "1.0.0"
---

# Code review

## Moment

A diff is ready to ship and needs one independent review before it lands — such as a major diff, a shared or irreversible surface, or a contract/schema change. The reviewer gets the diff and the acceptance criteria, not the author's reasoning.

## Proposition

Does this diff, as written, contain a defect that should block it? Only the rubric below defines a defect. Anything outside it is not a finding.

## Minimum evidence

- the diff (a base and head revision, or a patch);
- the acceptance criteria the diff claims to meet;
- read access to the repository at head, to follow callers and run a check.

## Decision contract

```yaml
skill: code-review
requires: [diff, acceptance_criteria, repository_at_head]
rubric:
  R1_acceptance: every criterion is met by code in the diff
  R2_correctness: no concrete input or state makes the changed code return a wrong result, crash, lose an error, or regress performance on a stated input size
  R3_callers: every caller, test expectation and doc of a changed signature, output, schema or behavior is updated
  R4_tests: some check would fail if this diff's behavior regressed; no test was deleted, skipped or loosened to pass
  R5_safety: no data loss, unguarded destructive action, exposed secret, auth or permission gap, or injection with a concrete exploit path
  R6_leftovers: nothing ships that was not meant to (debug output, stub or placeholder code, commented-out code, unrelated behavior changes)
  R7_repo_rules: no violation of a written repo or standing rule, quoted
finding_qualifies_when:
  - introduced by this diff, not pre-existing
  - the failing case needs no unstated assumption about inputs, callers or environment
  - the affected path is shown (file:line, caller, or command)
  - the author would fix it once shown
  - complaints about authorized, intentional behavior changes are not findings, unless the change violates a binding requirement, acceptance criterion, safety constraint or written repository rule
decision:
  - when: diff or criteria missing, or the reviewer cannot read every changed line
    then: CANNOT_REVIEW
  - when: any rubric item has a qualifying FAIL
    then: CHANGES_REQUIRED
  - when: every item is PASS or N/A
    then: APPROVE
non_findings: [style, naming, formatting, comments, size, structure_preference, alternative_designs, hypothetical_future_needs, pre-existing_issues]
non_claims:
  - APPROVE is candidate-aware inspection, not proof the change works; the run-it check (verify) and the repo's gates still apply
stop: one pass; one finding per root cause; a re-review checks only the prior FAILs and the new delta
```

## Procedure

1. **Read the criteria, then every changed line.** If the diff is too large to read every changed line, return `CANNOT_REVIEW` and ask for it to be split.
2. **Walk the rubric in order.** Give each item PASS, FAIL or N/A. For R1, map each criterion to the file:line that meets it; a criterion with no code behind it is a FAIL.
3. **Search callers for R3.** Every changed public name, flag, output field or file format: a stale caller or test expectation is a FAIL.
4. **Earn every FAIL.** Write the concrete failing case (input or state, expected versus actual) or quote the rule, then check it against `finding_qualifies_when`. If any condition fails, drop it. Run the failing case when that is cheap. For R5, require an exploit or loss path an attacker or operator could actually reach; theoretical races, speculative denial of service, test-only concerns and hardening suggestions are not findings, but a demonstrated reachable failure (including a reachable denial of service) or a real credential committed in test code remains a finding.
5. **Return the report and stop.**

## Exit

```text
Disposition: APPROVE | CHANGES_REQUIRED | CANNOT_REVIEW
R1 acceptance  PASS|FAIL|N/A   (criterion → file:line, one per criterion)
R2 correctness PASS|FAIL|N/A
R3 callers     PASS|FAIL|N/A
R4 tests       PASS|FAIL|N/A
R5 safety      PASS|FAIL|N/A
R6 leftovers   PASS|FAIL|N/A
R7 repo rules  PASS|FAIL|N/A
Findings (FAIL only): R# · file:line · failing case or quoted rule · smallest fix
```

## Gotchas

- **No "other" bucket.** A concern that fits no rubric item is not reported, even as a suggestion.
- **Advice is not a finding.** "Consider", "might want to" and "could be cleaner" never appear.
- **Structure is not in this rubric.** Design-rent tools (`simplify`) own architecture and structure. A structural problem counts here only through a concrete R2–R5 failure.
- **Green checks are not R4.** R4 asks whether a check would fail if the behavior regressed, not whether checks pass. A check that could not have failed (no control, no baseline failure) is not evidence. Test-portfolio adequacy belongs to `fix-my-tests`.
- **A second pass is not a fresh review.** Check each earlier FAIL and run the rubric over the new delta only.
- **R7 needs the rule's text.** A rule you cannot quote is a preference.

## Why this shape

Open-ended reviews never converge: each pass finds something new to suggest, and the author cannot tell blocking from taste. A closed rubric makes the review finite and repeatable. The seven items focus strictly on what blinded diff review actually confirms as shipping defects — correctness and safety bugs plus the contract checks every change owes (criteria met, callers updated, regressions guarded, nothing stray shipped, written rules kept) — while keeping style and structural preferences out of the blocking path.
