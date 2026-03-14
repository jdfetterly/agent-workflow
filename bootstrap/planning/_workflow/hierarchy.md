# Hierarchy

## Project

The project is the repo-level unit that owns the planning system. A project may contain multiple initiatives.

The project is also the unit that owns:

- the root adapter file such as `AGENTS.md`
- the `planning/` directory
- any project-specific conventions layered on top of this workflow

## Initiative

An initiative is a coherent body of work inside the project. It groups related features that pursue a common outcome.

Use an initiative when:

- several features support the same product goal
- work needs shared context or sequencing
- you want a planning boundary above the feature level

The initiative typically owns:

- `initiative.md`
- a `features/` directory
- initiative-level scope and sequencing context

## Feature

A feature is the main execution boundary. It is the unit that should typically own:

- requirements
- FDD
- TDD
- delivery artifacts
- tests
- bugs

If a feature becomes too large, split the feature rather than bloating one planning folder.

The feature typically owns:

- `feature.md`
- `requirements/`
- `fdd.md`
- `tdd/`
- `delivery/`

## Requirement

A requirement defines a specific behavior, rule, or constraint within a feature. Requirements should be small enough to trace and test directly.

Requirements should usually live as one file per requirement so they can be linked, reviewed, changed, cancelled, and tested with less ambiguity.

## How The Structure Repeats

The hierarchy repeats by nesting, not by duplicating one giant document.

Example:

```text
<project-root>/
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
              REQ-002-expire-and-invalidate-links.md
            fdd.md
            tdd/
            delivery/
          FEAT-002-session-hardening/
            ...
      INIT-002-billing-foundations/
        ...
```

This is why the same feature-level structure appears multiple times. That is intentional. It gives each feature its own local planning, design, testing, and bug context.

## Right-Sizing Guidance

- Use one initiative when the project is small and the work is tightly related.
- Add initiatives only when they create real clarity.
- Use features liberally because they are the right working size for design and delivery.
- Avoid introducing an extra layer above project unless you are actually managing a portfolio of multiple repos.
