# Bootstrap

This directory holds starter structure intended to be copied into a project repo.

Use it when initializing a new project that should follow this workflow.

## Purpose

The bootstrap area shows the project-facing structure that agents are expected to work inside. It exists so a new project does not start with ambiguous planning folders or missing navigation.

## What To Copy

At minimum, a project should receive:

- `AGENTS.md`
- `planning/`

Then use the local files in `planning/_templates/` as the starting point for actual initiative, feature, requirement, FDD, TDD, and delivery artifacts.

## First-Time Setup Order

1. Copy `bootstrap/AGENTS.md` to the project root.
2. Copy the `bootstrap/planning/` tree into the project.
3. Review and edit `planning/project.md` for the new project.
4. Review and edit the files under `planning/_workflow/` for project-specific needs.
5. Create the first initiative folder under `planning/initiatives/`.
6. Create the first feature folder under that initiative.
7. Use the local templates in `planning/_templates/` to create the real project artifacts inside that feature.

## Why The Bootstrap Tree Uses README Files

The bootstrap tree is intentionally documentation-heavy. Its job is to explain the structure and handoff rules before the project has accumulated real artifacts.

Once a project is underway, these bootstrap README files can stay as local navigation or be replaced by real initiative and feature content.

## Local Customization Rule

Every project is allowed to customize:

- `planning/project.md`
- `planning/_workflow/`
- project `AGENTS.md`

Those local files are expected to become the working instructions for that project.
