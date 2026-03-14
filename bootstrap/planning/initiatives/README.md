# Initiatives

Create one folder per initiative using the pattern:

`INIT-###-short-slug`

## Purpose

The `initiatives/` directory groups feature work into meaningful bodies of work inside a project.

Each initiative folder should contain:

- `initiative.md`
- `features/`

## Expected Initiative Structure

```text
initiatives/
  INIT-001-user-access/
    initiative.md
    features/
      FEAT-001-passwordless-email-login/
        feature.md
        requirements/
        fdd.md
        tdd/
        delivery/
```

## Initiative Responsibilities

Use the initiative level to capture:

- the outcome the grouped features are meant to achieve
- initiative-level scope and non-scope
- cross-feature dependencies or sequencing
- a feature inventory

Do not use the initiative level as the main implementation planning area. That belongs in the feature folders below it.

## Feature Boundary Reminder

The full working stack repeats under each feature:

- requirements
- FDD
- TDD
- delivery
- tests
- bugs

This repeated structure is intentional. It keeps the active context local to the feature being changed.

## Next Level

Use the `_initiative-template/` directory in this bootstrap tree as the guide for what should exist inside a real initiative folder.
