---
name: git-worktree-conventions
description: Conventions for handling parallel work in one session with long-lived git worktrees — when to use them, how the project directory is laid out, and how a worktree is parked when its branch is done and reused for the next. TRIGGER - parallel work or working on several branches at once comes up, a worktree is mentioned, about to run any `git worktree` command or otherwise make a second checkout of a repo, or working in a project directory whose subfolders are named `alfa`, `bravo`, and so on.
---

## When to Use Worktrees

Use worktrees only for parallel work, and only when the user says so. Suggesting it when work could run in parallel is fine, but if the user declines, continue one branch at a time in a single checkout.
A project that never needs parallel work keeps the usual single checkout.

Never create a worktree as a sibling of the project, like `../<project-name>-<branch>`.
Why: it looks like a separate project, and `<project-name>-<n>` already means something else: a separate clone for a separate session on the same project. Leave those clones alone; the layout below is only for one session handling parallel work.

## Layout

`<project-name>` holds no git itself, only worktrees in subfolders named after the NATO alphabet, in order, and any hidden directory of files for the user to open, shared by all the worktrees:

```
<project-name>/
  .screenshots/  files for the user to open, from every branch
  alfa/          main worktree, on the default branch
  bravo/         worktree for another branch
  charlie/       free worktree, parked with no branch
```

- `alfa` holds the repo and is the source of truth for the project's main state. Keep it on the default branch and clean, and only ever pull it; never work in it. The one exception is running `bumpster`, which needs the default branch: run it as `dependency-conventions` describes, then switch `alfa` back.
- The others are kept for the long run, not removed when their branch is done.
  Why: their build caches and tool setup carry over to the next branch, while a new worktree starts empty, which can cost minutes on a project with a heavy build.

## Taking a Worktree for a Branch

A worktree is free when it's parked: detached, with no branch checked out. One with a branch checked out is still in use.

Reuse a free worktree before making another, and create only as many as the parallel work needs. Either way, start new work from the latest default branch, named as `git-branch-conventions` describes:

- Reusing a free one, after `git fetch`: `git switch --no-track -c <branch> origin/<default-branch>`
- Creating one, from `alfa` after `git fetch`: `git worktree add --no-track -b <branch> ../bravo origin/<default-branch>`

After creating a worktree, copy over from `alfa` the files git doesn't track that the project needs locally, like `.env` or local settings, but not build output or installed dependencies.

## Parking a Worktree

Once a worktree's branch is pushed and nothing is left to do on it, park the worktree, even while its PR waits to merge: after `git fetch`, `git switch --detach origin/<default-branch>`.
Why: git refuses to delete a branch that a worktree has checked out, and a worktree left on a finished branch looks the same as one still in progress. Parking with no branch, rather than on one reserved for each worktree, leaves no extra branch to keep up to date or push by mistake.

Once the PR merges, its local branch can be deleted.

An open PR that later needs a rebase or a fix goes to any free worktree, not necessarily the one it came from: check out its branch again there, and park the worktree again when done.

## Switching a Project to This Layout

When the repo sits directly in `<project-name>`, move all its contents, including `.git` and other hidden files, into `<project-name>/alfa`. Keep `<project-name>` itself in place, since the session is running there.
The checkout's builds, caches, and editor state start fresh once, as in any new checkout.

If the checkout has uncommitted changes, ask the user what to do with them before moving anything, since `alfa` has to be clean. If it's on another branch, switch `alfa` to the default branch after the move, and give that branch its own worktree if it still has work left.
