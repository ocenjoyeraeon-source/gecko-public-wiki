# Gecko Wiki Home

_Last seeded: 2026-06-14 Sunday 19:47 PDT_

This is the repo-native operating wiki for Gecko. It exists so a fresh agent can land in the canonical workspace, understand the project, and avoid repeating old mistakes before touching code.

## Mandatory agent orientation order

1. Read `GECKO.md` — canonical single source of truth when conflicts exist.
2. Read this file: `wiki/HOME.md`.
3. Read `wiki/agents/orientation.md` and `wiki/agents/rules.md`.
4. Read the relevant feature/concept pages under `wiki/features/` and `wiki/concepts/`.
5. Check live repo state:
   - `git status --short`
   - `specs/audit-status.json`
   - `current-state.md`
   - relevant source/tests/specs.
6. Only then edit code/specs/wiki.

## Canonical workspace

`/Users/oc/Documents/code/gecko-save-state-2026-04-05-1529`

Do not use hidden worktrees, backup clones, or `/private/tmp` clones for normal Gecko work. The canonical workspace is the only normal coding location.

## What Gecko is

Gecko is an AI-powered DAW:

- Frontend: Svelte + TypeScript, Vite on `:5173`
- Desktop shell: Tauri
- Audio engine: C++/CMake/JUCE, WebSocket on `:9847`
- TTS service: Python on `:9848`
- Codex queue: Python service on `:9999`
- Mobile audio: JS/WebAudio/AudioWorklet, separate from the C++ engine

## Wiki map

- `wiki/SCHEMA.md` — page conventions and canonical source priority.
- `wiki/current-state.md` — durable status summary and status refresh commands.
- `wiki/architecture/overview.md` — system shape, services, repo layout.
- `wiki/runbooks/dev-runbook.md` — run/build/test/restart basics.
- `wiki/runbooks/spec-pipeline.md` — 6-stage pipeline operating notes.
- `wiki/runbooks/public-wiki-hosting.md` — publishing this wiki as a hosted URL for GPT/ChatGPT consultation.
- `wiki/concepts/spec-loop.md` — Gecko's feature/spec lifecycle.
- `wiki/concepts/evidence-passport.md` — proof expectations before reporting done.
- `wiki/features/index.md` — feature index and source/spec pointers.
- `wiki/features/final-form.md` — Final Form drums/shootout invariants.
- `wiki/agents/orientation.md` — exactly what a new agent should do first.
- `wiki/agents/rules.md` — hard guardrails and common failure modes.
- `wiki/logs/decisions.md` — durable decisions worth preserving.
- `wiki/logs/open-questions.md` — unresolved questions/blockers.

## Source priority

If documents conflict, use this order:

1. `GECKO.md`
2. `AGENTS.md`
3. `wiki/` pages
4. `current-state.md`
5. `specs/audit-status.json` for live per-spec pipeline status
6. `specs/TRACKER.md` and individual specs
7. Code/tests/runtime behavior

`specs/audit-status.json` can be more current than narrative docs for pipeline stages. Runtime behavior beats all docs for bug reports.
