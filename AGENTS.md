# AGENTS.md

A React app for comparing overlanding vehicles, deployed to Vercel from `main` (overland-finder.vercel.app). The data is the product: `src/vehicles.json`, with scores computed by the scripts under `scripts/`.

## Before you touch data

- Read `README.md` (the schema, which file holds what, and the Web Research Guide), `scripts/passion-score-methodology.md`, and `.claude/agents/researcher.md`.
- Wrong beats missing: fix an entry that states something false today before adding new ones.
- Sourced over complete: every number traces to a source fetched or searched in this session. Never fill a spec from model memory, and leave an unverified number out rather than guessing it.
- `.claude/grind.md`'s Repo lore section records the traps found so far. Read it whatever harness you are in.

## Checking a change

`pnpm validate && pnpm test`, which the pre-commit hook also runs. Add `pnpm build` before merging. There is no CI, so the local gate is the verdict.

## Work tracking

beads (`bd`), with the prefix `overland-finder-`.
