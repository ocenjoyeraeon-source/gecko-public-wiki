# Gecko Dev Runbook

## When to use

Use this for local development, runtime debugging, and basic health checks.

## Canonical directory

```bash
cd /Users/oc/Documents/code/gecko-save-state-2026-04-05-1529
```

## Check services

```bash
lsof -i :9847 | head -3   # C++ engine
lsof -i :9848 | head -3   # TTS service
lsof -i :5173 | head -3   # Vite dev server
lsof -i :9999 | head -3   # Codex queue
```

## Build engine

```bash
/opt/homebrew/bin/cmake -S engine -B /tmp/gecko-build -DCMAKE_BUILD_TYPE=Release
/opt/homebrew/bin/cmake --build /tmp/gecko-build --target AibletonEngine -j4
```

## Start engine

```bash
/tmp/gecko-build/AibletonEngine_artefacts/Release/AibletonEngine
```

Use tracked background process tooling for long-running servers. Do not use shell-level `&` when the agent needs lifecycle/output tracking.

## Start Vite

```bash
export PATH="/opt/homebrew/bin:$PATH"
npm --prefix ui run dev
```

## Preflight/checkpoint helpers

- `scripts/preflight.sh`
- `scripts/checkpoint.sh "short message" [--push]`

## Verification before reporting done

- Show changed files.
- Show test/build commands and outcomes.
- For UI/layout work, inspect actual Chrome/Vite and/or Desktop/Tauri screen.
- For audio/runtime work, verify the specific runtime path that was broken.
