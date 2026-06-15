# Concept: Gecko Spec Loop

Gecko is built spec-first. A feature should not jump straight to implementation unless the user explicitly asks for a narrow tactical fix.

## Normal lifecycle

1. Product idea or bug repair target.
2. Spec creation / update.
3. Automated audit/refinement loop.
4. Final Boss quality gate.
5. Manual build trigger.
6. Automated testing and fix loop.
7. Runtime/user-facing verification.

## Why this exists

Gecko has many interacting systems: UI, desktop shell, C++ engine, mobile audio, ML/audio scripts, TTS, and agent automation. Specs prevent agents from building generic or half-integrated features.

## Manual gates

- Stage 1 Genesis: do not auto-start without explicit user request.
- Stage 5 Build: do not auto-start without explicit user request.

## Done means

- Spec matches intended behavior.
- Code integrates with the right runtime path.
- Tests/build pass where relevant.
- Runtime verification exists for user-visible behavior.
- Wiki/spec docs are updated if durable knowledge changed.
