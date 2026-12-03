# Code Review example: blocking-only diff review (zero style nits)

## Moment

A PR adds `--strict` to a CLI linter and updates its parser. The reviewer receives the diff and the acceptance criteria without the author's rationale.

## Review Output

```text
Disposition: CHANGES_REQUIRED
R1 acceptance  PASS   (--strict exits 1 on advisories -> src/cli.py:84-92)
R2 correctness FAIL   (src/cli.py:88)
R3 callers     PASS   (tests/test_cli.py updated; no other callers of run_lint)
R4 tests       FAIL   (tests/test_cli.py:114)
R5 safety      PASS
R6 leftovers   PASS
R7 repo rules  N/A

Findings:
- R2 · src/cli.py:88 · Passing `--strict` on a file with 0 blocks and 2 advisories returns exit code 0 because `has_errors` checks `blocks > 0` before checking `strict and advisories > 0` · Evaluate `exit_code = 1 if (blocks > 0 or (strict and advisories > 0)) else 0`.
- R4 · tests/test_cli.py:114 · `test_strict_mode` only asserts `res.exit_code in (0, 1)`, so reverting the `--strict` branch still passes · Assert `res.exit_code == 1` on a fixture containing only advisories and `0` without `--strict`.
```

Notice what is **not** in the review: zero comments on variable naming, helper extraction, docstring style, or hypothetical future flags. Fix those two FAILs, re-check only R2/R4 and the new delta, and ship.
