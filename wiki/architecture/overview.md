# Gecko Architecture Overview

## Product shape

Gecko is an AI-powered DAW with a web/desktop UI, C++ audio engine, mobile remote workflows, TTS, and an automated spec/build/test pipeline.

## Main components

- `ui/`: Svelte + TypeScript frontend, Vite dev server on `:5173`.
- `engine/`: C++/CMake/JUCE audio engine, WebSocket server on `:9847`.
- `mobile/ios/`: SwiftUI iOS remote app.
- `ai/`: ML/training/audio-processing scripts and pipelines.
- `scripts/`: spec-loop, queue, build, test, and operational automation.
- `specs/`: feature specs, research, audit logs, final-form docs, and `audit-status.json`.
- `wiki/`: this orientation/knowledge layer.

## Services and ports

- `:5173` — Vite frontend
- `:9847` — C++ engine WebSocket
- `:9848` — Python TTS service
- `:9999` — Codex queue server

## Critical boundary: desktop engine vs mobile audio

The C++ engine and mobile WebAudio path are not the same runtime. A fix in `engine/` may have no effect on mobile audio. Always identify the failing runtime before changing code.

## Runtime verification principle

Tests are necessary but not sufficient for UI/runtime claims. Gecko often has failures that pass tests but break in real use. Verify with real runtime, screenshot, service check, or artifact evidence before reporting done.
