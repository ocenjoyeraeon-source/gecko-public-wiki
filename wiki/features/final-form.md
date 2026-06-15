# Feature: Final Form Drums

Final Form is Gecko's drum realism track: source-anchored, physically plausible rendering, shootouts, and strict repeated-hit realism rules.

## Canonical docs

- `specs/final-form/SHOOTOUT_RESULTS.md`
- `specs/final-form/CURRENT_OFFICIAL_SNARE_ALGORITHM.md`
- `specs/final-form/AI_SNARE_COMPLETION_PIPELINE.md`
- `specs/final-form/SNARE_RR_REALISM_RULES.md`
- `specs/final-form/ACOUSTIC_REALISM_GOAL_LEDGER.md`
- `specs/final-form/ACOUSTIC_SOURCE_CORPUS.md`
- `specs/final-form-drums-v2.md`
- `specs/research/final-form-drums-research.md`
- `specs/research/final-form-drums-training-strategy.md`

## Hard invariant: snare repeated-hit realism

Do not fake repeated-hit realism by secretly altering:

- MIDI timing
- MIDI velocity
- hit order
- loop rotation
- velocity accents

The same MIDI loop must keep the same timing and intended accents on every pass. Realism changes must happen inside deterministic DSP/physical-state rendering.

Allowed realism levers include contact type, pressure state, source-derived buzz/partial strokes, resonator memory, and round-robin timbre. Velocity remains the user's accent authority.

## Shootout rule

Before sending a Final Form shootout link, update `specs/final-form/SHOOTOUT_RESULTS.md` with public link/local artifact/telemetry/purpose/pending decision. After the user votes, parse telemetry and record winner/tally/timestamp/follow-up.

## Timing rule

Loopable shootout patterns must be BPM-locked to integer 4/4 bars and scheduled with absolute Web Audio timing. Do not rely on chained `setTimeout` drift.
