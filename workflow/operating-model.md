# Operating Model

## Purpose

This workflow converts conversations and rough ideas into structured planning artifacts that agents can execute without constant reminders.

## Core Hierarchy

Use:

`Project -> Initiative -> Feature -> Requirement`

Treat `feature` as the primary working unit for planning, design, testing, bugs, and delivery.

Each project should also include:

- `planning/project.md` as the project-level planning manifest
- `planning/_workflow/` as the local project copy of the key workflow files

## Lifecycle

1. Capture requirements from recent chat or transcript.
2. Confirm requirements and place them under the correct initiative and feature.
3. Build or update the FDD from confirmed requirements.
4. Stop for FDD approval.
5. Build or update the TDD from the approved FDD.
6. Stop for TDD approval.
7. Build delivery artifacts from the approved TDD.
8. Execute from the delivery artifacts while updating tasks, tests, and bugs.

## Stage Details

### Stage 1: Requirement Intake

Primary inputs:

- recent chat
- transcript text
- pasted notes

Primary outputs:

- requirement files
- requirements index updates
- feature placement decision

Primary rule:

- do not silently turn ambiguous discussion into committed requirements

### Stage 2: Functional Design

Primary inputs:

- approved or confirmed requirements

Primary outputs:

- `fdd.md`

Primary rule:

- keep this stage functional, not technical

### Stage 3: Technical Design

Primary inputs:

- approved FDD

Primary outputs:

- `tdd/index.md`
- technical subfiles such as architecture, contracts, data model, test design, and rollout

Primary rule:

- preserve the FDD scope and convert it into implementable design

### Stage 4: Delivery Planning

Primary inputs:

- approved TDD

Primary outputs:

- active task plan
- active test case plan
- active bug register
- structural change log

Primary rule:

- convert design into executable, reviewable work units

### Stage 5: Execution

Primary inputs:

- active delivery artifacts
- approved TDD

Primary outputs:

- updated code
- updated task state
- updated test state
- updated bug state
- change log notes where needed

Primary rule:

- implementation is not complete until the planning artifacts reflect reality

## Canonical Artifacts by Stage

### Intake

- `project.md`
- requirement files
- requirement inbox entries
- requirements index
- feature summary

### Functional Design

- `fdd.md`

### Technical Design

- `tdd/index.md`
- related TDD subfiles

### Delivery

- `tasks-active.md`
- `tasks-backlog.md`
- `test-cases-active.md`
- `bugs-open.md`
- `change-log.md`
- `history/` files as active documents grow

## Default Decisions

Unless a project overrides them explicitly, use these defaults:

- bugs are tracked locally first and optionally mirrored to GitHub issues
- feature folders are the main planning and execution boundary
- tasks are maintained as Markdown checklists
- tests are tracked in a dedicated active file rather than hidden inside task notes
- old execution detail moves to nearby `history/` files instead of bloating active documents
- new requirement ideas land in `requirements/inbox/` before they are promoted into formal requirement files when appropriate

## Operating Principles

- Preserve gates between functional design, technical design, and implementation planning.
- Keep artifacts traceable by ID.
- Keep active files concise and archive stale detail.
- Use repo-local planning files as the working source of truth.
- Use tool adapters only to map tools into this workflow.
