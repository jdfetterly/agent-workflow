# `/req`

## Purpose

Capture requirement candidates from recent chat or supplied transcript content.

## Inputs

- recent conversation context
- pasted transcript text
- linked transcript file

## Behavior

1. Read the most relevant recent conversation or provided transcript.
2. Extract one or more candidate requirements.
3. Write rough captures into `planning/inbox/` when the target feature is not yet known.
4. Move or rewrite the captures into `requirements/inbox/` once the target feature is known.
5. Infer the likely initiative and feature if possible.
6. Present the candidate requirements for confirmation.
7. Ask what action should happen next.

## Next Action Prompt

Offer these next steps in plain language:

- store as inbox items
- merge or refine inbox items
- add to an existing feature
- create a new feature
- generate or update the FDD

## Guardrails

- Do not silently commit ambiguous requirements.
- Surface assumptions.
- Keep extracted requirements small enough to trace and test.
- Promote items into formal requirements only after they are clear enough to trace and review.
