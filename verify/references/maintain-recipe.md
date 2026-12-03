# Maintain a project verification recipe

Route for: a repo's `verify-<app>` recipe or feature map may have drifted from the app. Adapted from pstack `maintain-verification-skill`.

The unit of rigor is the feature: cover every feature file from source, and exercise every feature live.

## Procedure

1. **Locate the target.** Find the project-local recipe (`.agents/skills/verify-*/` or `.cursor/skills/verify-*/`). If there are several, ask which one. If there is none, use [create-recipe](create-recipe.md) instead.
2. **Index hygiene.** Read `features/README.md` and list its sibling files. Fix missing, extra, duplicate, or dead entries.
3. **Source pass.** For each feature file, read the source that implements it. Flag likely drift with file and line citations, and write one live recipe for it. Read-only subagents can do this in parallel, one per feature.
4. **Reconcile.** Merge overlapping recipes into as few app states as practical. Spot-check cited drift. Sweep recent changes for user-facing surfaces missing from the map, and require a concrete source path before calling one missing.
5. **Live pass.** This is required even when the source looks clean. Follow the recipe's own launch model and exercise every feature at least once. Doctor before the first drive, and again after any failed drive. If doctor cannot see a wedged state, reset or relaunch rather than hoping.
6. **Triage.**
   - **Doc drift:** a description is wrong or missing. Fix the map.
   - **Harness gap:** the behavior works but the recipe cannot drive it. Fix the recipe.
   - **Product regression:** the app is actually broken. Report it; never paper over it in the map.
7. **Ship or stop.** Ship one change of proven corrections, or none.

## Exit

- `clean`: every feature had source and live coverage, and nothing needed changing.
- `changed`: one change ships proven corrections.
- `blocked`: coverage could not finish. Name exactly what blocked it.

## Rules

- **Edit scope.** Edit only the recipe's own directory. Never edit product code during this pass.
- **Run notes.** Keep notes (features covered, drift found, outcome) in scratch, not in the repo.
