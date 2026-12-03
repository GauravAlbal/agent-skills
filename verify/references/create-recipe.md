# Create a project verification recipe

Route for: this repo has no scripted way to drive the app, and you (or the next agent) will need to drive it again. Adapted from pstack `create-verification-skill`.

You write the recipe for the next agent, which will read it cold, mid-task, without having seen the app.

## Proposition

Does this repo have a runnable recipe that launches the real app, health-checks it, drives at least one user-facing feature, and cleans up, and has it been run once end to end?

## Procedure

1. **Interview the repo, not the user.** Answer these from the codebase; ask only what you cannot observe.
   - **Surface:** what does a user touch? A web UI, CLI/TUI, API, desktop or mobile app, or library? Pick the primary one; note the rest.
   - **Run:** how does it start locally? Prefer the repo's own documented command. Note ports, env vars, seed data, and auth.
   - **Drive:** how can an agent interact with it? Existing harnesses first (Playwright specs, PTY helpers, curl-able endpoints). Then a generic recipe: browser for web, a PTY or tmux session for CLI/TUI, plain HTTP for services.
   - **Observe:** what can be captured? Terminal transcripts, response bodies, screenshots, exit codes, files written, rows inserted.
   - **Isolate:** can two instances run side by side? If not, say so; refusing to drive a shared instance beats corrupting the user's session.
2. **Fix the base first.** If the checkout does not build or start, fix that or report it precisely before writing anything. A recipe written against a broken base teaches wrong steps.
3. **Write `.agents/skills/verify-<app>/SKILL.md`.** Give it frontmatter with `name: verify-<app>` and a description naming the app, the surface, and when to use it. Then add these sections, grounded in what you found, with no placeholders:
   - **Launch:** the exact start command, how to tell it is ready, and teardown.
   - **Doctor:** one read-only check that answers "is this instance worth driving?": process up, right version, port owned by us, auth valid.
   - **Drive:** real commands, selectors, and routes from this repo. Use stable handles (labels, data attributes, prompt strings, route paths).
   - **Evidence:** what to capture and where. Capture the action and the resulting state, including side effects. Use the real user path, not test-only endpoints. Use mocks only where a production boundary already isolates an external system.
   - **Cleanup:** kill only what you started. Never remove the captured output.
   - **Helpers:** any script it ships is executable, and its invocation is shown in the body.
4. **Seed a feature map.** Write `features/README.md` plus one file per top user-facing feature (start with 3–5). Each file covers four things from the user's point of view: what the feature is, how to reach it, how to drive it, and what end state proves it works.
5. **Run it once.** Launch, doctor, drive one mapped feature, capture the output, clean up, and confirm the output survived cleanup. Fix what fails. A recipe that was never executed is a draft, not a deliverable.

## Exit

- `CREATED`: the recipe ran end to end once.
- `BLOCKED`: the base does not build or start, or a prerequisite is missing. Name it.

## Rules

- **No receipt machinery.** No hashes, provenance files, or manifest JSON in the recipe; see [receipt-patterns](receipt-patterns.md) (*No receipt machinery*).
- **Keep the map current.** Maintenance runs through [maintain-recipe](maintain-recipe.md).
