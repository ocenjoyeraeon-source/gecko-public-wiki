# Gecko Spec Pipeline Runbook

## Overview

Gecko uses a 6-stage pipeline:

1. Stage 1 — Genesis: manual/user-triggered spec creation.
2. Stage 2 — Grind: automatic model ping-pong.
3. Stage 3 — Refinement: automatic cross-auditor refinement.
4. Stage 4 — Final Boss: GPT-5.5 xhigh through the local Codex queue.
5. Stage 5 — Build: manual/user-triggered implementation.
6. Stage 6 — Testing: automatic multi-agent testing after build.

Stage 1 and Stage 5 are manual gates. Never trigger them without explicit user request.

## Key files

- `GECKO.md` — canonical full pipeline reference.
- `specs/audit-status.json` — live per-spec stage state.
- `specs/*-audit-log.md` — canonical audit logs.
- `scripts/start_spec_loops.py` — watchdog/supervisor.
- `scripts/openrouter_spec_loop.py` — Stage 2.
- `scripts/stage3_refinement.py` — Stage 3.
- `scripts/pipeline_automator.py` — Stages 2-5 orchestration / Stage 4.
- `scripts/codex_queue_server.py` and `scripts/codex_queue_worker.py` — GPT-5.5 queue.
- `scripts/stage6_testing.py` — Stage 6.

## Status check

```bash
python3 - <<'PY'
import json
from collections import Counter
with open('specs/audit-status.json') as f:
    data=json.load(f)
specs=data.get('specs', data)
counts=Counter(v.get('pipeline_stage','unknown') for v in specs.values() if isinstance(v, dict))
for stage,n in sorted(counts.items()):
    print(f'{stage}: {n}')
PY
```

## Codex queue health

```bash
curl -s http://localhost:9999/health
curl -s http://localhost:9999/jobs
ps aux | grep codex_queue_worker | grep -v grep
```

## Key pitfalls

- Stage 4 must use GPT-5.5 xhigh via local Codex queue only.
- Do not use OpenRouter GPT/GPT-5/GPT-5.5 for Gecko pipeline work.
- Do not create artificial pass ceilings that block convergence.
- Audit logs and `audit-status.json` are canonical for spec stage transitions.
- Builds are sweeping changes; Stage 5 remains manual.
