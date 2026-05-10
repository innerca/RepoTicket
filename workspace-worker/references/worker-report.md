# Worker Report Template

Use one file per work item, typically under `docs/execution/reports/WORK-###-report.md`.

```md
---
task_id: WORK-001
status: done
worker: implementation
packet_revision: 1
---

## Files Changed
- path/to/file-a
- path/to/file-b

## Summary
- what changed
- what was intentionally not changed

## Verification
- ran: command or check
- result: pass/fail
- observed: concise behavior summary

## Risks
- remaining limitation
- possible follow-up

## Needs Decision
- anything that requires PM or user judgment
```

Allowed status values:

- `done`
- `partial`
- `blocked`

Do not use `done` if verification is missing or if the task still requires unapproved scope expansion.

If you are responding to a rework pass, include the packet revision you worked against.

The worker report does not change workflow status. PM decides whether it becomes `in_review`, `rework`, `accepted`, or `blocked` in `progress.md`.
