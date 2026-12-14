# homekube-bakery

Builds and publishes every container image homekube runs (GHCR, `linux/arm64`). What each image guarantees is in `CONTRACT.md`.

## Agent skills

Use a Matt Pocock skill whenever one covers the task (spec, tickets, grilling, glossary/ADRs, triage, PR body, review), in place of hand-writing the equivalent. Many run only as slash commands (`/to-spec`, `/to-tickets`, `/grill-with-docs`, `/triage`): ask the user to run the command.

### Issue tracker

Read and write issues on `jangroth/homekube-bakery` with the `gh` commands in `docs/agents/issue-tracker.md`.

### Triage labels

The default label names; see `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Git workflow

A ruleset rejects direct pushes to `main`, with no bypass, and requires the `ci` check to pass on a branch that is up to date with `main`. Merging publishes images, so ask before pushing a branch and, separately, before merging. Approval to push is not approval to merge.
