# Gecko Wiki Schema

## Purpose

This wiki is repo-native durable knowledge for Gecko. It is not a scratchpad and not a replacement for specs. It is the orientation layer between a cold agent and the project.

## Page types

- `HOME.md`: entrypoint and navigation.
- `architecture/*`: system structure, service boundaries, ports, data flow.
- `runbooks/*`: exact operational workflows and verification steps.
- `concepts/*`: cross-cutting project ideas and invariants.
- `features/*`: feature-specific maps from product intent → specs → code → tests.
- `agents/*`: agent onboarding, rules, pitfalls, and proof requirements.
- `logs/*`: durable decisions and unresolved questions. No temporary task logs.

## Page conventions

Each feature page should include:

1. What the feature is.
2. Canonical specs/docs.
3. Primary source files.
4. Tests/verification paths.
5. Known pitfalls.
6. Current status source, not just a stale prose claim.

Each runbook should include:

1. When to use it.
2. Commands or tools.
3. Expected healthy output.
4. Failure modes.
5. Verification before reporting done.

## What belongs here

- Durable architecture facts.
- Agent onboarding rules.
- Hard-won pitfalls.
- Canonical paths and command patterns.
- Cross-feature concepts.
- Decisions that future agents should not relitigate.

## What does not belong here

- Secrets/API keys/tokens/passwords.
- Huge generated reports.
- Temporary session progress.
- One-off TODO lists that will be stale in a week.
- Duplicated full specs; link to `specs/` instead.

## Updating rule

If an agent learns a durable Gecko fact while working, it should update the relevant wiki page in the same change set. If the fact is only temporary progress, leave it out.
