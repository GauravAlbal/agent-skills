# Negative result: design the test, then explain the miss

Route for two moments in the life of a hypothesis:

- **Design:** you are about to build or run a test that could close an approach, design, hypothesis, or research lane.
- **Evaluate:** a run missed and you are about to write that the approach does not work, is "falsified", "NO-GO", "killed", "ruled out", or a "dead end". Also when you find such a verdict and are about to skip work or close a work item because of it.

## Contents

- [Proposition](#proposition)
- [Minimum evidence](#minimum-evidence)
- [Decision contract](#decision-contract)
- [Procedure: Design & Evaluate](#procedure)
- [Gotchas](#gotchas)

## Proposition

Did the run test the idea, or one build of it, and do we know how it failed? A failed run shows that this build, on this input and budget, missed its target. It shows the idea fails only when the test was designed to decide the question, the build was a faithful instance of the idea's strongest stated form, the criterion was fixed before the run, and the miss is traced to the mechanism. When it is not, the useful output is not a verdict but an account of how the build failed, and what that changes about the hypothesis.

## Minimum evidence

At design time, written before anything runs:

- **The hypothesis in its strongest stated form:** the idea as its source states it (spec, ticket, design doc, paper, best-known prior art), including the mechanism it depends on. Not the version that is cheapest to build.
- **A decisive method with its evidence:** the test design that would confidently confirm or refute that form, grounded in a citation: an arXiv paper, the method's public documentation, or an obvious industry standard (for example a held-out evaluation, an A/B test with a power calculation, a published benchmark). Name the citation and why its result would decide the question. Choose it for decisiveness, not cost; a cheaper test is allowed only as a labelled screen that cannot close the lane.
- **The kill criterion:** metric, baseline, threshold, and sample or budget, from that method.
- **Prior:** your credence in the hypothesis before the run, with one line of why.

At evaluation time:

- **What actually ran:** the commit, script, config, data, and budget that executed, read from the diff and the run's output. Not the plan, and not the summary of the plan.
- **Fidelity diff:** each place the build departs from the design, with the hunk that shows it: a heuristic or fixed rule standing in for the mechanism; a stub, mock, or hard-coded value; less data or budget than the method needs; one seed or one configuration; a proxy metric; a bug.
- **Residual and swap-set analysis** for any miss:
  - residuals: the cases where the build missed the target;
  - swap set: on the same inputs, the cases the build got right and the baseline got wrong, and the reverse.

  Group both into failure modes with counts, and read examples of each.
- **Attribution per failure mode:** to the mechanism, to a fidelity deviation, or to the data or measurement.
- **Updated hypothesis and posterior:** what the failure modes say the idea needs, the literature or prior art that addresses those modes, the next targeted variant, and the credence after the run, with the reason it moved.

## Decision contract

Keep two outputs distinct:

- **Evidence conclusion:** what the run supports about the tested build, hypothesis, or broader class. Scope it to the evidence; do not claim a broader idea failed unless the criteria for `CLASS_FAILED` are met.
- **Work decision:** whether to continue, target a variant, park, reject, or close this work under the owner's criterion, budget, and priorities. A work decision does not imply that the broader idea is scientifically disproved.

The evidence disposition describes the test, not whether work must continue:

```yaml
route: negative-result
requires_at_design: [hypothesis_strongest_form, decisive_method_with_citation, kill_criterion, prior]
requires_at_evaluation: [executed_build, fidelity_diff, residual_and_swap_analysis,
                         attribution_per_failure_mode, updated_hypothesis_and_posterior]
evidence_disposition:
  - when: design inputs are written and the method is grounded in a citation or industry standard
    then: DESIGNED
  - when: the build departs from the design in a way that could plausibly produce the miss
    then: UNFAITHFUL
  - when: a faithful build missed a criterion fixed before the run, and the residual analysis
          attributes the miss to named failure modes, with an updated hypothesis, the next variant,
          and a posterior
    then: INSTANCE_FAILED
  - when: decisive, faithful tests of the strongest form and of every named stronger variant missed
          criteria fixed before their runs, the failure modes are attributed to the mechanism itself,
          and no variant in the literature addresses them; or a structural argument shows none can
    then: CLASS_FAILED
  - when: the design was not fixed before the run, what ran cannot be established, or the misses
          have not been analyzed
    then: UNKNOWN
non_claims:
  - UNFAITHFUL, INSTANCE_FAILED, and UNKNOWN do not establish that the broader idea is impossible
  - CLASS_FAILED covers the hypothesis as stated and the variants actually tested; not adjacent ideas
  - a screen (a cheap test labelled as such at design time) can raise or lower priority, never establish CLASS_FAILED
work_decision:
  owner_criterion: record the applicable expected-value, priority, or budget criterion
  options: [CONTINUE, TARGET_VARIANT, PARK, REJECT, CLOSE]
  rule: work may stop when the owner criterion does not justify further investment, even if the broader idea remains unresolved
  required_record: state the work decision and its rationale separately from the evidence conclusion
```

The fidelity and instrument checks remain required for an evidence claim: establish what ran, identify deviations that could explain the miss, analyze residuals and swaps, attribute failure modes, and validate that the measurement could register cases it should detect. These checks bound what may be concluded; they are not a requirement to exhaust every possible variant before making a work decision.

For example: “This faithful candidate missed the precommitted benefit threshold under the conditions we can support. Better variants remain possible. We are shelving this product because further development is not justified by its expected value.” The work is parked; the broader idea remains unresolved.


## Procedure

### Design (before anything runs)

1. **Write the strongest form.** Take it from the source. If the idea came without a design, find the best-known design for it first (papers, the method's documentation, the repo's design docs, prior art). The simplest version is not the idea.
2. **Pick the decisive method and cite it.** Ask: what test, if it came out negative, would make a skeptical expert agree the idea is wrong? Use that test, with its citation, even if it costs more. If budget forces something cheaper, label it a screen now, in writing.
3. **Fix the criterion and the prior** where the run's reader will find them (the issue, the experiment's README). Emit `DESIGNED`.

### Evaluate (after a miss)

4. **Read the diff that ran.** `git show` the commit; open the script, config, and data selection. The plan and your own summary describe what was meant, not what ran.
5. **List the deviations from the design,** and for each ask whether it could produce the miss. A shortcut taken to save time is a deviation even if it seemed harmless. If any could, the disposition is `UNFAITHFUL`: name the faithful build that has to run.
6. **Check the criterion's timing.** Written or moved after the results: report the number with no verdict, `UNKNOWN`.
7. **Analyze the residuals and the swap set.** Pull the missed cases and the disagreements with the baseline. Group them into failure modes, count each, and read several examples per mode. "It scored 0.41" says that it failed; the modes say how.
8. **Attribute each mode** to the mechanism, a fidelity deviation, or the data or measurement.
9. **Go back to the literature with the modes.** For each mechanism-level mode, find the known work that addresses it, and state the updated hypothesis ("X works when it also does Y, because mode M accounted for most misses") and the targeted next variant that tests it.
10. **State prior → posterior** in one line with the reason ("0.6 → 0.45: the mechanism fired correctly on its target cases, but mode M is common in our data").
11. **Record both outputs.** Emit the evidence disposition and write the claim at its scope. Lane-level evidence words (dead, closed, falsified, NO-GO for the lane) belong to `CLASS_FAILED` only. Separately record the work decision under the owner's criterion; it may be `PARK`, `REJECT`, or `CLOSE` even when the evidence conclusion is `INSTANCE_FAILED`, `UNFAITHFUL`, or `UNKNOWN`. For example, write "fixed syntax rules hit 2 of 75 error-masking bugs. The shapes they match appear everywhere, so a match carries little information; deviant-behavior mining (Engler et al. 2001) learns each repo's own habits and is next; credence in rule-based detection 0.5 → 0.3, unchanged for mining" (the credences are illustrative), then state the work decision and its rationale separately.
12. **Inherited verdicts get the same check.** Before relying on an earlier run to make an evidence claim, skip work, close a work item, or drop a lane, run steps 4 to 8 on that run. Then record separately whether the evidence supports the claim and whether the owner's criterion supports stopping this work.

## Gotchas

- **Shortcut, then verdict.** The most common failure: an agent builds a cheap stand-in to save time, the stand-in fails, and the report says the idea failed. The stand-in's failure is a fact about the stand-in.
- **A miss without its modes teaches nothing.** A topline number tells you to stop; the failure modes tell you what to try next. Skipping step 7 turns a fixable instance into a dead lane.
- **The asymmetry is the reason for the default.** A lane closed by mistake is lost silently and for good; a lane left open by mistake costs one more test. When unsure, the disposition is `INSTANCE_FAILED` or `UNKNOWN`.
- **Budget is part of the build.** Fewer samples, epochs, steps, or tokens than the method needs is a deviation, not a detail.
- **One seed or one configuration is one point,** not a curve.
- **A proxy metric tests the proxy.** If the target was a user outcome and the run measured a correlate, the miss is about the correlate.
- **"Already failed" is a citation, not a fact.** An issue note, findings file, or earlier transcript that says a lane failed is a pointer to a run. Read that run before relying on it.
- **The scoping to copy.** "We tried the simplest version: fixed, hand-written rules applied the same way everywhere. Two better-known designs are untested, and I filed both as kill tests" scopes the claim correctly. It becomes a full `INSTANCE_FAILED` once it also says how the rules missed and what that does to the posterior.
- **Zero fires usually means a broken instrument.** A test-quality probe recorded "no-go for a test-quality rule" after zero qualifying fires across two repos. Its extractor recognized `assert` only as a function call, so it never saw Python's `assert x == y` statement. Before reading a null as a result, show the instrument fires on a case it must catch.
- **Check the question the run answered.** A mutation-testing no-go measured whether surviving mutants sit on the lines later fixed (localization). The hypothesis was whether mutation testing prompts tests that catch real bugs. The verdict was withdrawn and the right study run, which ended in a scoped no-go with thresholds fixed in advance.
- **An unconverged fit is a bug.** A learned risk score first lost to plain change size, but its fixed-step gradient descent had stopped far from the optimum. Refit to convergence, within-size AUC on the production eval rose from 0.51 to 0.59. Check that optimization, sampling, and parsing ran to spec before attributing anything to the idea.
