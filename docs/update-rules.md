# Update Rules

## Purpose

These rules define what an agent must update when a planning artifact changes.

## Requirement Changes

When a requirement is added, changed, cancelled, or clarified:

- update the requirement file
- update the requirements index
- update the feature summary if scope changed materially
- update the FDD if behavior changed
- add or update a delivery note if execution was already underway

## FDD Changes

When an FDD changes after approval:

- record the change reason
- update linked requirements or acceptance scenarios as needed
- review the TDD for consistency
- update delivery artifacts if the technical or execution plan is already in progress

## TDD Changes

When a TDD changes after approval:

- update the relevant TDD subfiles
- update the task plan if implementation scope, order, or contracts changed
- update the test case plan if verification changed
- add a structural note to the delivery change log when execution is already underway

## Delivery Changes

When delivery work changes:

- update the active task file
- update the active test case file
- update the bug file if a defect or defect risk is discovered
- log structural changes in the delivery change log

## Bug Changes

When a bug is created, triaged, fixed, deferred, or cancelled:

- update the active bug file
- link or update related task IDs and test case IDs
- reflect issue status if the bug is also tracked in GitHub

## Do Not Rely on Memory

If the artifact exists, update the artifact. Do not assume the next agent will infer the change from chat history or commit diffs alone.
