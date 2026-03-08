---
name: gitbutler-cli
description: "Use the GitButler CLI (`but`) for all git branching, committing, pushing, and PR operations in GitButler-managed repositories. Covers parallel branches, stacked branches, rubbing (moving changes between commits/branches), conflict resolution, and forge integration. Use this skill whenever working in a repo with GitButler, when the user mentions `but`, GitButler, virtual branches, parallel branches, stacking PRs, or when you detect a `gitbutler/workspace` branch. Also use when the user asks to organize changes across multiple branches simultaneously, amend specific earlier commits without interactive rebase, squash or split commits, open stacked PRs, or manage multiple features in the same working directory."
---

# GitButler CLI

Use the `but` command-line tool instead of `git` for all branching, committing, and pushing operations in GitButler-managed repositories.

For a quick command lookup, read `references/command-reference.md` in this skill directory.

## Detecting a GitButler Repo

Before doing any git branching or committing work, check if the repo is GitButler-managed:

```bash
git branch --list 'gitbutler/workspace' 2>/dev/null
```

If this returns a branch name, the repo uses GitButler — use `but` for all write operations. If it returns nothing, fall back to normal `git` commands silently. Never mention GitButler or suggest `but setup` unless the user asks.

## How GitButler Differs from Git

GitButler replaces git's branch-switching model with a workspace model where multiple branches coexist simultaneously. Understanding these concepts is essential:

**Target branch** — The upstream production branch (e.g., `origin/main`). All work is measured relative to it. Everything in your working directory that differs from the target must belong to a branch.

**Workspace** — Your working directory. Unlike git where you check out one branch at a time, GitButler can have multiple branches "applied" to your workspace simultaneously. You never run `git checkout` or `git switch`.

**Parallel branches** — Multiple independent branches active at once. Changes to different files can belong to different branches, all visible in the same working directory.

**Stacked branches** — Dependent branches where one builds on another. They must merge in order. GitButler handles the dependency chain automatically.

**Unassigned changes (`zz`)** — File changes not yet assigned to any branch. The `zz` identifier always refers to this area. Think of it as a holding pen before you decide where changes belong.

**Short codes** — Two-character identifiers shown in `but status` output (e.g., `g0` for a file, `us` for a branch, `da` for a commit prefix). Use these for fast targeting in commands instead of typing full paths or SHAs.

## Use JSON for Programmatic Inspection

When you need to gather information to make decisions (not for showing the user), add `--json` or `-j` to inspection commands. This gives you structured data that's easier to parse:

- `but status --json` — workspace state, branches, files, commits
- `but show --json <sha>` — commit details
- `but branch --json` — all branches with metadata
- `but diff --json` — structured diff

When displaying results *to the user*, use the default human-readable output — it's much nicer to read.

## Command Mapping: What to Use Instead of Git

In a GitButler repo, replace git write commands with their `but` equivalents. Git read-only commands (`git log`, `git show`, `git blame`, `git bisect`) still work fine.

| Instead of | Use |
|---|---|
| `git status` | `but status` (or `but status -f` to see files in commits) |
| `git diff` | `but diff` |
| `git checkout -b <name>` | `but branch new <name>` |
| `git add` + `git commit` | `but commit -m "msg" [branch]` |
| `git add <files>` | `but stage <file-ids> <branch>` |
| `git push` | `but push [branch]` |
| `git pull --rebase` | `but pull` |
| `gh pr create` | `but pr [branch]` |
| `git stash` | Not needed — unassigned changes persist naturally |
| `git rebase -i` (squash/amend/reorder) | `but rub` (see below) |

## Branching

Create parallel branches (independent) or stacked branches (dependent):

```bash
# New independent branch
but branch new feature-auth

# New branch stacked on an existing one
but branch new -a feature-auth feature-auth-tests

# List all branches
but branch

# Filter branches by name
but branch list auth

# Show branch details (commits, files, PR info)
but branch show feature-auth

# Delete a branch
but branch delete feature-auth

# Rename a branch
but reword -m new-name <branch-short-code>
```

When you have multiple applied branches and run a command that needs a target, specify the branch by name or short code. If you don't, `but` will prompt interactively (which won't work in a non-interactive agent context — so always specify the target explicitly).

## Committing

The default behavior of `but commit` is to include ALL uncommitted changes (both staged and unassigned) in the commit. This is different from git where you must `git add` first.

```bash
# Commit everything to the only active branch
but commit -m "add auth middleware"

# Commit everything to a specific branch (when multiple are active)
but commit -m "add auth middleware" feature-auth

# Stage specific files to a branch first, then commit only those
but stage g0,h0 feature-auth
but commit -o -m "add auth middleware" feature-auth

# Or commit specific files directly without staging first
but commit -p g0,h0 -m "add auth middleware" feature-auth

# Auto-generate commit message with AI
but commit --ai feature-auth
```

The `-o` / `--only` flag means "only commit what's staged to this branch". Without it, unassigned changes are included too.

