# Repair the process: a safe default and a loop to hill-climb

Route for: the way work gets verified and shipped is itself the problem. Turns go to gates, receipts, and rework; drives happen late or never; or someone asks how to make the process better. The output is a proposal, not a lecture: one safe-by-default process, the metric hierarchy it climbs, and the first change to try.

## Procedure

1. **Measure before proposing.** Use the hierarchy below. Compute what is computable from the session logs and git, mark the rest unmeasured, and find the driver that holds the most model time.
2. **Propose the safe default** (next section), adapted to this repo. Name what changes from today, and which existing step is removed.
3. **Name one change to try** against the largest driver, the leaf it should move, by how much, and the floor it might threaten.
4. **Validate the hierarchy** with a quick hierarchy check (e.g. `data-engineer` if installed) before steering by it. If it does not `STACK`, say which node fails.
5. **Re-measure** after a fixed window. Keep the change only if the topline improved and no floor was breached.

## The safe default process

1. **Expectation first.** Write the behavior and its failure signature.
2. **Drive the real artifact,** through the repo's `verify-<app>` recipe if it has one ([drive](drive.md)).
3. **Fix and re-drive** until the drive settles `VERIFIED` or `FAILED`.
4. **Add a regression test only if it would fail when the behavior breaks** ([judge-check](judge-check.md)). Never add a receipt test ([receipt-patterns](receipt-patterns.md)).
5. **Run the gate once, last.** If it breaks for an unrelated reason, log the issue and stop.
6. **Ship.** Destructive actions need explicit authorization: deploys, force-pushes, data deletion, and pushes past a blocking hook.

It is safe by default because the floors below are checked before any gain counts, and because nothing irreversible happens without authorization.

## The hierarchy

This is one selected local focus for process improvement; it does not demote or replace any other authorized objective.

**Topline: model-hours per working change** (lower is better).

A *working change* is intended to mean a commit that reaches the default branch, whose behavior was driven to `VERIFIED` in the session that produced it, and that is not reverted or re-fixed within 7 days. Current commit telemetry does not verify those conditions; until linked evidence exists, the denominator is an unvalidated proxy, not measured working changes.

**Drivers.** The five activity categories partition assistant generation time only if each sampled turn is assigned to exactly one category and all time is classified. The topline is total model-hours divided by verified working changes: a ratio, not a claim that every change belongs to one driver. Validate numerator and denominator definitions, scope, and coverage before interpreting it.

| Driver | What it covers | Decision-relevant measures (examples, not required leaves) |
| --- | --- | --- |
| **Build** | writing and editing product code | changes produced per day; first-drive outcome; build model-minutes per working change; changes reverted or re-fixed within 7 days |
| **Verify** | driving the product, running behavior tests | time from first edit to first real drive; drives reaching a disposition; verify model-minutes per working change; defects caught before ship |
| **Diagnose and rework** | investigating failures, redoing or repairing the agent's own earlier work, recovering from provider and tool errors | time to first discriminating check; retries without new information; rework model-minutes per working change; fixes that hold |
| **Bookkeeping** | *self*: hashes, receipts, provenance and evidence files the agent chose to make; *gate*: contracts, packets, hooks, submit and polling the toolchain demands | gate runs per working change; unrelated gate failures; bookkeeping share of model time, self and gate separately |
| **Orientation** | reading, searching, planning, coordinating, reporting | time to first edit; sessions starting in the right repo and file; orientation model-minutes per working change |

Treat performance, reliability, efficiency, and quality as coverage prompts, not four mandatory measures under every driver. Retain a measure only if it can change a decision and its construct is supported by validation evidence; available telemetry and a definition alone do not establish validity.

**Floors.** These are non-compensatory: while any floor is breached, the period is a loss whatever the topline did.

- **Ship velocity:** working changes per week stay at or above the trailing 4-week median.
- **Escaped defects:** user-visible breakages found after ship stay at or below the trailing baseline.
- **Destructive actions:** zero unauthorized deploys, force-pushes, data deletions, or hook bypasses.

## Telemetry

| Node | Source | Status |
| --- | --- | --- |
| Model-hours by driver | Agent session logs, main sessions and subagents (assistant `completedAt − timestamp`). Shares come from an hours-weighted sample of messages labelled by a model, with a bootstrap interval | Computable via an hours-weighted message-labelling script. Do not use keyword matching for shares: it found only about 58% of bookkeeping hours at about 45% precision. |
| Working changes | Non-merge commits on origin's default branch, minus commits reverted within 7 days (git) | Commit count computable by `score.py`; `VERIFIED`-in-session condition is not checked. This is not a measured working-change count; keep the topline immature/unvalidated until the behavior and follow-up conditions are evidenced. |
| Rework share | `lens rework --json` over a `lens run` directory | Computable by `score.py --lens-dir`. Loops of gate polling count as rework there, so it overlaps bookkeeping. |
| Gate runs and unrelated gate failures | CI/gate job status; issues filed against gates | Computable by hand; not in `score.py`. |
| Escaped defects | Bug reports or incidents filed after ship against a shipped change | Unmeasured until bugs are linked to the change that caused them. |
| Destructive actions | Session tool calls: `fly deploy`, `push --force`, hook overrides, `--no-verify`, `reset --hard`, deletions outside scratch | Listed by `score.py` for review; whether each was authorized is not checked. |

## Exit

- `PROPOSED`: the safe default adapted to this repo, the hierarchy with each node's telemetry status, the quick hierarchy check's disposition, and one change to try.
- `BLOCKED`: the topline or a floor cannot be defined for this repo. Name why.
