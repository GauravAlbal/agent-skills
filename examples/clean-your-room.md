# Clean Your Room example: bitter-lesson audit across instructions, memory, allow-lists, and skills

## Moment

A developer finishes a quota reset and runs `/clean-your-room` across Claude Code, Codex, and Antigravity (`agy`). Startup context feels sluggish, agents keep obeying contradictory preferences, and months of auto-saved memories and one-off allow-rules have piled up.

## Room Report (read-only)

**Verdict:** `CONFLICTS_FOUND` — **Inventory:** ~11.8k always-loaded startup tokens · 21 `CLAUDE.md` / `AGENTS.md` files (18 nested) · 139 memory notes (~74k total tokens; `MEMORY.md` 5,500 tokens) · 328 allow-list rules · 5 skill roots (142 unique skills) · 30 substantial human sessions from the last 21 days (485 human turns).

1. **`[MEMORY_BLOAT / CONTRADICTION] -> COLLAPSE`** · `~/.claude/projects/*/memory/MEMORY.md` (~5,500 tokens loaded every turn) + 139 notes (~74k tokens)
   - Contains 19 pairs of contradicting notes (e.g., *"always run pytest via poetry"* vs *"use uv run pytest"*) and 80+ notes referencing deleted branches or archived repos.
   - **Action:** Collapse to ~15 active, non-contradicting notes and trim `MEMORY.md` to `<=600` tokens (saves ~4,900 startup tokens on every turn).
2. **`[ALLOWLIST_CRUFT] -> DELETE / MERGE`** · `~/.claude/settings.local.json` (328 `permissions.allow` entries) & `~/.codex/rules/default.rules` (41 prefix rules)
   - 264 entries are one-off literal shell commands with hardcoded temp paths or issue IDs; 18 point to deleted repos.
   - **Action:** Delete dead/one-off entries and replace repeated subcommands with narrow prefix rules (328 -> ~25 rules).
3. **`[CONTRADICTION / SPRAWL] -> MERGE / DELETE`** · 21 nested `CLAUDE.md` files + `~/.claude/CLAUDE.md` (14.5 KB) vs `~/.gemini/GEMINI.md` (138 B)
   - 14 nested `CLAUDE.md` files copy-paste stale root rules while contradicting global tool preferences; global rules present in Claude Code are missing in Antigravity (`agy`).
   - **Action:** Delete the 14 redundant nested copies and point global harness files to one canonical rule doc.
4. **`[STALE_REF] -> DELETE / FIX`** · Broken symlink `~/.agents/skills/old-probe` (target missing) and dead path `docs/old-playbook` cited in `~/.claude/CLAUDE.md:73`.
   - **Action:** `unlink ~/.agents/skills/old-probe` and delete the dead reference line.
5. **`[DEAD_WEIGHT] -> PRUNE`** · 42 single-vendor skills duplicated across 4 roots had `0` loads across 30 substantial sessions (485 human turns) while burning startup description tokens on every turn.
   - **Action:** Keep only the top-level router skill globally, or move vendor packs into project-local `.agents/skills/` only in repos that use them.
6. **`[KEEP — NOT SHADOWING]`** · `impeccable` exists in 4 harness roots with different byte counts; diff confirms intentional per-harness script paths (`.claude/` vs `.agents/`). Leave untouched.

### Bitter-lesson cut candidate
- Remove any hardcoded model-era micromanagement rules from global instructions and `MEMORY.md` for 5 sessions and watch whether the failure actually recurs on the current frontier model.