File identifiers (`g0`, `h0`, etc.) come from `but status` output. You can also use file paths, ranges (`g0-j0`), or comma-separated lists (`g0,h0,i0`).

## Rubbing — Moving Changes Around

`but rub` is the most powerful command. It combines any two things — files, commits, branches, or the unassigned area — to perform operations that would require `git rebase -i`, `git commit --amend`, `git cherry-pick`, or multi-step workarounds in vanilla git.

The syntax is always: `but rub <source> <target>`

### What you can rub together

**Amend a commit** — rub a file change into an existing commit:
```bash
# Add the file identified as h0 into commit da42d06
but rub h0 da42d06
```

**Squash commits** — rub one commit into another:
```bash
# Absorb commit 0fa2965 into commit 080a970
but rub 0f 08
```

**Uncommit** — rub a commit back to unassigned (`zz`):
```bash
but rub 0f zz
```

**Move a commit to another branch** — rub a commit onto a branch:
```bash
but rub 0f liked-tweets
```

**Move a file between commits** — use the `commit:file` syntax from `but status -f`:
```bash
# Move file 08:3 from one commit into commit 2e
but rub 08:3 2e
```

**Unassign a staged file** — rub it back to `zz`:
```bash
but rub h0 zz
```

Note: `but stage <file> <branch>` and `but rub <file> <branch>` do the same thing for file→branch assignment. Use whichever reads more naturally for the operation.

### Splitting a commit

1. Insert a blank commit: `but commit empty --after <sha>`
2. Move files into the blank commit: `but rub <commit:file-id> <new-commit-sha>`
3. Reword the new commit: `but reword -m "new message" <new-sha>`

After squashing, consider rewording the result since it concatenates both messages.

## Editing Commits and Branches

```bash
# Reword a commit message inline (always use -m in agent context to avoid opening an editor)
but reword -m "better message" <sha>

# Rename a branch
but reword -m new-branch-name <branch-short-code>
```

Running `but` with no arguments defaults to `but status`. You can change this default with `but alias`.

## Pulling and Updating the Base

GitButler tracks how many new commits have landed on your target branch (upstream). When you want to incorporate them:

```bash
# Check what would happen (safe, read-only)
but pull --check

# Actually pull and rebase all active branches onto the new base
but pull
```

After `but pull`, branches are rebased onto the new base. Some commits may end up in a conflicted state — that's OK, GitButler doesn't block on conflicts like git does. See the next section.

## Conflict Resolution

After a pull or rebase operation, some commits may be marked as conflicted (`◐` in status). Conflicts don't block your entire workflow — you can deal with them one at a time, in any order.

```bash
# Enter resolution mode (finds conflicted commits, checks out conflict markers)
but resolve

# After editing files to resolve conflicts:
but resolve finish

# Or abort:
but resolve cancel
```

The flow is: `but resolve` → edit files to fix `<<<<<<`/`>>>>>>`/`||||||` markers → `but resolve` again (or `but resolve finish`). Resolving one commit may cascade and fix or introduce conflicts in commits above it.

## Operations Log — Your Safety Net

GitButler logs every operation. If anything goes wrong, you can undo or restore to any previous state.

```bash
# Undo the last operation
but undo

# View the full operations log
but oplog

# Restore to a specific point in history
but oplog restore <snapshot-id>

# Manually create a snapshot before a risky operation
but oplog snapshot
```

Before doing anything destructive or complex (large rubbing operations, conflict resolution), consider taking a snapshot first. Restoring is always safe — it creates its own snapshot before restoring, so you can undo the undo.

## Pushing and Pull Requests

```bash
# Push a specific branch
but push feature-auth

# Push with dry-run to see what would happen
but push -d feature-auth

# Open a PR (pushes first if needed)
but pr feature-auth
```

For stacked branches, `but pr` sets up the review chain correctly — the base branch's PR targets `main`, and the stacked branch's PR targets the base branch.

If forge authentication isn't set up, run `but config forge auth` and follow the prompts (OAuth device flow, PAT, or GitHub Enterprise).

## AI Features

Several commands accept `--ai` to use AI for generation:

- `but commit --ai` — generate a commit message from the diff
- `but squash --ai` — intelligently combine messages after squashing
- `but branch show --ai <branch>` — get an AI summary of what a branch does

## Things to Avoid

- **Never** use `git commit`, `git checkout -b`, `git switch`, `git push`, `git pull`, `git rebase`, `git merge`, or `git stash` in a GitButler repo — these will conflict with GitButler's workspace model
- **Never** run `but setup` or `but teardown` without the user explicitly asking
- **Never** use interactive flags (`-i`) — they require TTY input that agents can't provide
- **Always** pass `-m "message"` to `but reword` and `but commit` — without it, these commands open an editor which blocks in non-interactive contexts
- **Do** use git read-only commands freely: `git log`, `git show`, `git blame`, `git bisect`, `git diff` all work fine alongside `but`
- When targeting a branch or commit in a multi-branch workspace, **always specify the target explicitly** rather than relying on interactive prompts
