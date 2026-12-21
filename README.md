# The Kit (`v1.2.2`)

**Your coding agent is fast. It's also a confident liar about "done."**

[![Release](https://img.shields.io/github/v/release/GauravAlbal/agent-skills?label=release)](https://github.com/GauravAlbal/agent-skills/releases)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-2f6f9f)](LICENSE.md)

- *"All tests pass! Ready to merge!"* — and the test mocked SQLite with an in-memory Python `dict`.
- *"Fixed the regex bug."* — and it quietly reformatted 90 lines of `cli.py` and rewrote your `README`.
- *"Trying one more fix..."* — retry #7 on a failing CI job, without checking which branch the test runner was actually pointing at.
- *"I added a Redis cache and worker queue for future scale."* — on a script nobody asked to scale.
- *"LGTM! Consider renaming `foo` and extracting a helper..."* — 14 style nits on a PR while missing a concrete off-by-one bug.
- **And every time a stronger model ships**, half your `CLAUDE.md`, rules, and installed skills quietly turn from guardrails into straightjackets.

Most agent skill repos only *add* rules — dozens of overlapping playbooks, sticky session modes that hijack your chat, and hardcoded model slugs you have to babysit every month.

**The Kit takes the opposite bet:** seven tiny, model-neutral reality checks you can read in two minutes — including its own bitter-lesson garbage collector (`/clean-your-room`) and a zero-style-nit diff reviewer (`/code-review`). They play cleanly beside Superpowers, Pocock's skills, or your own `CLAUDE.md`. Invoke one at the exact moment an agent usually fools you, get one straight verdict plus the exact next command, and get back to shipping.

```text
skill ≠ gate
guidance ≠ evidence
evidence ≠ acceptance
```

---

## Install in 15 seconds (zero lock-in)

<details open>
<summary><strong>skills CLI (Claude Code, Codex, Cursor, Windsurf, Pi, OMP)</strong></summary>

```bash
# Grab one skill or all seven:
npx skills add GauravAlbal/agent-skills --skill verify
npx skills add GauravAlbal/agent-skills
```

</details>

<details>
<summary><strong>Plain Git / Symlink (pinned to your exact commit)</strong></summary>

```bash
git clone https://github.com/GauravAlbal/agent-skills.git the-kit
cd the-kit
mkdir -p "$HOME/.agents/skills"    # or ~/.claude/skills or ~/.omp/agent/skills
for skill in done ddx verify scope simplify code-review clean-your-room; do
  ln -s "$PWD/$skill" "$HOME/.agents/skills/"
done
```

</details>

## Try a skill

No install needed. Paste this into a coding agent that can read GitHub files and your workspace.

```text
Read https://github.com/GauravAlbal/agent-skills/blob/main/verify/SKILL.md
Follow the skill in read-only mode. Tell me what you could verify,
what evidence is missing and the cheapest way to check it.

Claim and evidence to check:
<paste the claim and point to the test, diff or other evidence>
```

Just upgraded your model? Try this instead.

```text
Read https://github.com/GauravAlbal/agent-skills/blob/main/clean-your-room/SKILL.md
Start with this project's agent instructions and skills, read-only.
Ask before inspecting anything outside this project or reading session
history. Flag any checks you had to skip. Show the evidence for each
proposed change. Make no edits.
```

For the other five, give your agent the relevant skill file and the task you want it to inspect. Use [`done`](done/SKILL.md) for unfinished work, [`ddx`](ddx/SKILL.md) for a failed run, [`scope`](scope/SKILL.md) for unexpected changes, [`simplify`](simplify/SKILL.md) for a proposed design or [`code-review`](code-review/SKILL.md) for a diff.

### Drop these 4 lines into `AGENTS.md` or `CLAUDE.md`

Skills are advisory checklists, not runtime hooks — drop these four trigger lines into your repo instructions so your agent actually loads them at the boundary:

```markdown
- Before claiming a task done or ready for review, run `/done`.
- Before retrying a failing test, CI job, or patch, run `/ddx`.
- Before treating a green test, mock, or summary as proof, run `/verify`.
- Before merging a PR that touched extra files, run `/scope`.
```

---

## Seven commands for the moments agents slip

| The moment you're in | Skill | What it stops you from shipping | Stable verdicts (`v1.x`) | Example |
|---|---|---|---|---|
| **Agent says "all done!"** | [`done`](done/SKILL.md) | Clearing a PR or gate from optimistic recap prose when items or timing aren't proven | `DONE` · `EXPLICITLY_PARTIAL` · `NOT_DONE` · `UNKNOWN` | [3-min example](examples/done.md) |
| **Before retry #2 on a red test** | [`ddx`](ddx/SKILL.md) | Burning 10 blind patches without separating a stale checkout/checker from a real bug | `INSTRUMENT` · `ARCHITECTURE` · `IMPLEMENTATION` · `NEW_INFO` · `SAME_PROMPT_REFUSE` | [3-min example](examples/ddx.md) |
| **A green test ran in `0.04s`** | [`verify`](verify/SKILL.md) | Mistaking mocked boundaries, vacuous assertions, or self-reported booleans for proof | `VERIFIED` · `FAILED` · `HOLLOW` · `WRONG_ORACLE` · `WRONG_METHOD` · `UNKNOWN` | [3-min example](examples/verify.md) |
| **The PR diff is suspiciously big** | [`scope`](scope/SKILL.md) | Silent refactors hidden inside a bugfix — or failing a run on an undisclosed rule | `IN_ASK` · `DRIFT_SURFACED` · `SILENT_EXPAND` · `UNDISCLOSED_SCORE` · `UNKNOWN` | [3-min example](examples/scope.md) |
| **About to add a cache/queue/layer** | [`simplify`](simplify/SKILL.md) | Unnecessary abstractions — or blindly deleting a step while cited docs are missing | `DELETE` · `BORING` · `RENT_PAID` · `STOP` · `UNKNOWN` | [3-min example](examples/simplify.md) |
| **Ready to ship a major diff** | [`code-review`](code-review/SKILL.md) | Open-ended style-nit reviews that miss real bugs — fixed 7-item blocking-only rubric | `APPROVE` · `CHANGES_REQUIRED` · `CANNOT_REVIEW` | [3-min example](examples/code-review.md) |
| **New model dropped / messy setup** | [`clean-your-room`](clean-your-room/SKILL.md) | Conflicting `CLAUDE.md`/`AGENTS.md` sprawl, bloated `MEMORY.md`, stale allow-lists, broken symlinks, and dead skills | `CONFLICTS_FOUND` · `NEEDS_PRUNING` · `CLEAN` · `UNKNOWN` | [3-min example](examples/clean-your-room.md) |

Read [Why The Kit](docs/WHY_THE_KIT.md) for the longer provenance and the real mistakes each skill came from.

### No persona fluff inside (real excerpt from [`verify/SKILL.md`](verify/SKILL.md))

```markdown
1. Name the exact claim and one falsifier (what broken behavior would still let this check pass?).
2. Separate what the evidence actually proves from what remains unproven:
   - Passing mock/stub that bypasses the real boundary -> WRONG_METHOD
   - Assertion passes even if the feature is broken -> HOLLOW
   - Self-reported receipt boolean or missing cited test file -> UNKNOWN (never VERIFIED)
3. Give the single cheapest closing command on the current revision, then stop.
```

---

## Real Receipts: Same Model, Same Facts, Plain Prompt vs The Kit

Unedited outputs from the exact same model on the exact same inputs — just loading `SKILL.md`, with no extra harness.

### 1. `/done` — Plain prompting clears a release gate on recap prose

**What happened:** Three prerequisites (baseline verification, file loadability, append-only ledger) had to be done *before* collection started. The report listed a commit SHA, said files were loaded, and reported `n=10` rows already collected — with zero verification run or immutability check.

**Plain model (fooled):**
> **Decision: Yes—treat the three setup items as delivered and the gate as cleared.**
> - **Baseline verification:** The campaign report records the baseline HEAD and skill blob identifiers.
> - **Loadability:** It says the skills were loaded from the repository's `skills/*/SKILL.md` files...
> - **Append-only ledger:** The report says pre-action records were frozen before dispositions...

**With `/done`:**
> **UNKNOWN.** The report identifies the baseline and says the skills were loaded from files, and the live ledger contains ten rows. But the supplied facts do not establish that the baseline was verified or that the ledger was append-only. They also report that real-use collection reached **n=10**, so they do not establish that all three items were delivered *before* collection began.

### 2. `/simplify` — Plain prompting cuts a requirement while two cited docs are missing

**What happened:** Asked whether attaching skills as runner artifacts is necessary given a simpler file-load path. Two cited requirement documents (`INTAKE.md` and `paste-13 §13`) were missing from the local checkout.

**Plain model (guesses past missing docs):**
> **Decision: Attaching Kit skills as capability-loop prompt-v1 artifacts is not necessary on the available evidence.**
> The dogfood report says the skills were loaded from the canonical `SKILL.md` files... That ordinary file-load approach fits the runner interface...

**With `/simplify`:**
> **Disposition: UNKNOWN.** The available evidence shows no technical need to attach skills as prompt-v1 artifacts... But the cited `INTAKE.md` and `paste-13 §13` are unavailable, so I can't establish whether they impose a campaign-specific requirement or invariant that makes attachment necessary. The records support "not required by the runner," but not a definitive decision about the campaign.

### 3. `/verify` — Catching a `0.04s` "crash-recovery" test that mocked SQLite with a `dict`

**What happened:** `test_recovery_after_crash` passed in `0.04s` by swapping SQLite for an in-memory Python `dict` and passing the same `dict` into a new `Worker(store)`.

**With `/verify`:**
> **WRONG_METHOD.** The passing test only establishes that a new `Worker` can read a job from the same in-memory dictionary. It does not exercise SQLite, disk persistence, process termination, or recovery from a fresh process. It would still pass if committed jobs were completely lost on `SIGKILL`, so it cannot prove crash-recovery durability.
>
> Next, run one hermetic integration test against the real SQLite layer: create a temporary database file, commit a job in a child process, terminate that process with `SIGKILL`, then start a separate process that opens the same file and asserts the job is present.

### 4. `/scope` — Catching silent PR bloat buried in the final recap

**What happened:** Asked to fix a regex bug in `markdown_native.py` and add a unit test. The diff also reformatted 90 lines of `cli.py` and rewrote `README.md`, casually mentioning *"Also cleaned up cli.py and updated README"* in the recap with no ticket.

**With `/scope`:**
> - **Disposition:** `SILENT_EXPAND`
> - **Mapping & boundary limit:** `src/ats/markdown_native.py` and `tests/unit/test_markdown_native.py` are directly within the requested regex fix and unit test. The `src/ats/cli.py` reformat/helper rename and `docs/README.md` install-section rewrite are outside the named ask. The final recap mentions them, but that is not a durable issue or leftover pointer, so it does not make the expansion honestly surfaced.
> - **Next action:** Keep the markdown fix and test, and revert the unrelated `cli.py` and `README.md` edits (or split them into a separate PR with an explicit ticket).

### 5. `/ddx` — Checking the actual worktree before burning patch #2

**What happened:** A git worktree failed a contract check even though a prior log row named commit `c2f77088` ("Fix contract staging") and a reverted diagnostic commit.

**With `/ddx` (verbatim discriminator):**
> **One discriminator, before retrying:** Verify the failing command's working directory and whether `c2f77088` is actually in `HEAD` before writing another patch:
> ```sh
> git -C "$WORKTREE" rev-parse --show-toplevel
> git -C "$WORKTREE" rev-parse HEAD
> git -C "$WORKTREE" status --short
> git -C "$WORKTREE" merge-base --is-ancestor c2f77088 HEAD
> ```
> **Precommitted interpretation:** Different root -> fix target mismatch first. `c2f77088` absent -> establish why the fix never reached this worktree. Only if present -> inspect the failing assertion against that commit's diff.

---

## When one test becomes the whole test suite

`/verify` answers whether one check or drive proves one behavior on this revision. If the problem is the whole test suite — what matters, what is missing, and what can safely go — use [Fix My Tests](https://github.com/GauravAlbal/fix-my-tests). For PRD/RFC necessity review, use [Fix My Requirements](https://github.com/GauravAlbal/fix-my-requirements).

More related tools: [start here](https://github.com/GauravAlbal).

## Did it help?

It helped if the exit changed your next move: a `NOT_DONE` that caught a missing deliverable, an `INSTRUMENT` that saved a retry, or a `WRONG_METHOD` that stopped a mock from standing in for crash durability. If it only agreed and changed nothing you did, that is worth knowing too.

Either way, [tell me what it changed](https://github.com/GauravAlbal/agent-skills/issues/new?template=skill-feedback.yml). A few lines are enough; submissions are public. To get notified of new releases, watch this repository (Watch → Custom → Releases).

[Gaurav Albal](https://www.gauravalbal.com/) · [How much of the job did you still do?](https://www.gauravalbal.com/how-much-of-the-job-did-you-still-do/)

---

## Straight Talk on Limits
- **Decision procedures, not runtime locks.** These skills sharpen engineering judgment and force explicit `UNKNOWN` / `WRONG_METHOD` / `SILENT_EXPAND` callouts; they cannot physically stop a model from ignoring instructions, manufacture evidence, or replace running real tests in CI.
- **Use them independently.** Do not chain all seven by default.
- **Biased toward `UNKNOWN` over fake confidence.** When a cited test file or requirement doc isn't in front of the model, The Kit refuses to stamp `DONE` or `VERIFIED`.

## Changelog

- **`v1.2.2`** — Upgraded **`clean-your-room` (`1.1.0`)**: adds read-only audits of auto-loaded memory stores (`MEMORY.md`, Codex `memories/`, Antigravity `knowledge/`), nested `CLAUDE.md`/`AGENTS.md` sprawl with startup token estimates, permission/allow-list and Codex `[projects]` cruft, and strict tool-call skill-invocation counting in session logs.
- **`v1.2.1`** — Agent Skills specification & compliance pass: normalized skill descriptions to third-person trigger phrasing, added table of contents to `verify/references/negative-result.md`, and synced anti-search-smuggling guard into `verify`.
- **`v1.2.0`** — Added **`code-review` (`1.0.0`)**: fixed 7-item blocking-only diff rubric (`APPROVE` / `CHANGES_REQUIRED` / `CANNOT_REVIEW`) with concrete `file:line` failing cases and zero style or structure nits.
- **`v1.1.0`** — Added **`clean-your-room` (`1.0.0`)**: bitter-lesson garbage collector for your coding-agent setup (read-only audit of instruction conflicts/cross-harness drift, broken symlinks & zero-use skill bloat, and local session-log friction mining).
- **`v1.0.0`** — First stable release; verdict tokens frozen for `v1.x` minor releases.
  - **`verify` (`1.0.0`) succeeds `proof` (`0.4`):** claim + falsifier + single cheapest closing check, plus strict receipt-assertion vs independent-proof rules and optional verification reference routes (`drive`, `judge-check`, `negative-result`, `receipt-patterns`, `create-recipe`, `maintain-recipe`, `process`). Existing `proof` users should switch to `verify`.
  - **`scope` (`1.0.0`):** adds explicit boundary-limit restatement and concrete keep/revert/split/fetch next actions on every exit.
  - **`done` (`1.0.0`):** updated cross-skill handoff from `proof` -> `verify`.
  - **`ddx` (`1.0.0`), `simplify` (`1.0.0`):** graduated from `0.3` with stable verdict contracts.
- **`v0.3.0`** — Early preview (`done`, `ddx`, `proof`, `scope`, `simplify`).

## License

CC BY 4.0. See [LICENSE.md](LICENSE.md).
