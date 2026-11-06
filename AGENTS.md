# Agent rules

## Work in your own worktree

- Call `EnterWorktree` before your first edit. Edits to the main checkout are blocked. Other tools: `git worktree add .claude/worktrees/<name> -b <name>` and work there.
- Commit before you stop. At the end of each turn the Stop hook runs `~/.claude/bin/land`: it rebases on `main`, runs the check, and moves `main`. If it fails, fix it and stop again. Never ask the operator before you land.
- The worktree stays for your next turn. `~/.claude/bin/worktrees --clean` removes it later.
- A new worktree has no `node_modules`. Run `~/.claude/bin/link-deps` to link the main checkout's copy; do not run `npm install` there.

## Check

`npm run build:data && npm test && npm run typecheck`
