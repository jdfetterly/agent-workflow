# Planning Root

Copy this structure into a project repo as the starting point for planning artifacts.

## Purpose

The `planning/` directory is the root for all managed planning artifacts inside a project repo.

It should contain:

- `project.md`
- `inbox/`
- `_workflow/`
- `_templates/`
- initiative folders
- feature planning trees
- linked requirements, design, delivery, test, and bug artifacts

## Recommended Structure

```text
planning/
  README.md
  project.md
  inbox/
  _workflow/
    operating-model.md
    hierarchy.md
    approval-gates.md
    execution-rules.md
    bug-policy.md
    transcript-intake.md
    naming-and-status-conventions.md
  _templates/
    requirements/
    fdd/
    tdd/
    delivery/
  initiatives/
    README.md
    INIT-001-user-access/
      initiative.md
      features/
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

## Planning Rules

- keep `project.md` as the top-level planning manifest for the repo
- use `planning/inbox/` for requirement ideas that are not yet assigned to a feature
- prefer the local `_workflow/` files when working inside this project
- use the local `_templates/` files when creating or refreshing project artifacts
- Put work under the correct initiative and feature before building design artifacts.
- Treat the feature as the main planning and execution boundary.
- Keep active files short and move older detail into nearby `history/` directories.
- Use IDs consistently so requirements, tasks, tests, and bugs can be traced across files.

## Related Sources

- See `_workflow/hierarchy.md` for role definitions.
- See `_workflow/operating-model.md` for lifecycle rules.
- See `_templates/` for the local artifact shapes.
