# Fresh Agent Orientation

Use this checklist before doing Gecko work.

## 0. Land in the right place

Canonical repo:

`/Users/oc/Documents/code/gecko-save-state-2026-04-05-1529`

Reject hidden worktrees, backup clones, detached temp clones, and deprecated Aibleton folders for normal coding.

## 1. Read first

1. `GECKO.md`
2. `AGENTS.md`
3. `wiki/HOME.md`
4. `wiki/agents/rules.md`
5. Feature/concept/runbook page relevant to the task
6. Current spec/code/test files relevant to the task

## 2. Check state before editing

- `git status --short`
- Relevant file mtimes/content.
- `specs/audit-status.json` for pipeline status tasks.
- Running services if debugging runtime:
  - `:5173` Vite
  - `:9847` C++ engine
  - `:9848` TTS
  - `:9999` Codex queue

## 3. Work rule

Do not report done from static code inspection alone.

For product/UI/runtime work, verify with the running app or a real screenshot. Chrome/Vite and Gecko Desktop/Tauri are both in scope unless the user narrows scope.

## 4. Update docs when knowledge changes

If you discover a durable project fact or pitfall, update this wiki. If you only completed a task, do not add a stale completion log here.
