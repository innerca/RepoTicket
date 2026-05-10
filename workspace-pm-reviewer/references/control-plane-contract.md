# Control Plane Contract

Keep the control plane small. It is not a project wiki.

Recommended structure:

```text
docs/execution/
  control-plane.md
  tasks/
  reports/
  acceptance/
```

Suggested sections for `control-plane.md`:

```md
# Control Plane

## Current Goal
- one or two active product goals

## Active Tasks
- TASK-001: short label, owner, status
- TASK-002: short label, owner, status

## File Ownership
- docs/execution/control-plane.md -> pm
- docs/execution/tasks/* -> pm
- docs/execution/reports/* -> worker
- docs/execution/acceptance/* -> pm
- product files -> assigned per task packet

## Current Decisions
- decision with date and reason
```

Rules:

- do not track every tiny event
- do not let the worker rewrite project decisions
- use task files and reports for detail, not `control-plane.md`
