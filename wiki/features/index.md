# Gecko Feature Index

Use this as a map, not as live status truth. Verify each item against `specs/TRACKER.md`, `specs/audit-status.json`, individual specs, code, and tests.

## Core areas

- Core AI Producer — parser, deterministic router, command executor, custom commands, producer hints.
- Gecko Autopilot — hands-free recording, take lifecycle, rapid-fire takes, bookmarks, comp assembly, crash recovery.
- Gecko Tune — real-time vocal pitch correction, PSOLA, FlexPitch, future formant/vibrato/MIDI target support.
- Isolated Take System — mobile remote recording, DTW alignment, cleanup, tone matching, onset detection.
- Guitar Hero / Audio-to-MIDI — training pipeline, AMT inference, confidence scoring, tab export.
- Final Form Drums — source-anchored / physically plausible drum rendering and shootouts.
- Stem Separation — htdemucs/MDX/roformer experiments and engine/UI integration.
- Recording/Comp/Warp — take lanes, waveform persistence, live edit, punch-in, warp, pitch, export.
- Audio Engine Core — I/O, MIDI, transport, metronome, tracks, session/project manager, WebSocket.
- TTS — Kokoro, Orpheus MLX/GGUF, browser audio queue.
- Mobile Remote — iOS app, cloudflared tunnel, remote panel, phone view, WebKit issues.
- Collab — project rooms, globe/feed, voice chat, jam server.
- Air Drums — gesture recognition, camera calibration, finger drum pad.

## Primary tracker

`specs/TRACKER.md` has the broad feature matrix. It is useful but may lag current code; verify with source and runtime.
