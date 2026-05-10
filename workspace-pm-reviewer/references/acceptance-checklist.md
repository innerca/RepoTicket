# Acceptance Checklist

Reject or rework when any of these are true:

- the worker changed files outside `write_set`
- the claimed result does not match the task goal
- verification is missing, weak, or obviously incomplete
- the worker silently changed scope
- the patch introduces visible UI, behavior, or build regressions
- the worker solved a nearby problem instead of the assigned one
- the worker self-check exposes unresolved concerns that make acceptance unsafe

Accept only when all of these are true:

- the task goal is materially satisfied
- scope stayed inside the packet or was explicitly re-approved
- verification evidence is present
- remaining risks are small and clearly stated
- the result is coherent with existing code and product intent
- the submission quality is acceptable for its scope, not just locally functional

Questions to ask during review:

- What did the worker actually change?
- What user-visible behavior changed?
- What proof exists beyond the worker's claim?
- Is there any hidden cost, regression, or follow-up task?
- Is the change acceptable at this scope: single-file, cross-module, or architecture-level?
