# Parallel Git Worktrees with Claude Code

## What This Solves

You want to build multiple features in parallel without them breaking each other. Worktrees let you have separate folders, each on a different branch, each with its own Claude session. Allowing you to work on numerous features in paralell. 

---

## The Flow

1. **Build MVP on main** — Get a stable foundation working (basic structure, some features)
2. **Create worktrees for new features** — Each worktree is a copy of main on a new branch
3. **Claude builds in the worktree** — It sees your existing code and extends it
4. **Merge back to main when done** — Delete the worktree

---

## Quick Git Primer (If You Only Know add/commit/push)

**Branches** are parallel versions of your code:
```bash
git checkout -b feature/indexer  # Create and switch to new branch
git checkout main                 # Switch back to main
```

**Worktrees** give each branch its own folder:
```bash
git worktree add ../my-feature -b feature/name
# Now ../my-feature/ is a full copy of your repo on that branch
```

---

## Practical Setup

Starting point: You have a working project on main.

```bash
# You're in ~/projects/my-app on main branch

# Create worktrees for parallel work
git worktree add ../my-app-feature-a -b feature/a
git worktree add ../my-app-feature-b -b feature/b

# Result:
# ~/projects/my-app/           <- main (stable)
# ~/projects/my-app-feature-a/ <- copy of main, for feature A
# ~/projects/my-app-feature-b/ <- copy of main, for feature B
```

Each folder is independent. Run Claude in each:

```bash
# Terminal 1
cd ~/projects/my-app-feature-a && claude

# Terminal 2  
cd ~/projects/my-app-feature-b && claude
```

---

## How Claude Knows What to Do

When you create a worktree, it contains **all your existing code**. Claude reads it and builds on top of it.

You don't need special setup files. Just tell Claude:
- What feature to build
- What already exists (so it extends, not replaces)
- What not to touch (if relevant)

**Example first message:**
```
I'm building [FEATURE] in this repo.

Existing code:
- API in /src/api/ — add new endpoints here
- DB schema in /src/db/schema.ts — add tables, don't remove existing ones
- Frontend in /src/frontend/ — don't touch

Build [FEATURE] following the existing patterns.
```

Claude sees the codebase, follows its conventions, and adds rather than overwrites.

---

## Merging Back

When the feature is done:

```bash
cd ~/projects/my-app          # Go to main
git merge feature/a           # Merge the feature branch
git push

# Clean up
git worktree remove ../my-app-feature-a
git branch -d feature/a
```

Merges are clean when Claude **adds files** rather than rewriting existing ones.

---

## Shell Aliases (Optional)

Add to ~/.zshrc or ~/.bashrc for quick switching:

```bash
alias za="cd ~/projects/my-app && echo '-> main'"
alias zb="cd ~/projects/my-app-feature-a && echo '-> feature-a'"
alias zc="cd ~/projects/my-app-feature-b && echo '-> feature-b'"
```

---

## When to Use This

**Good fit:**
- Building 2+ independent features in parallel
- Features touch different parts of the codebase
- You want isolation (broken feature A doesn't affect feature B)

**Not needed:**
- Small projects where serial work is fine
- Features that heavily overlap in the same files
- You prefer simplicity over speed

---

## Simple Start: Main + Experimental

If full parallelism feels like overkill, try two worktrees:

```bash
git worktree add ../my-app-experimental -b experimental
```

- **main**: Stable, safe changes
- **experimental**: Risky features, let Claude go wild

If experimental works -> merge. If it's a mess -> delete and start fresh.

---

## Example: EVM Data Tool

This is one way to use worktrees, not the only way.

```bash
# MVP done on main: basic API, database connection, simple frontend

# Create worktrees for parallel features
git worktree add ../evm-tool-indexer -b feature/indexer
git worktree add ../evm-tool-api -b feature/api

# Terminal 1: Claude builds the event indexer
# Terminal 2: Claude builds the REST API

# Both start from the same stable MVP
# Both extend without breaking each other
# Merge each when done
```

---

## Quick Reference

```bash
# Create worktree
git worktree add <path> -b <branch-name>

# List worktrees
git worktree list

# Remove worktree
git worktree remove <path>

# Merge feature to main
git checkout main
git merge <branch-name>

# Delete branch after merge
git branch -d <branch-name>
```

---

## Summary

1. **Start with stable main** — MVP or working foundation
2. **Worktrees are copies** — Claude sees your existing code and extends it
3. **Tell Claude what exists** — So it adds rather than replaces
4. **Merge when done** — Clean if features touch different files
5. **Start simple** — Try main + experimental before going full parallel