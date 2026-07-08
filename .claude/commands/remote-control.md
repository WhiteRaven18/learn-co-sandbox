---
description: Remote-session control panel — show git/PR/session status and drive common remote actions
argument-hint: "[status | sync | branch <name> | push | help]"
---

# /remote-control

A control panel for driving this repository from a remote Claude Code session
(Claude Code on the web, GitHub Action, mobile/desktop app). It gives you a
single command to inspect session state and run the common "remote" actions
without remembering the individual git incantations.

The invocation argument is: `$ARGUMENTS`

## Behavior

Interpret `$ARGUMENTS` as a subcommand. If it is empty, default to `status`.

### `status` (default)
Report a concise snapshot of the current remote session:
- Current branch, and whether it tracks a remote (`git status -sb`).
- Uncommitted changes, if any (`git status --short`).
- Recent history (`git log --oneline -5`).
- Ahead/behind counts versus the upstream branch.
- Any open pull request for the current branch (via the GitHub MCP tools if
  available — search `ToolSearch` for `pull_request` / `list_pull_requests`).

Present it as a short readable summary, not raw command dumps.

### `sync`
Bring the current branch up to date safely:
1. `git fetch origin <current-branch>` (retry with exponential backoff on
   network errors: 2s, 4s, 8s, 16s).
2. If the working tree is clean, `git pull --ff-only origin <current-branch>`.
3. If it is dirty, stop and report what's uncommitted — do not auto-stash.

### `branch <name>`
Create (or switch to) `<name>` from the current HEAD:
`git checkout -B <name>`. Report the new branch and its base.

### `push`
Push the current branch: `git push -u origin <current-branch>`
(retry with exponential backoff on network errors). Report the result and,
if a PR is open, link to it.

### `help`
Print the list of subcommands above with one line each.

## Notes
- Never push to a branch other than the one the session is working on without
  explicit confirmation.
- Do not open a pull request unless the user explicitly asks for one.
- Prefer the dedicated git and GitHub MCP tools over raw shell where a tool
  fits.
