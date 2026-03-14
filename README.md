# Agent Workflow

`agent-workflow` is a portable starter repo for running software projects with AI agents across Codex, Claude, Gemini, ChatGPT transcripts, and CLI-based tools.

The repo defines one canonical operating model for:

- project planning and artifact hierarchy
- documentation governance
- approval gates
- requirement intake from conversations and transcripts
- technical design handoff
- delivery execution
- testing and bug handling
- tool-specific agent adapters

Use this repo in two ways:

1. As the source of truth for how you want agents to work with you.
2. As a bootstrap source for new project repos that need a planning and execution system.

## What This Repo Standardizes

This repo captures these decisions explicitly so you do not need to restate them for each project or agent:

- the planning hierarchy is `Project -> Initiative -> Feature -> Requirement`
- `feature` is the main execution and documentation boundary
- requirements can be created from recent chat or transcript content through `/req`
- FDD and TDD are separate stages with explicit approval gates
- delivery planning includes tasks, tests, bugs, and change tracking
- tasks are checklist-driven and must be updated during implementation
- tests are created and executed as first-class work
- bugs are tracked locally in the repo and optionally mirrored to GitHub issues
- active files stay concise and older detail moves to nearby `history/` files
- tool-specific agent instructions should map back to one tool-neutral operating model

Read these first:

- [docs/documentation-management.md](docs/documentation-management.md)
- [workflow/operating-model.md](workflow/operating-model.md)
- [workflow/execution-rules.md](workflow/execution-rules.md)
- [docs/repository-map.md](docs/repository-map.md)

## Top-Level Layout

- `docs/`: Repo-wide documentation governance and standards
- `workflow/`: Canonical process rules and lifecycle documents
- `templates/`: Reusable planning, design, delivery, and bug templates
- `commands/`: Command-style operating conventions such as `/req` and `/bug`
- `adapters/`: Tool-specific instruction files that map tools back to the canonical workflow
- `examples/`: End-to-end worked examples that show what good output looks like
- `bootstrap/`: Starter structure for copying into a project repo

## Design Principles

- Keep the workflow tool-neutral and put tool-specific behavior in adapters.
- Treat `Project -> Initiative -> Feature -> Requirement` as the planning hierarchy.
- Make `feature` the main working unit for FDD, TDD, delivery, tests, and bugs.
- Keep active artifacts short and archive stale detail into `history/` subdirectories.
- Require traceability across requirements, design, tasks, tests, and bugs.
- Encode agent behavior in documents so execution does not depend on memory.

## How Agents Stay On Track

The repo does not rely on an agent "remembering" your preferences. It keeps agents aligned by combining:

- canonical workflow rules in `workflow/`
- documentation management rules in `docs/`
- explicit command behavior in `commands/`
- enforced artifact structure in `templates/`
- tool adapters that point every agent back to the same canon
- worked examples that show what good output looks like

The practical execution model is:

1. capture or refine requirements
2. produce or update the FDD
3. stop for approval
4. produce or update the TDD
5. stop for approval
6. produce or update delivery artifacts
7. implement from the active delivery artifacts, updating tasks, tests, bugs, and change notes as work progresses

## Recommended Project Layout

```text
<project-root>/
  AGENTS.md
  planning/
    initiatives/
      INIT-001-user-access/
        initiative.md
        features/
          FEAT-001-passwordless-email-login/
            feature.md
            requirements/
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

This structure repeats by feature, not by project-wide monolith. A single project can have multiple initiatives, each initiative can have multiple features, and each feature owns its own requirements, FDD, TDD, and delivery area.

## How To Use This Repo

### As a Canonical Workflow Repo

Use the docs in this repo directly as the source of truth for how agents should work with you across projects and tools.

### As a Project Bootstrap Source

Use `bootstrap/` plus the templates to initialize a new project's planning area. Each new project should contain its own local copy of the key workflow files so the project stands on its own and can be customized without depending on this repo being present elsewhere.

### As a Training Reference for Agents

Use the worked example in `examples/passwordless-email-login/` when you need to show an agent how the full chain should look from transcript to requirement, FDD, TDD, tasks, tests, and bugs.

## Worked Example

Use [examples/passwordless-email-login](examples/passwordless-email-login) as the reference example for document shape, traceability, and execution style.
