# Transcript Intake

## Purpose

Sometimes the source material starts as a conversation rather than a formal requirement document. This workflow supports extracting requirements from chat transcripts and recent chat context.

## Intake Sources

Supported intake sources:

- recent chat context
- pasted ChatGPT conversations
- CLI transcript logs
- copied notes from other tools

## Intake Command

Use `/req` for requirement capture.

The command should:

1. read the recent or supplied conversation context
2. extract one or more candidate requirements
3. write the candidate items into `planning/inbox/` when initiative or feature placement is still unknown
4. move or rewrite the items into `requirements/inbox/` once the target feature is known
5. identify the likely initiative and feature if possible
6. ask the user to confirm the requirements and choose the next action

## Next Actions

After extraction, the command should prompt for the next step:

- store as inbox items only
- add to an existing feature
- create a new feature
- generate or update the FDD

## Promotion Rule

Items in `requirements/inbox/` may be:

- refined
- merged together
- split apart
- discarded
- promoted into formal `REQ-###` files

Do not force every rough idea directly into a formal requirement file.

Use `planning/inbox/` for ideas that do not yet belong to a specific feature.

## Quality Rule

Do not silently convert ambiguous conversation fragments into committed requirements. Surface assumptions and ask for confirmation.
