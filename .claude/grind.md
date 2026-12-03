# Grind config - overland-finder

## Tracker
- beads (`bd`), prefix `overland-finder-`
- Maintainer-only kinds: none

## Gates
- Per commit: `pnpm validate && pnpm test` (the husky pre-commit hook runs the same pair)
- Merge gate: `pnpm validate && pnpm test && pnpm build`
- Visual pass: none; the app renders `src/vehicles.json` as-is
- CI down: there is no CI; the local merge gate is the verdict

## Landing
- PR + merge commit into `main` (the repo's history so far)
- Merging deploys: yes → Vercel (overland-finder.vercel.app)
- The session completes the merge: yes
- PRs open as draft: no
- Last act, after the pull: none

## Lanes
- Serial for writes: every ticket touches `src/vehicles.json` and the `scripts/*.json` data files. Research goes to scratchpad-only subagents (`researcher` runs in its own worktree; sweep it); the orchestrator alone writes.
- Session target: the queue
- Hot files: `src/vehicles.json`, `scripts/*.json`
- Orchestrator-only files: `VEHICLE_EXPANSION_PLAN.md` progress log, `README.md` vehicle count
- Exclusive resources: none

## Priority doctrine
Wrong beats missing: fix entries that state something false today (a discontinued vehicle shown as on sale, a stale generation) before adding new ones. Sourced over complete: an unverified number stays out rather than going in as a guess.

## Repo law
`AGENTS.md`: what to read before touching data, and the repo's lore. A repo-bound lesson goes there, not here.
