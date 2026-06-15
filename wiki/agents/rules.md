# Gecko Agent Rules

This page distills the rules future agents most often violate.

## Hard rules

- Use the canonical workspace only: `/Users/oc/Documents/code/gecko-save-state-2026-04-05-1529`.
- `main` is the normal working branch. Do not create side branches/worktrees unless explicitly requested.
- Do not tell the user to run terminal commands. Run tooling yourself.
- Do not auto-trigger Stage 1 Genesis or Stage 5 Build without explicit user request.
- Do not make UI/UX changes without surfacing the direction to the user first.
- Do not report UI work done without visual/runtime verification.
- Do not use Anthropic API for Opus/Sonnet/Haiku; use the `claude` CLI subscription path if those models are required.
- Do not use OpenRouter GPT/GPT-5/GPT-5.5 for Gecko spec-loop work; use local Codex/GPT route or report a blocker.

## Runtime scope

Every product change should treat both as in scope unless narrowed:

- Browser/Vite app on `:5173`
- Gecko Desktop/Tauri app

If a bug reproduces only in one runtime, document that explicitly.

## Mobile audio warning

Mobile audio is JS/WebAudio/AudioWorklet and is separate from the C++ engine. C++ fixes do not fix mobile audio bugs unless the mobile path actually calls into that code.

## Save-state discipline

Before risky work, create a checkpoint commit. When the user is happy, push so GitHub becomes recoverable save-state. Do not delete save-state tags.

## Proof requirement

Every completion report should include exact proof:

- files changed
- tests/commands run
- runtime/browser/desktop verification when relevant
- known remaining risks
