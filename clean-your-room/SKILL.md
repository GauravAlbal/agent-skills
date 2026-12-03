---
name: clean-your-room
description: >
  Use this skill when a new frontier model drops, an agent keeps repeating
  annoying habits or false refusals, or your CLAUDE.md, AGENTS.md, rules, and
  installed skills have accumulated cruft. Audits instruction conflicts, stale
  references, outdated model guardrails, skill overlap/shadowing, and local
  session-log friction (read-only by default) and returns a ranked Room Report
  with exact DELETE, MERGE, RELAX, or FIX actions.
metadata:
  author: Gaurav Albal
  version: "1.0.0"
---

# Clean Your Room

Bitter-lesson hygiene for your coding-agent setup: every stronger model turns yesterday's guardrails into today's straightjackets.

## Moment

A new model just shipped, your agent keeps hitting false refusals or repeating mistakes you already corrected, or your `CLAUDE.md`, `AGENTS.md`, rules, and installed skills have grown messy across repos.

## Proposition

Which instructions, rules, and installed skills in this workspace and user config are contradicting each other, shadowing each other, referencing dead paths, causing recurring friction in real session logs, or imposing outdated workarounds that should be deleted?

## Minimum evidence

- **Pass 1 (Instructions & rules):** project and user instruction files (`CLAUDE.md`, `AGENTS.md`, `.cursorrules`, `.claude/rules/`, `.cursor/rules/`, global `~/.claude/CLAUDE.md`, `~/.agents/`, `~/.gemini/GEMINI.md`).
- **Pass 2 (Installed skills):** project-level and user-level skill directories (`.claude/skills/`, `~/.claude/skills/`, `.agents/skills/`, `~/.agents/skills/`, `.cursor/skills/`, `~/.gemini/skills/`, and any other harness skill dir) — names, symlinks, descriptions, sizes, and diffs before calling same-named files unintended shadowing.
- **Pass 3 (Local session logs, read-only):** recent substantial human sessions if readable (e.g., `~/.claude/projects/`, `~/.codex/sessions/`, `~/.gemini/`, or your harness's local session logs) — skip tiny subagent logs and sample real multi-turn sessions for operator pushbacks, false refusals, retry/polling loops, and zero-use skills. If logs are absent or unreadable, state `logs: unavailable` explicitly.

## Decision contract

```yaml
skill: clean-your-room
mode: read-only by default (never edit, delete, or unlink files during the audit)
requires: [instruction_files, skill_inventory, session_logs_or_unavailable_note]
decision:
  - when: neither instruction files nor skill directories could be inspected
    then: UNKNOWN
  - when: direct rule contradictions, cross-harness drift, unintended skill shadowing, or recurring log-evidenced friction trace to active instructions
    then: CONFLICTS_FOUND
  - when: no hard contradictions or active friction, but stale references, dead/overlapping skills, or outdated model guardrails are wasting context
    then: NEEDS_PRUNING
  - when: inspected instructions, skills, and available logs show no contradictions, shadowing, stale refs, or friction clusters
    then: CLEAN
finding_kinds: [CONTRADICTION, SHADOWING, LOG_FRICTION, STALE_REF, DEAD_WEIGHT, OUTDATED_GUARDRAIL]
actions: [DELETE, MERGE, RELAX, FIX, KEEP]
non_claims:
  - does not auto-edit files, delete skills, or clean disk/build caches without explicit approval
  - does not prove a rule works merely because no recent log complaint appeared
stop: emit one Room Report (disposition, ranked evidence-backed findings with exact file:line or log quotes, and exact next actions), then stop
```

## Procedure

Run all three passes read-only before recommending any edit:

1. **Pass 1 — Instruction conflicts, stale refs & outdated guardrails.**
   - Read active repo and user instruction files across harnesses (`CLAUDE.md`, `AGENTS.md`, `.cursorrules`, `GEMINI.md`, rules dirs).
   - Flag direct **contradictions** or silent cross-harness drift (e.g., `"ask before editing"` vs `"fix proactively"`, global rules present in one harness and missing in another), **stale references** (paths, scripts, CLI flags, or skills that no longer exist — verify on disk, never guess), **duplicates** repeated across sections or files, and **outdated guardrails** (hardcoded old model slugs, micromanagement checklists or formatting rituals that modern frontier models handle natively).
2. **Pass 2 — Skill overlap, shadowing & dead weight.**
   - Inventory all discovered project-level and user-level skill directories.
   - Flag **broken symlinks**, unintended **shadowing** (inspect diffs first so you do not mistake intentional per-harness builds for accidental drift), **overlapping triggers** (multiple skills competing for the same moment), and **bloated / dead-weight vendor packs** burning startup description budget.
3. **Pass 3 — Session-log friction mining (read-only).**
   - Sample recent **substantial human sessions** (filter out tiny subagent/smoke logs so you inspect real operator turns without dumping megabytes).
   - Extract the top recurring **operator pushbacks** (*"stop doing X"*, *"I didn't ask for that"*, *"don't..."*), **false refusals/blocks**, **polling or blind retry loops**, and **installed skills with 0 invocations** across the sampled window.
   - Trace each friction cluster back to the exact offending instruction, skill, or missing boundary (`file:line`). If logs are inaccessible, record `logs: unavailable` and do not invent friction.
4. **Rank by real leverage & bias toward deletion.**
   - Order findings by operational pain saved: active `CONTRADICTION` / `LOG_FRICTION` / `SHADOWING` first, then `STALE_REF`, `OUTDATED_GUARDRAIL`, and `DEAD_WEIGHT`.
   - Prefer `DELETE` or `RELAX` over adding new rules. Never pad the list with style nits or speculative improvements.

## Exit

Emit one scannable **Room Report** (omit empty sections):

- **Verdict:** `CONFLICTS_FOUND` | `NEEDS_PRUNING` | `CLEAN` | `UNKNOWN` — plus 1-line scope summary (files checked, skill roots checked, session log window or `logs: unavailable`).
- **Ranked findings (top 3–8 real hits, evidence-backed):**
  - `[KIND] -> ACTION` · exact `file:line` (or skill paths / verbatim log quote) · 1-sentence why it hurts · exact 1-line diff, unlink/move command, or deletion test.
- **Bitter-lesson cut candidates:** 1–3 rules or skills that look like legacy workarounds for older models — with the cheapest test (*delete/disable for 5 sessions and watch whether the failure actually recurs*).
- **Next step:** Wait for explicit approval before applying any edit or removal.

## Gotchas

- **Never solve instruction bloat by adding more instructions.** The default fix for a conflicting or noisy rule is `DELETE` or `RELAX`, not a new exception clause.
- **Verify stale paths and shadowing diffs on disk.** Never flag a file as `STALE_REF` without confirming it is missing, and inspect diffs before calling two same-named skills across different harnesses accidental `SHADOWING` (some vendors ship harness-specific builds).
- **Don't confuse intentional overrides with contradictions.** A repo-local rule narrowing a global default is fine if explicit; silent collision or missing mirror across global harness files is a `CONTRADICTION`.
- **Keep Pass 3 bounded and honest.** Filter to real multi-turn human sessions — never fabricate log statistics or claim "0 uses" outside the exact sampled window.
- **Stay read-only.** Even when a broken symlink or dead rule looks obvious, list the exact command/diff and let the user approve execution.

## Why this shape

Every coding-agent ecosystem accumulates rules faster than it deletes them, and every new model generation makes older guardrails actively harmful. A read-only, log-grounded audit with typed findings and deletion-first actions gives engineers a fast, repeatable garbage collector for their agent setup without risking silent config edits.
