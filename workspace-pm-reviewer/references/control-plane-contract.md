# Progress View Contract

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
| Work Item | Type | Progress | Notes |
| --- | --- | --- | --- |
| WORK-001 | feature | doing | revision 1 assigned |
| WORK-002 | bugfix | in_review | worker report received |
| WORK-003 | docs | blocked | waiting for user input |
```

Rules:

- only PM or reviewer updates progress
- worker does not edit `progress.md`
- use task files, reports, and acceptance notes for detail
- keep `progress.md` readable at a glance
- do not turn it into a second version-control system
