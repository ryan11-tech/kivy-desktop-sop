# Feature specs

> **For:** index of the Spec Kit feature specs in `specs/`
> **Status:** current
> **Last checked:** against `37b1d82` on 2026-12-01

Each feature spec lives in its own `specs/<NNN>-<name>/` folder (made with `/speckit-specify`). Spec
folders are frozen once merged: do not edit them; record later changes in a new spec or in
[docs/OPEN-ITEMS.md](../docs/OPEN-ITEMS.md). Principles: `.specify/memory/constitution.md`.

| Number | Name | Status | PR | Merge date | One line |
|--------|------|--------|----|------------|----------|
| 000 | [Baseline](000-baseline/spec.md) | Baseline (frozen) | #6 | 2026-06-04 | What the app already did on 2026-06-04, written down so later specs can point to it. |

Note: `000-baseline` is stale on two points. It lists a `schedule` feature folder (scheduling was
removed in PR #8, 2026-06-29) and a `search` feature folder (search lives in `lib/core/search/`, not in
`lib/features/`). The spec is frozen, so it is not edited; see [docs/OPEN-ITEMS.md](../docs/OPEN-ITEMS.md).

Other features (attendance PR #3/#5, staff profile PR #4, shift booking PR #7 and its removal PR #8,
admin users feature 011 PR #10) were built without a spec folder in this repo. Their specs, where they
exist, are in the `zin_mae` repo.
