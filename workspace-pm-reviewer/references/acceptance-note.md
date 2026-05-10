# Acceptance Note Template

Use one file per reviewed work item, typically under `docs/execution/acceptance/WORK-###-acceptance.md`.

```md
---
task_id: WORK-001
decision: accepted
reviewer: pm
---

## Findings
- concise review findings

## Required Changes
- use only when decision is `rework` or `rejected`

## Final Notes
- residual risks
- follow-up tasks if any
- progress event appended by PM
```

Allowed decisions:

- `accepted`
- `rework`
- `blocked`
- `cancelled`

Do not mark `accepted` if verification is missing.

After writing the acceptance note, append the corresponding event to `progress.md`.
