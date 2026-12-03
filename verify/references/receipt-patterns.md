# Receipt patterns

Route for: you are about to write, or have found, code whose evidence is a hash, receipt, source text, or record of the work rather than the behavior. These rules apply on every route.

## No receipt machinery

Evidence is the command you ran and what it printed. Do not build machinery around it.

- **No identity bookkeeping.**
  - Do not compute or record hashes, digests, or checksums of files, sources, wheels, trees, or fixtures.
  - Do not create evidence-root directories, provenance, qualification, invocation, or manifest JSON, or preservation copies.
  - Do not bind evidence to an exact SHA.
  - Exceptions: the user asked for it, or the product's own release step requires it. Then use the existing tool, once.
- **No receipt tests.** Do not write tests whose assertions are hashes, digests, receipts, source text, file identity, or tool metadata. A test earns its place only if it fails when the behavior breaks.
- **Gates once, last.** Acceptance gates, contracts, packets, and release cuts record delivery; they do not show behavior. Run them once, after the behavior is settled. If one breaks for a reason unrelated to the change (registration, caches, disk, the gate's own bug), log an issue with the exact error, report the product state, and stop. Repair the gate tool only when the task is that tool.
- **Bookkeeping never upgrades a disposition.** A green gate does not turn `UNKNOWN` into `VERIFIED`. A smoke test that proves only refusal, identity, or hashes is not a usefulness check.
- **Self-check.** If your last few turns were about identity, provenance, receipts, or gate mechanics rather than the behavior, stop and drive the product.
- **No greener records.** Do not re-run, reword, or re-receipt to get a greener record.

## The patterns

These are real patterns from this operator's repositories. If you are about to write one, write the replacement instead. If you find one, delete it, and keep or add the behavior test it was standing in for.

| Pattern | What it looks like | Why it fails | Do this instead |
| --- | --- | --- | --- |
| **Frozen digest tripwire** | `assert ledger_identity() == "sha256:0be3…"`; `sha256sum doc` compared with a pinned value; `assert pin.sha == PIN_SHA` | Fails when a comment changes; passes when the behavior the file controls breaks | Delete it. Test the behavior the file governs (run the falsifier, drive the scene). Review edits in the diff. |
| **Source-text census** | `rglob("*.py")` plus `assert "ThreadPoolExecutor" not in text`; marker strings in `inspect.getsource(fn)`; CHANGELOG, Dockerfile, `fly.toml`, or `SKILL.md` checked with `toContain` | Tests spelling, not behavior. A rename breaks it; an equivalent bug passes it | Call the function, CLI, or endpoint and assert its effect. For import boundaries, run the linter once rather than writing a test. |
| **Receipt round-trip** | A test loads a committed `receipt.json` or evidence JSON and asserts its fields; `assert live == stored` against a dated JSON file; a test that skips unless an external archive volume is mounted | Pins yesterday's output; says nothing about the product today. A skip-when-absent test passes in every clean checkout | Recompute the metric from live inputs and assert the invariant or floor that matters, or delete it. |
| **Doc-figure corruption suite** | Dozens of (good, bad) markdown substring swaps, each expected to make a verifier exit 1 | Tests that prose matches prose | Keep the numbers in data and generate the prose; test the generator once. |
| **Tamper-table multiplication** | 10–20 near-identical cases flipping one byte of a manifest and expecting "digest drift" | Many copies of one check on a process artifact | If integrity is a product feature, write one real integrity test; otherwise write none. |
| **Evidence writers** | Scripts that write `*-verification.json`, `receipt.json`, `qualification.json`, or git notes binding a result to the HEAD SHA; `validator_digest = sha256("report.go")` | Builds a record of the work instead of doing it | Paste the command and its output into the report or PR. Identify tools by version string. |
| **Receipt spelunking** | Repeated `python -c "json.load(open('runs/…/acceptance_receipt.json'))…"` to dig out a verdict or field | Model time spent reading the gate instead of the product | Read the gate's own summary once. If it is unreadable, log an issue against the gate. |
| **Hashing a throwaway** | `shasum` of a `/tmp` build or gate output written into an approval or release note | The file is gone tomorrow. A rebuild changes every digest, and the note has to be "rebound" | Name the version or tag. Paste the gate's output. |
| **Hashing your own edits** | `gofmt -w *.go; shasum -a 256 *.go`; digests of a diff compared before and after | `git diff` and `git status` already say what changed | Use git. |
| **A pinned digest others copy** | A README or protocol gives a document's SHA-256 next to its commit | Every later review, packet and eval copies the digest forward | Cite the commit; it already fixes the bytes. |
| **Evidence-only commits** | Runs of commits that only "record", "index", "rebind" or "correct" evidence documents; one approval JSON committed per gate run | Commits about the work, not the work. Each correction is another record to keep current | One results document per study, updated when the result changes. |
| **Committing a gate's store** | The acceptance tool's `runs/` events, packets or receipts added to the product repository | Duplicates the tool's own store at thousands of lines per acceptance | Git-ignore the tool's state directory. |
| **Per-arm snapshot copies** | An eval commit with a provenance, manifest or digest file in every arm and replica | One such commit added 3,125 files and 1.7 million lines, 330,000 of them manifests and provenance copies | Commit the cases, the raw outputs needed to re-score, and the results. The commit identifies the inputs. |

## Not theater

These are product behaviors and get ordinary behavior tests; do not delete them:

- hashing that is the product's behavior: content addressing and cache keys, share-token hashing, backup or upload integrity;
- verifying a binary before running it, and verifying a release asset a user downloads;
- tamper detection on frozen eval goldens that the eval depends on;
- safety guards that refuse a destructive action, such as a deploy script refusing dirty or unpublished inputs. Their tests check the refusal; they are not receipts.
