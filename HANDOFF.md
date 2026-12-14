# HANDOFF: harvest-axi

Updated: 2026-12-14 from `main` at `83e7d0bc938aed4cded303906474fdd345fb6d67`. Facts below were read from the repo and GitHub on that date; anything not found is marked unknown.

## Purpose
- AXI: task landings into a solution ledger, then deterministic distillation into staged knowledge candidates
- Repo: adibirzu/harvest-axi (public); default branch `main`.

## Done
- Latest commit on `main`: 2026-11-12 Merge pull request #1 from adibirzu/dependabot/npm_and_yarn/npm_and_yarn-5ba7e1753b
- Recent history:
  - 83e7d0b 2026-11-12 Merge pull request #1 from adibirzu/dependabot/npm_and_yarn/npm_and_yarn-5ba7e1753b
  - bb706a7 2026-09-17 fix: accept documented --record-json on record
  - 758791e 2026-09-17 build(deps): bump @vitest/mocker
  - e322b77 2026-09-17 feat: harvest-axi 0.1.0 - solution ledger + deterministic distill CLI

## Next
1. Review and land or close the 1 open PR(s) listed below.

## Branch and PR
- Base: `main` at `83e7d0bc938aed4cded303906474fdd345fb6d67`.
- Open PRs:
  - #2 build(deps): bump the npm_and_yarn group across 1 directory with 2 updates (`dependabot/npm_and_yarn/npm_and_yarn-9bf37382d2`) https://github.com/adibirzu/harvest-axi/pull/2
- Open issues (up to 10):
  - none

## Resume
```sh
git clone https://github.com/adibirzu/harvest-axi.git && cd harvest-axi
npm ci
npm run lint
npm run typecheck
npm run test
npm run build
npm run dev
```
- CI workflows: none found.

## Do not repeat
- unknown: no record of failed attempts or already-green checks was found in the repo.

## Model or lane
- Follow fleet policy: the author and the reviewer come from different model families; Adi decides merges and deploys.
- Repo-specific model rules: unknown (no AGENTS.md or CLAUDE.md).

## Pointers
- Status owner: unknown.
- Other state files present: none.
- Re-check with `python3 -I <path to harness-library>/tools/hl-handoff-audit.py --check --repo <path to this checkout>`.
