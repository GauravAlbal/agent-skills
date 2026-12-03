# Drive: prove it works on the real artifact

Route for: you are about to say a change works, is fixed, is qualified, or is ready.

## Proposition

Has the named behavior been observed on the artifact the user will actually run, at this revision, by an observation that would have come out differently if the behavior were absent?

## Minimum evidence

- **Expectation, written before observing:** the behavior in one user-visible sentence, and what failure would look like.
- **Artifact identity:** the build, install, or deploy the claim is about, as the tool itself reports it (version, commit, URL).
- **Observation:** the exact command, request, or UI path a user would take, with its raw output, exit status, and side effects.

## Decision contract

```yaml
route: drive
requires: [expectation_and_failure_signature, artifact_identity, observation]
decision:
  - when: driving the real artifact shows the behavior absent or wrong
    then: FAILED
  - when: the real artifact, driven through the user's path on this revision, matched the
          precommitted expectation
    then: VERIFIED
  - when: the artifact could not be driven (environment, credentials, spend, access) or its
          identity cannot be established
    then: UNKNOWN
non_claims:
  - VERIFIED covers the named behavior on this artifact; not the product, the release, or every risk
  - acceptance receipts, CI status, merge state, and hash or identity checks are delivery
    bookkeeping; by themselves they are never evidence that a behavior works
stop: emit one disposition; name the missing prerequisite with UNKNOWN
```

When the only evidence on offer is a test or check rather than a drive, use [judge-check](judge-check.md) instead.

## Procedure

1. **Write the expectation before you look.** Name the behavior, what failure would look like, and the artifact the user runs: the installed wheel, the deployed URL, the built binary. Name the source tree only when the claim is about the source.
2. **Use the repo's recipe if it has one.** A project-local `verify-<app>` skill (under `.agents/skills/` or `.cursor/skills/`) knows how to launch, doctor, and drive this app. Follow it. If none exists and you will drive this app again, see [create-recipe](create-recipe.md) after this drive.
3. **Doctor.** Confirm you are driving that artifact (version or commit, config, credentials), read once from the tool's own output. A doctor failure is an environment fact. Fix it if the fix is cheap; otherwise stop at `UNKNOWN` and name what is missing. Never substitute a mock, a fixture registry, or a fake credential for the seam the claim depends on.
4. **Drive the user path once,** with the smallest real input that exercises the behavior: a CLI command, an HTTP request, a browser flow, or a public API call. That command and its output are the evidence. Keep them where the next reader will look: the report, the PR, the issue.
5. **Read the output, not the exit code.** Exit 0 with an empty or partial result is not success. Compare what you saw with step 1.
6. **Emit one disposition.** Only then do delivery bookkeeping (commit, acceptance gate, push), once. See [receipt-patterns](receipt-patterns.md) (*No receipt machinery*).

## Gotchas

- **Exit 0 can hide a failed job.** A code-review CLI exited 0 after every verification child hit its deadline, with zero findings verified.
- **A refusal smoke tests the guard, not the job.** "Correctly refuses unsupported effort before calling the provider" shows the guard works; it does not show the product reviews anything.
- **Defaults are part of the behavior.** A built-in route that the shipped runtime does not catalogue fails on the first real run, and fixture configuration hides that.
- **Fixtures turn a drive into a fixture test.** A fixture model registry, fake API key, or stub provider is not the product's real seam.
- **The real drive is usually cheap.** The first real end-to-end run of that CLI wheel found four defects in about ten minutes; days of acceptance work had not found them.
