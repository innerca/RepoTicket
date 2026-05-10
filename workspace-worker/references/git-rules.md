# Git And Workspace Rules

Default operating rules:

- work on the branch named in the task packet when one is provided
- do not revert unrelated user changes
- do not clean the worktree with destructive commands
- do not assume a dirty file belongs to your task
- mention the observed repo state in the worker report when it affected execution

Recommended branch pattern:

- `main` for stable history
- `dev` for integration
- `task/WORK-###-short-slug` for bounded execution work

If the current branch or worktree state conflicts with the packet, block and report it.
