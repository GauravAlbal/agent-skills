---
name: clean-your-room
description: >
  Audits instruction conflicts, nested CLAUDE.md/AGENTS.md sprawl, bloated
  auto-loaded memory stores (MEMORY.md, Codex memories, Antigravity knowledge),
  stale permission/allow-list rules, skill shadowing, and session-log friction
  read-only, returning a ranked Room Report with DELETE, MERGE, RELAX, or FIX
  actions. Use when a new frontier model drops, startup context feels heavy, an
  agent keeps repeating habits or false refusals, or Claude Code, Codex,
  Antigravity (agy), and Cursor configs have accumulated cruft.
metadata:
  author: Gaurav Albal
  version: "1.1.0"
---

# Clean Your Room

Bitter-lesson hygiene for your coding-agent setup: every stronger model turns yesterday's guardrails into today's straightjackets, and silent memory + allow-list accumulation taxes every session before turn 1.

## Moment

A new model just shipped, startup context or token burn feels bloated, your agent keeps hitting false refusals or repeating mistakes you already corrected, or your `CLAUDE.md` / `AGENTS.md` / `GEMINI.md` files, memory notes, allow-lists, and installed skills have grown messy across repos.

## Proposition

Which instructions, nested instruction files, auto-loaded memory stores, permission/allow-list rules, and installed skills across this workspace and user config are contradicting each other, burning startup tokens, shadowing each other, referencing dead paths, causing recurring friction in real session logs, or imposing outdated workarounds that should be deleted or collapsed?

## Minimum evidence

- **Pass 1 (Instructions & nested sprawl):** root, user, and nested instruction files — `CLAUDE.md`, `AGENTS.md`, `AGENTS.override.md`, `.cursorrules`, `.claude/rules/`, `.cursor/rules/*.mdc` (flag `alwaysApply: true`), `.agents/rules/`, `.gemini/rules/`, `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.gemini/GEMINI.md`, and `~/.gemini/config/plugins/*/rules/`. Count nested copies across subdirs and estimate always-loaded startup tokens (`~bytes / 4`).
- **Pass 2 (Memory stores & auto-loaded indexes):**
  - **Claude Code:** `~/.claude/projects/*/memory/MEMORY.md` (loaded on every session start) and `~/.claude/projects/*/memory/*.md`.
  - **Codex:** `~/.codex/memories/MEMORY.md`, `memory_summary.md`, `raw_memories.md`, and `rollout_summaries/`.
  - **Antigravity (`agy`):** `~/.gemini/GEMINI.md` memory blocks and `~/.gemini/antigravity/knowledge/`.
  - Measure total note count, total bytes/tokens, and always-loaded index size; inspect for stale, duplicated, or contradicting notes.
- **Pass 3 (Allow-lists, settings, hooks & installed skills):**
  - **Permissions / settings / hooks / MCPs:** Claude Code `~/.claude/settings{.local}.json` and repo `.claude/settings{.local}.json` (`permissions.allow`/`deny`/`ask`, hooks, MCPs); Codex `~/.codex/rules/*.rules`, `~/.codex/config.toml` (including dead `[projects."..."]` trust entries), `~/.codex/hooks.json`, repo `.codex/config.toml`; Antigravity `~/.gemini/settings.json`, `~/.gemini/antigravity-cli/` (approved command prefixes, `mcp_config.json`, hooks).
  - **Installed skills:** project and user skill dirs (`.claude/skills/`, `~/.claude/skills/`, `.agents/skills/`, `~/.agents/skills/`, `.codex/skills/`, `~/.codex/skills/`, `.cursor/skills/`, `~/.gemini/skills/`) — names, symlinks, descriptions, sizes, and diffs before calling same-named files unintended shadowing.
