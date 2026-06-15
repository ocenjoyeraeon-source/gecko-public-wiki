# Gecko Current State

This page is a stable orientation summary. For exact live status, refresh from the canonical sources listed below.

## Canonical live sources

- Project authority: `GECKO.md`
- Agent guardrails: `AGENTS.md`
- Narrative status: `current-state.md`
- Feature tracker: `specs/TRACKER.md`
- Per-spec pipeline state: `specs/audit-status.json`

## Pipeline version

Gecko currently uses a 6-stage spec pipeline:

1. Genesis — manual / explicit auto-genesis
2. Grind — automatic model ping-pong
3. Refinement — automatic cross-auditor loop
4. Final Boss — GPT-5.5 xhigh via local Codex queue only
5. Build — manual user-triggered
6. Testing — automatic after build

Stage 1 and Stage 5 are manual boundaries. Do not cross them without explicit user request.

## Always-active specs from `current-state.md`

These specs are listed as needing active audit loops:

- `specs/sound-palette-v1.md`
- `specs/jam-session-quantization-v1.md`
- `specs/autopilot-comp-assembly-v1.md`
- `specs/autopilot-crash-recovery-v1.md`

Verify against `specs/audit-status.json` before acting.

## Known open issues from `current-state.md`

- Mac AMCC kernel panics / USB hub chain suspected.
- Azelma TTS voice distortion not yet diagnosed.
- Spec loops need watchdog recovery after Mac restart.
- Stale worktrees should be pruned periodically if they exist, but normal coding should not use worktrees.

## Refresh checklist

Run/read these before answering current-status questions:

```bash
git status --short
python3 - <<'PY'
import json
from collections import Counter
p='specs/audit-status.json'
data=json.load(open(p))
specs=data.get('specs', data)
print(Counter(v.get('pipeline_stage','unknown') for v in specs.values() if isinstance(v, dict)))
PY
```
