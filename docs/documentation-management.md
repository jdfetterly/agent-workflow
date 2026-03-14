# Documentation Management

## Purpose

This repo is expected to grow beyond templates and skills. Documentation must therefore be managed as a system, not as a collection of disconnected files.

The goals are:

- make the current state easy for an agent to find
- keep stale detail from polluting active context
- define clear ownership and update expectations
- preserve traceability across planning, design, delivery, testing, and bugs
- keep the process right-sized for non-trivial projects without introducing enterprise overhead

## Documentation Layers

The repo uses four documentation layers.

### Layer 1: Repository Governance

Root-level and `docs/` files define how the repository works, what belongs where, and how agents must maintain it.

### Layer 2: Workflow Canon

Files in `workflow/` define the project lifecycle, planning hierarchy, approvals, execution rules, transcript intake, and bug policy.

### Layer 3: Artifact Templates

Files in `templates/` define the expected shape of requirements, FDD, TDD, delivery, testing, and bug artifacts used in project repos.

### Layer 4: Worked Examples

Files in `examples/` demonstrate the intended output quality and traceability across the workflow.

## Documentation Expectations

Every substantive directory should include a local guide file when its purpose is not obvious from the root docs alone. Use `README.md` or `index.md`.

Each artifact should answer:

- what it is
- what stage it belongs to
- what upstream inputs it depends on
- what downstream artifacts depend on it
- whether it is active or historical

## Canonical Sources

Use these rules to avoid contradictory guidance:

- `docs/` is the canonical source for repository-wide documentation rules.
- `workflow/` is the canonical source for process behavior.
- `templates/` is the canonical source for artifact structure.
- `examples/` is the canonical source for “what good looks like.”
- `adapters/` should translate tool behavior to the canon, not invent parallel rules.

If there is a conflict, update the canonical source and then reconcile the dependent files.

## Local Project Copies

When this repo is used to start a new project, the new project should include a local copy of the workflow files it needs to operate.

That local copy is expected to live under:

- `planning/_workflow/`

The local project copy is allowed to diverge from this repo when the project has specific needs. In other words:

- this repo defines the default system
- each project may tailor its own local working copy

Agents should prefer the local project copy when working inside that project.

## Metadata and Status

All managed planning artifacts should expose enough metadata near the top of the file for an agent to make correct decisions quickly.

Minimum metadata:

- artifact type
- project
- initiative ID
- feature ID
- status
- owner or approver if relevant
- last updated date
- source inputs

Not every repo needs formal frontmatter. Simple bullet metadata is acceptable if it is consistent.

## Linking Rules

Each planning artifact must link:

- upward to its parent context
- sideways to related artifacts
- forward to dependent artifacts where helpful

Example:

- a requirement links to its feature
- an FDD links to its requirements index
- a TDD links to the FDD and related test design
- a task file links to the TDD and test cases
- a bug file links to relevant requirements, tasks, tests, and issues when present

## Lifecycle and Archiving

Use active files for current work and `history/` subdirectories for stale detail.

Move content into history when:

- it is complete and no longer needed in active context
- it creates noise that slows agent reasoning
- it is useful for audit or reference but not for active execution

Do not delete old decisions without recording where they moved.

## Right-Sizing Rule

This system is for projects that are meaningful but not enterprise-scale. Prefer the lightest structure that still preserves clarity and execution discipline.

Default to:

- one initiative file per initiative
- one feature folder per working unit
- one FDD per feature
- one TDD folder per feature
- one delivery folder per feature

Only split further when file size or complexity justifies it.
