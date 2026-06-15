# Gecko Durable Decisions

## 2026-06-14 — Create repo-native wiki

Decision: Gecko durable project knowledge should live in this repo under `wiki/`, not in a machine-global `~/wiki` as the canonical location.

Reason: fresh agents need versioned project-native orientation that travels with Gecko and can be updated alongside code/specs.

Boundary:

- Project-specific durable knowledge: `wiki/` in this repo.
- Cross-project agent workflows: Hermes skills / `~/.hermes`.
- Scratch/cache or imported global notes: may live elsewhere, but not canonical for Gecko.

## Existing decisions inherited from project docs

- Canonical workspace is `/Users/oc/Documents/code/gecko-save-state-2026-04-05-1529`.
- `main` is the normal working branch; no hidden worktrees for normal work.
- Stage 1 Genesis and Stage 5 Build are manual gates.
- UI/runtime completion requires real verification, not tests alone.
