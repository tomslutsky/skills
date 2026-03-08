# GitButler CLI Command Reference

Complete reference for the `but` CLI. All commands accept `--json` / `-j` for structured output.

## Table of Contents

1. [Setup](#setup)
2. [Status and Inspection](#status-and-inspection)
3. [Branching](#branching)
4. [Committing](#committing)
5. [Staging](#staging)
6. [Rubbing](#rubbing)
7. [Editing](#editing)
8. [Remote Operations](#remote-operations)
9. [Conflict Resolution](#conflict-resolution)
10. [Operations Log](#operations-log)
11. [Configuration](#configuration)
12. [AI Features](#ai-features)

---

## Setup

| Command | Description |
|---|---|
| `but setup` | Initialize GitButler in the current git repo |
| `but teardown` | Remove GitButler management, revert to vanilla git |

Running most `but` commands in an uninitialized repo will offer to set up automatically if the terminal is interactive.

---

## Status and Inspection

| Command | Description |
|---|---|
| `but status` | Show workspace: unassigned changes, applied branches, commits |
| `but status -f` / `--files` | Also list files in each commit (with `commit:file` IDs) |
| `but status -v` | Verbose output |
| `but status -u` / `--upstream` | Show upstream commits not yet pulled |
| `but diff` | Human-readable diff of all uncommitted changes |
| `but diff <id>` | Diff a specific file, hunk, branch, or staged area by short code |
| `but show <sha>` | Show details of a specific commit |
| `but show <sha> --json` | Structured commit data (author, date, message, files, changeId) |

### Short code identifiers

`but status` output assigns short codes to everything:

- `zz` — always refers to the unassigned changes area
- `g0`, `h0`, ... — individual file changes (unassigned or staged)
- `us`, `bo`, `li`, ... — branch short codes (2 chars from branch name)
- `da`, `fd`, ... — commit SHA prefixes
- `da:0`, `da:1`, ... — files within a commit (visible with `but status -f`)

These can be used interchangeably with full paths/SHAs in most commands.

---

## Branching

| Command | Description |
|---|---|
| `but branch` | List all branches (applied first, then unapplied, sorted by recency) |
| `but branch list [filter]` | Filter branches by partial name match |
| `but branch list --all` | Show all branches (default truncates at 20) |
| `but branch new <name>` | Create a new parallel (independent) branch |
| `but branch new -a <parent> <name>` | Create a stacked branch on top of `<parent>` |
| `but branch show <branch>` | Show commits on branch ahead of target |
| `but branch show <branch> -f` | Also show files modified per commit |
| `but branch show <branch> -r` | Show PR/MR info if one is open |
| `but branch show <branch> --ai` | AI-generated summary of the branch's changes |
| `but branch apply <branch>` | Apply (enable) a branch to the workspace |
| `but branch unapply <branch>` | Remove a branch from the workspace (keeps commits) |
| `but branch delete <branch>` | Delete a branch |

---

## Committing

| Command | Description |
|---|---|
| `but commit -m "msg"` | Commit all changes (staged + unassigned) to the active branch |
| `but commit -m "msg" <branch>` | Commit to a specific branch (required when multiple are active) |
| `but commit -o -m "msg" <branch>` | Commit ONLY changes staged to this branch (`--only`) |
| `but commit -p <ids> -m "msg" <branch>` | Commit only specific files/hunks (`--changes`) |
| `but commit --ai [branch]` | Auto-generate commit message from diff |
| `but commit empty --after <sha>` | Insert a blank commit after the specified commit (for splitting) |

### File specifiers for `-p` / `--changes`

- By short code: `-p g0,h0,i0`
- Space-separated: `--changes g0 h0 i0`
- By path: `-p app/models/user.rb`
- By range: `-p g0-j0`

---

## Staging

| Command | Description |
|---|---|
| `but stage <file-ids> <branch>` | Assign file changes to a branch for later commit |
| `but stage <range> <branch>` | Assign a range of files (e.g., `g0-j0`) |

Staging in GitButler is assigning changes to a branch. Unlike `git add`, you specify which branch owns the changes. Use `but rub <id> zz` to unassign.

---

## Rubbing

`but rub <source> <target>` — the universal command for moving changes around.

### Source and Target Combinations

| Source | Target | Operation |
|---|---|---|
| File/hunk ID (e.g., `h0`) | Branch ID (e.g., `us`) | Stage file to branch |
| File/hunk ID | Commit SHA (e.g., `da42`) | Amend commit with file changes |
| File/hunk ID | `zz` | Unassign file (move to unstaged) |
| `zz` (all unstaged) | Commit SHA | Amend commit with all unstaged changes |
| Commit SHA | Commit SHA | Squash first commit into second |
| Commit SHA | Branch ID | Move commit to another branch |
| Commit SHA | `zz` | Uncommit (changes return to unstaged) |
| Commit file ID (e.g., `08:3`) | Commit SHA | Move specific file from one commit to another |

### Squash with AI message

```bash
but squash --ai <commit1> <commit2>
```

Squashes and uses AI to merge the commit messages intelligently.

---

## Editing

| Command | Description |
|---|---|
| `but reword <sha>` | Edit commit message (opens `$EDITOR`) |
| `but reword -m "new msg" <sha>` | Replace commit message inline (no editor) |
| `but reword -m "new-name" <branch-id>` | Rename a branch |

---

## Remote Operations

| Command | Description |
|---|---|
| `but push [branch]` | Push branch to remote (pushes all if unspecified with single branch) |
| `but push -d [branch]` | Dry-run: show what would be pushed |
| `but pull` | Fetch upstream + rebase all active branches onto new base |
| `but pull --check` | Preview what pull would do without applying |
| `but pr [branch]` | Create or update a pull request (pushes first if needed) |

For stacked branches, `but pr` creates the correct PR chain (base PR targets `main`, stacked PR targets base branch).

### Forge Authentication

| Command | Description |
|---|---|
| `but config forge` | View current forge settings |
| `but config forge auth` | Set up authentication (OAuth device flow, PAT, or GitHub Enterprise) |

---

## Conflict Resolution

| Command | Description |
|---|---|
| `but resolve` | Enter resolution mode / advance to next step |
| `but resolve <sha>` | Resolve a specific conflicted commit |
| `but resolve finish` | Finalize resolution after editing files |
| `but resolve cancel` | Abort resolution and return to previous state |

Conflicted commits show as `◐` in `but status`. Conflicts use zdiff3 format with `<<<<<<`, `||||||` (ancestor), `======`, `>>>>>>` markers.

---

## Operations Log

| Command | Description |
|---|---|
| `but undo` | Undo the last operation |
| `but oplog` | View full operations history |
| `but oplog restore <snapshot-id>` | Restore workspace to a previous snapshot |
| `but oplog restore -f <snapshot-id>` | Force restore (even if it modifies working directory) |
| `but oplog snapshot` | Manually create a restore point |

Restoring creates its own snapshot first, so you can always undo a restore.

---

## Configuration

| Command | Description |
|---|---|
| `but config` | Show all configuration |
| `but config target` | View/change target branch |
| `but config target <branch>` | Set the target branch |
| `but config user` | View user settings (name, email, editor) |
| `but config user set name "Name"` | Set user name |
| `but config user set email "email"` | Set user email |
| `but config user set --global email "email"` | Set globally |
| `but alias` | List all aliases |
| `but alias add <alias> <expansion>` | Create a local alias |
| `but alias add -g <alias> <expansion>` | Create a global alias |
| `but gui` | Open the GitButler desktop GUI for the current project |

---

## AI Features

| Command | Description |
|---|---|
| `but commit --ai` | Generate commit message from diff |
| `but squash --ai <c1> <c2>` | Squash with AI-merged commit message |
| `but branch show --ai <branch>` | AI summary of branch changes |
| `but skill install` | Install GitButler skill for AI agents (Claude Code, Codex, etc.) |
