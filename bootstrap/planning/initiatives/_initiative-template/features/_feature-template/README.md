# Feature Template

This directory documents the expected shape of a real feature folder.

## Real Feature Folder Shape

```text
FEAT-001-passwordless-email-login/
  feature.md
  requirements/
    inbox/
    index.md
    REQ-001-request-login-link.md
  fdd.md
  tdd/
    index.md
    architecture.md
    contracts.md
    data-model.md
    test-design.md
    rollout.md
    history/
  delivery/
    tasks-active.md
    tasks-backlog.md
    test-cases-active.md
    bugs-open.md
    change-log.md
    history/
```

## Required Artifacts

- `feature.md`
  Use the matching file in `planning/_templates/requirements/`.
- `requirements/`
  Use the local requirement templates in `planning/_templates/requirements/` for `inbox/`, `index.md`, and per-requirement files.
- `fdd.md`
  Use the matching file in `planning/_templates/fdd/`.
- `tdd/`
  Use the local TDD templates in `planning/_templates/tdd/`.
- `delivery/`
  Use the local delivery templates in `planning/_templates/delivery/`.

## Lifecycle

1. create or refine requirements
2. create or update the FDD
3. wait for approval
4. create or update the TDD
5. wait for approval
6. create or update delivery artifacts
7. implement from delivery artifacts

## Local Navigation Rule

The feature folder should be readable on its own. A new agent should be able to enter the folder, find the current requirements, design, delivery, and bug state, and continue safely.
