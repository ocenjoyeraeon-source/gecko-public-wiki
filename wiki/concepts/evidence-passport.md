# Concept: Evidence Passport

An evidence passport is the proof bundle an agent should carry before saying Gecko work is done.

## Minimum evidence

- Exact changed files.
- Exact commands/tests/builds run.
- Exit codes or result summaries.
- Runtime evidence for UI/audio behavior.
- Screenshots for layout/UI changes.
- Remaining risks or unverified paths.

## Why this matters

The user strongly dislikes reports where tests pass but real use is broken. Static checks are not enough for Gecko product work.

## Runtime-specific evidence

- Browser/Vite work: verify in Chrome/Vite.
- Desktop work: verify in Gecko Desktop/Tauri.
- Mobile audio work: verify the WebAudio/AudioWorklet path, not just C++.
- Engine work: verify engine service/build and downstream UI behavior where applicable.
