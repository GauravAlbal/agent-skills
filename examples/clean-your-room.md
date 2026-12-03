# Clean Your Room example: bitter-lesson audit after installing multiple skill packs

## Moment

A developer has accumulated global and project instruction files across Claude Code, Codex, and Cursor, plus 140+ installed skills from several vendor packs. Agents keep repeating habits the developer already corrected in one harness.

## Room Report (read-only)

**Verdict:** `CONFLICTS_FOUND` — checked 3 instruction files (`CLAUDE.md`, global `CLAUDE.md`, global `GEMINI.md`), 5 skill roots (142 unique skills), and 30 substantial human sessions from the last 21 days (485 human turns).

1. **`[CONTRADICTION / DRIFT] -> FIX`** · `~/.claude/CLAUDE.md` (115 lines, 14.5 KB) vs `~/.gemini/GEMINI.md` (2 lines, 138 B)
   - Global disclosure and workflow rules exist in one harness and are completely absent in the other, causing cross-harness policy misses.
   - **Action:** Point both harnesses to one canonical global rules file instead of maintaining drifting copies.
2. **`[STALE_REF] -> DELETE / FIX`** · Broken symlink `~/.agents/skills/old-probe` (target missing) and dead path `docs/old-playbook` cited in global `CLAUDE.md:73`.
   - **Action:** `unlink ~/.agents/skills/old-probe` and delete the dead reference line.
3. **`[DEAD_WEIGHT] -> PRUNE`** · 42 single-vendor skills duplicated across 4 roots had `0` loads across 30 substantial sessions (485 human turns) while burning startup description tokens on every turn.
   - **Action:** Keep only the top-level router skill globally, or move vendor packs into project-local `.agents/skills/` only in repos that use them.
4. **`[REDUNDANT] -> DELETE`** · Global `CLAUDE.md` repeats the same three rules verbatim across two sections (`L16-21` and `L103-108`).
   - **Action:** Delete the duplicate prose (~30% shorter startup prompt, zero rules lost).
5. **`[KEEP — NOT SHADOWING]`** · `impeccable` exists in 4 harness roots with different byte counts; diff confirms intentional per-harness script paths (`.claude/` vs `.agents/`). Leave untouched.

### Bitter-lesson cut candidate
- Remove any hardcoded model-era micromanagement rules from global instructions for 5 sessions and watch whether the failure actually recurs on the current frontier model.
