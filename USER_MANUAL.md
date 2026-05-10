# User Manual

This manual explains how to run the two-skill workflow in a real repository without overengineering it.

## What This System Is

This is a human-confirmed, repository-driven collaboration pattern for two models working in the same codebase:

- one model behaves like a PM and reviewer
- one model behaves like a constrained worker

It is not a scheduler, not a message bus, and not a full autonomous agent system.

In this manual, `task` means a bounded work item. A task can be a `feature`, `bugfix`, `refactor`, `chore`, `docs`, or `review-followup`.

## Core Idea

The repository is the source of truth.

The worker does not need a forwarded chat transcript if the task packet, report, and acceptance note all live in the repo.

That gives you:

- replayable task state
- cleaner handoffs
- lower context leakage
- easier auditing

## Minimal Lifecycle

```mermaid
flowchart LR
    A["User asks for a change"] --> B["PM skill explores and narrows scope"]
    B --> C["PM writes WORK-### packet with work_type"]
    C --> D["Worker reads packet"]
    D --> E["Worker edits code in write_set"]
    E --> F["Worker writes WORK-### report"]
    F --> G["User asks PM skill to review"]
    G --> H{"Decision"}
    H -->|accepted| I["Acceptance note written"]
    H -->|rework same scope| J["PM updates same packet with revision and rework notes"]
    H -->|new scope| K["PM creates follow-up work item"]
    H -->|blocked| L["User or PM resolves blocker"]
    J --> D
    K --> D
    L --> C
```

## Where You Intervene

You should intervene only when judgment is required.

Intervene here:

- to start a new task
- to stop a task that is drifting
- to resolve a blocker
- to make a product decision the repo cannot answer
- to choose whether a rework is worth doing

Do not intervene here unless needed:

- forwarding every message
- narrating every file change
- manually restating task scope if the task packet already says it

Your role is closer to a producer than a courier.

## Recommended Repo Structure

Inside the target project, create:

```text
docs/execution/
  control-plane.md
  tasks/
  reports/
  acceptance/
```

Suggested responsibility split:

- `control-plane.md`: PM only
- `tasks/`: PM only
- `reports/`: Worker only
- `acceptance/`: PM only

## Lifecycle Stages

### 1. Scope

The PM skill reads the repo and the user request, then creates a work item packet.

The work item packet must contain:

- `task_id`
- `work_type`
- title
- `write_set`
- `out_of_scope`
- constraints
- acceptance
- blocker conditions

Suggested `work_type` values:

- `feature`
- `bugfix`
- `refactor`
- `chore`
- `docs`
- `review-followup`

Without those fields, the work item is not ready.

### 2. Execute

The worker reads the packet and acts only inside the assigned `write_set`.

The worker must not:

- redefine the task
- expand the scope silently
- edit PM-owned control files
- claim `done` without verification

### 3. Report

The worker writes a report with:

- files changed
- summary
- verification evidence
- risks
- decisions it cannot make on its own

### 4. Review

The PM skill reviews the result against the original packet, not against the worker's intentions.

The PM checks:

- scope compliance
- correctness
- regressions
- missing evidence
- mismatch between claim and behavior

### 5. Decide

The PM writes one of these outcomes:

- `accepted`
- `rework`
- `blocked`
- `cancelled`

If the result needs more than a tiny local patch, prefer `rework` over silent rescue.

## Rework Loop

When review does not pass, there are only two valid return paths:

1. Same scope, same owner, same intent:
- keep the same `task_id`
- bump a packet revision or append a rework note
- keep the same `write_set` unless explicitly expanded
- send the worker back to implementation

2. New scope, new risk, or different ownership:
- close the current item as `rework` or `blocked`
- create a new follow-up item with a new `task_id`
- define a fresh `write_set` and acceptance

Do not hide major new work inside "small rework".

## Work Item Types

This workflow is not only for product tasks.

Common work item types:

- `feature`: net-new behavior or UI
- `bugfix`: restore intended behavior
- `refactor`: internal cleanup with guarded surface area
- `chore`: mechanical repo maintenance
- `docs`: documentation work
- `review-followup`: changes created directly from failed acceptance or code review

The packet shape stays the same. Only the `work_type` and acceptance emphasis change.

## Reliability Rules

These are the rules that matter most:

1. One task, one owner, one write set.
2. Files outside `write_set` are read-only.
3. No evidence, no completion.
4. PM-owned docs are read-only to the worker.
5. Block on ambiguity instead of guessing.
6. Do not use a half-accepted task as the hidden base for another task.

## Version Management

Keep the git model simple.

Recommended branch pattern:

- `main`: stable
- `dev`: integration
- `task/WORK-###-slug`: per-work-item execution branch

Recommended practice:

- worker runs on a task branch
- PM usually reviews from integration context
- do not let two models edit the same file at the same time
- if file ownership must change, issue a new task packet

If you can afford it, use separate worktrees for PM and worker clients.

## Failure Modes

### Worker expands scope

Symptom:
- extra files changed without approval

Response:
- reject or rework
- rewrite the task packet if the broader scope is actually needed

### PM task packet is vague

Symptom:
- worker asks for intent repeatedly
- different executions produce different interpretations

Response:
- strengthen `write_set`, `out_of_scope`, and acceptance

### Fake completion

Symptom:
- clean summary
- weak or missing verification

Response:
- reject
- require concrete build, test, browser, or screenshot evidence

### Dirty worktree conflict

Symptom:
- worker cannot tell which edits belong to the task

Response:
- stop
- make the base state explicit
- reissue if necessary

## Installation

Install by symlink from the repository root:

```bash
mkdir -p ~/.codex/skills
ln -s "$(pwd)/workspace-pm-reviewer" ~/.codex/skills/workspace-pm-reviewer
ln -s "$(pwd)/workspace-worker" ~/.codex/skills/workspace-worker
```

Or install by copy:

```bash
mkdir -p ~/.codex/skills
cp -R ./workspace-pm-reviewer ~/.codex/skills/
cp -R ./workspace-worker ~/.codex/skills/
```

After installation, restart or reopen Codex so the skill list is refreshed.

You can also ask the worker-side model to install its own skill by reading this repository and following the install section in [README.md](./README.md). That is convenient, but it does not change the control model:

- the worker still reads task packets from the repo
- the worker still reads work item packets from the repo
- the worker still does not own acceptance
- the worker still must stay inside `write_set`

## First Run

1. Open the target repo in client A.
2. Ask the PM skill to inspect the repo and write the first work item packet.
3. Open the same repo in client B.
4. Ask the worker skill to read the packet and execute without expanding scope.
5. When the worker writes a report, return to client A.
6. Ask the PM skill to review and write the acceptance note.

## Operating Advice

Use this setup for:

- bounded frontend changes
- small and medium backend tasks
- repo-local docs and scripts
- work that benefits from explicit acceptance

Do not force it onto:

- very fuzzy research tasks
- multi-repo migrations
- tasks with no clear acceptance signal
- tasks where both models need to co-edit the same surface continuously

## What Good Looks Like

You know the system is working when:

- the worker does not need much restating
- work item packets are short but specific
- reports contain evidence instead of storytelling
- PM reviews find real problems early
- you only step in for decisions, not for transport
