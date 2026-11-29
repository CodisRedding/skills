---
name: 4q-pull-latest
description: Pull latest develop, develop-a, develop-b, develop-c and the submodule pins they record. Use when asked to sync, refresh or pull the develop branches or pins.
---

# Pull latest

Run in the e-covered-mono root. Never touch uncommitted work: a dirty tree, a diverged branch or a branch checked out in another worktree is reported and skipped, never forced.

Show every command and its output to the user, colorized: print each command first as a bold cyan header (`printf '\033[1;36m$ %s\033[0m\n' "<command>"`), then run it with `git -c color.ui=always` so git's own output stays colored. Close each branch with a green `✔` (updated or current), yellow `!` (skipped) or red `✘` (failed) line.

1. `git fetch origin --prune`.
2. For each of `develop`, `develop-a`, `develop-b`, `develop-c`:
   - Current branch: `git merge --ff-only origin/<branch>` (stop and report if the tree is dirty).
   - Checked out in another worktree (`git worktree list`): skip and name the worktree.
   - Otherwise: `git fetch origin <branch>:<branch>` (fast-forward only).
3. Pins: on the current branch run `git submodule sync --recursive && git submodule update --init --recursive`. The pins are the commits the superproject records, so they are *latest* once step 2 has fast-forwarded the branch.
4. Done when every branch is listed as `updated`, `already current` or `skipped (reason)`, and `git submodule status` shows no leading `-` or `+`. Report that table, using the same green/yellow/red statuses.
