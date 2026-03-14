# Initiative Template

This directory documents the expected shape of a real initiative folder.

## Real Initiative Folder Shape

```text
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

## Required Files

- `initiative.md`
  Use the matching file in `planning/_templates/requirements/`.
- `features/`
  This holds one subfolder per feature in the initiative.

## What `initiative.md` Should Capture

- initiative objective
- scope summary
- feature inventory
- dependencies shared across features
- open questions or sequencing notes at the initiative level

## What Does Not Belong Here

- feature-level requirement details
- the FDD body
- the TDD body
- task checklists
- bug execution details

Those belong under the relevant feature.
