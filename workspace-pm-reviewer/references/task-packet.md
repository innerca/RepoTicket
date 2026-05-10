# Task Packet Template

Use one file per work item, typically under `docs/execution/tasks/WORK-###.md`.

```md
---
task_id: WORK-001
work_type: feature
title: Short task title
priority: high
owner: worker
branch: task/WORK-001-short-slug
revision: 1
write_set:
  - path/to/allowed-file-a
  - path/to/allowed-file-b
out_of_scope:
  - unrelated area
dependencies:
  - none
---

## Goal
One sentence describing the intended outcome.

## Why
Why this matters to the product or user.

## Scope
- specific required change
- another required change

## Constraints
- do not add dependencies
- do not change public APIs
- do not rewrite adjacent modules unless explicitly listed

## Acceptance
- observable behavior that must be true
- verification command or browser check that must pass
- regression that must not be introduced

## Block If
- you need to edit a file outside `write_set`
- the current repo state conflicts with the packet
- the acceptance criteria are internally inconsistent
```

Minimum bar:

- include a concrete `work_type`
- include a concrete `write_set`
- include at least one explicit `out_of_scope` item
- include acceptance that can be observed, not just inferred

Rework rule:

- if review fails but scope is still the same, keep the same `task_id` and increment `revision`
- if review failure reveals broader work, create a new `task_id` instead of hiding it in rework
