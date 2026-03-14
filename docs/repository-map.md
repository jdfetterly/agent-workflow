# Repository Map

## Purpose

This file explains what belongs in each top-level directory and how those directories relate to each other.

## Top Level

### `/docs`

Repository-wide documentation governance, naming rules, progressive disclosure rules, update rules, and agent behavior expectations.

### `/workflow`

The canonical process definition. If an agent needs to know how work should move from conversation to implementation, read this directory.

### `/templates`

Reusable document templates for requirements, FDD, TDD, delivery, tests, and bugs.

### `/commands`

Command-style conventions such as `/req`, `/bug`, `/resume`, and `/plan-feature`. These are operating specifications, not tool-specific executables.

### `/adapters`

Tool-specific instruction files that map a given tool back to the canonical rules defined in `docs/` and `workflow/`.

### `/examples`

Worked examples that show what complete, linked, high-quality artifacts look like from transcript to delivery.

### `/bootstrap`

Starter structure intended to be copied into a project repo.

## Bootstrap Structure

The bootstrap area exists to show the expected project-facing structure, not just to hold a few placeholder files.

Use this mental model:

```text
bootstrap/
  AGENTS.md
  planning/
    README.md
    initiatives/
      README.md
      _initiative-template/
        README.md
        features/
          README.md
          _feature-template/
            README.md
            requirements/
              README.md
            tdd/
              README.md
              history/
                README.md
            delivery/
              README.md
              history/
                README.md
```

Each README in that tree should answer:

- what belongs at that level
- which files are required
- which template files to use
- how that level links upward and downward
- when to split, archive, or stop for approval

## Dependency Flow

Use this dependency order when editing the repo:

1. `docs/`
2. `workflow/`
3. `templates/`
4. `commands/`
5. `adapters/`
6. `examples/`
7. `bootstrap/`

Downstream files should not redefine upstream policy.

## Where To Change Things

- Change `docs/` when the documentation rules themselves are changing.
- Change `workflow/` when the lifecycle or control rules are changing.
- Change `templates/` when the shape of the artifacts is changing.
- Change `bootstrap/` when the starter tree or project-facing navigation is changing.
- Change `examples/` when the quality bar or sample outputs need to reflect new standards.
