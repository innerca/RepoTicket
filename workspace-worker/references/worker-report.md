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

## Self Check
- scope: single-file | cross-module | architecture-level
- complexity: ok | concern
- verification: ok | concern
- tests: ok | concern
- observability: ok | concern
- notes:
  - only include when there is a real concern or tradeoff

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

The worker report does not maintain `progress.md`. PM updates the progress view after reading the report.