- **Pass 4 (Local session logs, read-only):** recent substantial human sessions if readable (`~/.claude/projects/`, `~/.codex/sessions/`, `~/.gemini/antigravity-cli/brain/`, or your harness's session logs) — skip tiny subagent logs and sample real multi-turn sessions for operator pushbacks, false refusals, retry/polling loops, and zero-use skills. If logs are absent or unreadable, state `logs: unavailable` explicitly.

## Decision contract

```yaml
skill: clean-your-room
mode: read-only by default (never edit, delete, or unlink files during the audit)
requires: [instruction_files, memory_inventory, settings_and_skill_inventory, session_logs_or_unavailable_note]
decision:
  - when: none of instruction files, memory stores, settings, or skill directories could be inspected
    then: UNKNOWN
  - when: direct rule or memory contradictions, cross-harness drift, unintended skill shadowing, dangerous/broken allow-rules, or recurring log-evidenced friction trace to active config
    then: CONFLICTS_FOUND
  - when: no hard contradictions or active friction, but bloated memory indexes, nested instruction sprawl, stale allow-rules, dead/overlapping skills, stale refs, or outdated model guardrails are wasting startup context
    then: NEEDS_PRUNING
  - when: inspected instructions, memory stores, allow-lists, skills, and available logs show no contradictions, bloat, shadowing, stale refs, or friction clusters
    then: CLEAN
finding_kinds: [CONTRADICTION, MEMORY_BLOAT, ALLOWLIST_CRUFT, SHADOWING, LOG_FRICTION, STALE_REF, DEAD_WEIGHT, OUTDATED_GUARDRAIL]
actions: [DELETE, COLLAPSE, MERGE, RELAX, FIX, KEEP]
non_claims:
  - does not auto-edit files, prune memory notes, rewrite settings, delete skills, or clean disk/build caches without explicit approval
  - does not prove a rule or memory note works merely because no recent log complaint appeared
stop: emit one Room Report (disposition, startup-budget inventory, ranked evidence-backed findings with exact file:line or log quotes, and exact next actions), then stop
```

## Procedure

Run all four passes read-only before recommending any edit:

1. **Pass 1 — Instruction conflicts, nested sprawl & outdated guardrails.**
   - Read active repo and user instruction files across harnesses (`CLAUDE.md`, `AGENTS.md`, `AGENTS.override.md`, `.cursorrules`, `GEMINI.md`, plugin/workspace rules dirs) and scan the workspace/repos for nested `**/CLAUDE.md` and `**/AGENTS.md` sprawl.
   - Flag direct **contradictions** or silent cross-harness drift (e.g., `"ask before editing"` vs `"fix proactively"`, global rules present in one harness and missing in another), **stale references** (paths, scripts, CLI flags, or skills that no longer exist — verify on disk, never guess), **duplicates** repeated across nested files or sections, and **outdated guardrails** (hardcoded old model slugs, micromanagement checklists or formatting rituals that modern frontier models handle natively).
2. **Pass 2 — Memory stores & auto-loaded startup bloat.**
   - Inventory auto-loaded memory indexes and note folders across Claude Code (`~/.claude/projects/*/memory/`), Codex (`~/.codex/memories/`), and Antigravity (`~/.gemini/GEMINI.md` memory blocks + `~/.gemini/antigravity/knowledge/`).
   - Report note count and estimated token load (`~bytes / 4`) for both the auto-loaded index (`MEMORY.md` / `GEMINI.md`) and full note store. Flag oversized auto-loaded indexes (`>1,000` tokens), notes referencing deleted repos/branches/bugs, notes contradicting each other or active `CLAUDE.md`/`AGENTS.md` rules, and redundant clusters that can **COLLAPSE** down to a tight canonical set.
3. **Pass 3 — Permission / allow-list cruft, hooks & installed skills.**
   - Audit accumulated allow/deny rules and trust tables in Claude Code (`settings{.local}.json`), Codex (`~/.codex/rules/*.rules`, `config.toml` `[projects."..."]`), and Antigravity (`~/.gemini/settings.json`, `~/.gemini/antigravity-cli/`): flag one-off pinned commands with literal paths/IDs/args, redundant rules subsumed by broader prefixes, dead repo/worktree paths, overly broad wildcard allows, stale hooks, and unused MCP servers burning tool-schema context.
   - Inventory all discovered project-level and user-level skill directories: flag **broken symlinks**, unintended **shadowing** (inspect diffs first so you do not mistake intentional per-harness builds for accidental drift), **overlapping triggers**, and **bloated / dead-weight vendor packs** burning startup description budget.
4. **Pass 4 — Session-log friction mining (read-only).**
   - Sample recent **substantial human sessions** (filter out tiny subagent/smoke logs so you inspect real operator turns without dumping megabytes).
   - Extract the top recurring **operator pushbacks** (*"stop doing X"*, *"I didn't ask for that"*, *"don't..."*), **false refusals/blocks**, **polling or blind retry loops**, and **installed skills with 0 invocations** across the sampled window.
   - Trace each friction cluster back to the exact offending instruction, memory note, hook, or skill (`file:line`). If logs are inaccessible, record `logs: unavailable` and do not invent friction.
5. **Rank by real leverage & bias toward deletion.**
   - Order findings by operational pain and startup context saved: active `CONTRADICTION` / `LOG_FRICTION` / `MEMORY_BLOAT` / `SHADOWING` first, then `ALLOWLIST_CRUFT`, `STALE_REF`, `OUTDATED_GUARDRAIL`, and `DEAD_WEIGHT`.
   - Prefer `DELETE`, `COLLAPSE`, or `RELAX` over adding new rules. Never pad the list with style nits or speculative improvements.

## Exit

Emit one scannable **Room Report** (omit empty sections):

- **Verdict:** `CONFLICTS_FOUND` | `NEEDS_PRUNING` | `CLEAN` | `UNKNOWN` — plus 1-line **Startup Budget & Inventory** (always-loaded startup `~tokens`, instruction files including nested `CLAUDE.md`/`AGENTS.md` count, memory notes + `MEMORY.md` `~tokens`, allow-list rule count, skill roots/count, and session log window or `logs: unavailable`).
- **Ranked findings (top 3–8 real hits, evidence-backed):**
  - `[KIND] -> ACTION` · exact `file:line` (or memory/settings/skill paths / verbatim log quote) · 1-sentence why it hurts (with token or rule count) · exact 1-line diff, collapse plan, unlink/move command, or deletion test.
- **Bitter-lesson cut candidates:** 1–3 rules, memory notes, or skills that look like legacy workarounds for older models — with the cheapest test (*delete/disable for 5 sessions and watch whether the failure actually recurs*).
- **Next step:** Wait for explicit approval before applying any edit, collapse, or removal.

## Gotchas

- **Never solve instruction or memory bloat by adding more instructions.** The default fix for a conflicting, noisy, or stale rule/note is `DELETE`, `COLLAPSE`, or `RELAX`, not a new exception clause.
- **Measure startup token load before claiming bloat.** Report concrete counts (files, notes, allow-rules, `~bytes / 4` tokens) rather than vague "feels long" judgments, and distinguish always-loaded indexes (`MEMORY.md`, `CLAUDE.md`, `GEMINI.md`, `alwaysApply` rules) from on-demand files.
- **Verify stale paths and shadowing diffs on disk.** Never flag a path, allow-rule target, or memory note as `STALE_REF` without confirming it is missing, and inspect diffs before calling two same-named skills across different harnesses accidental `SHADOWING`.
- **Don't confuse intentional overrides with contradictions.** A repo-local rule narrowing a global default is fine if explicit; silent collision, nested copy-paste drift, or missing mirror across global harness files is a `CONTRADICTION`.
- **Keep Pass 4 bounded and honest.** Filter to real multi-turn human sessions, count actual tool-use `SKILL.md` reads or `/skill` user invocations (never raw substring matches that hit the startup `<skills>` catalog), and never fabricate log statistics or claim "0 uses" outside the exact sampled window.
- **Stay read-only.** Even when a broken symlink, 300 stale allow-rules, or 100 dead memory notes look obvious, list the exact command/diff and let the user approve execution.

## Why this shape

Every coding-agent ecosystem accumulates instructions, auto-saved memory notes, one-off allow-rules, and nested `CLAUDE.md`/`AGENTS.md` files faster than engineers delete them — silently taxing startup context and creating contradictions across Claude Code, Codex, Antigravity, and Cursor. A read-only, token-quantified, log-grounded audit with deletion-first actions gives engineers a fast, repeatable garbage collector for their entire agent setup without risking silent config edits.
