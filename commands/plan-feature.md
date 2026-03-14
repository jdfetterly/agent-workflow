# `/plan-feature`

## Purpose

Move a feature forward to the next planning stage using the correct upstream artifacts.

## Behavior

- If only requirements exist, generate or update the FDD.
- If an approved FDD exists, generate or update the TDD.
- If an approved TDD exists, generate or update delivery artifacts.
- If the current stage is unclear, summarize the current state and recommend the next step.

## Guardrails

- Respect approval gates.
- Do not skip stages unless the user explicitly asks for a draft shortcut.
