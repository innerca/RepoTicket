# Progress Log Contract

Keep the control surface small. It is not a project wiki.

Recommended structure:

```text
docs/execution/
  progress.md
  tasks/
  reports/
  acceptance/
```

Suggested content for `progress.md`:

```md
## 2026-05-10 21:10 WORK-001 pm
event: created
work_type: feature
summary: packet created for latest page cleanup

## 2026-05-10 21:30 WORK-001 pm
event: sent_to_worker
summary: revision 1 assigned

## 2026-05-10 22:10 WORK-001 pm
event: in_review
summary: worker report received

## 2026-05-10 22:25 WORK-001 pm
event: accepted
summary: review passed
```

Rules:

- only PM or reviewer appends status events
- worker does not edit `progress.md`
- use task files, reports, and acceptance notes for detail
- use `progress.md` for state transitions only
- do not delete or rewrite old events
- infer current state from the latest valid event for a work item
