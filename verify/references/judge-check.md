# Judge a check offered as proof

Route for: green tests, CI, coverage, a receipt, or an acceptance verdict is offered as the reason a named behavior is established. This is the decision contract of the retired `proof` skill.

## Proposition

Does this specific check, on this revision, provide valid evidence for the named behavior?

## Minimum evidence

- the claimed behavior in one sentence;
- the check itself;
- the expected truth, grounded independently of the implementation under test;
- the mechanism or seam the claim depends on;
- instrument validity: ownership of the dependencies, time, randomness, and state relevant to this claim;
- output showing the check ran on this revision.

## Decision contract

```yaml
route: judge-check
requires: [claimed_behavior, check, independently_grounded_oracle, claim_seam, instrument_validity, current_run]
decision:
  - when: the check shows the behavior absent or wrong
    then: FAILED
  - when: the check stays green when its asserted expectation is violated
    then: HOLLOW
  - when: the check exercises the behavior against the wrong expected truth, including
          expected values copied from the implementation under test
    then: WRONG_ORACLE
  - when: the check is falsifiable for what it exercises, but its method or seam cannot expose
          absence of the named behavior
    then: WRONG_METHOD
  - when: the behavior, the check, the oracle's independence, the instrument's validity, or a
          run on this revision cannot be established
    then: UNKNOWN
  - when: the check would fail without the behavior, its oracle is independent, its seam can
          expose the failure, its instrument is valid and hermetic, and it ran on this revision
    then: VERIFIED
non_claims:
  - VERIFIED covers this claim/check pair only; not the product, the task, or the test portfolio
stop: emit one disposition for this claim/check pair
```

## Procedure

1. **Name the behavior** in one sentence. If no specific check was named, find it in the repo now, or answer `UNKNOWN`. Do not pick a green test to bless the claim.
2. **Name the proposition the check exercises, and its opposite.**
3. **Falsifiability.** Would this exact check still pass if its asserted expectation were violated? If so: `HOLLOW`.
4. **Oracle.** Expected values copied from the implementation are `WRONG_ORACLE` for a correctness claim. An explicit requirement, an independent reference, or an accepted baseline (for a preservation claim) can ground it. Another model agreeing is not acceptance.
5. **Method and seam.** If the check is falsifiable, but only for a proxy that cannot expose absence of the named behavior: `WRONG_METHOD`.
6. **Instrument and currentness.** The check must control the dependencies, time, randomness, and state the claim depends on. It must not pass through shared state, lucky timing, skip-as-green, or green retries, and it must have run on this revision. If not: `UNKNOWN`, with the reason.
7. **Prefer a drive when you can.** If the real artifact can be driven cheaply, [drive](drive.md) it; a drive outranks any proxy.

## Gotchas

- **Unit tests can be the wrong method.** A unit test can be perfectly falsifiable and still be the wrong method for crash recovery, concurrency, or external compatibility.
- **Mocks and fakes have limits.** A mocked persistence test does not establish crash durability. A sleeping-thread test does not establish a concurrency invariant. An internal fake alone does not establish an external protocol's compatibility.
- **Green is not a claim.** A green color, a test count, or a coverage percentage does not establish a behavior.
- **Receipts are not checks.** A receipt, hash, or acceptance verdict is not a check of the behavior. Judge the check the gate ran, not the gate's record of having run it.
