---
name: git-branch-conventions
description: Starting work on a git branch — assigning the issue it implements, and choosing the branch's base and name. TRIGGER - about to start implementing a change meant for its own PR, create a branch with `git checkout -b`, `git switch -c`, or `git branch`, or otherwise pick a branch's base or name.
---

## Assigning the Issue

When starting to implement an issue, assign the user to it with `gh issue edit <number> --add-assignee @me`. Being asked to implement it is permission enough, so don't ask separately.
Why: the user runs several sessions at once, and the assignee is what shows on GitHub that an issue is taken before its PR exists.

- Check the current assignees first. If there are any, even the user, another session or person may be working on the issue, so say so and ask before going on, unless this session made the assignment.
- Never assign an issue only because it was opened or discussed.
- If work stops without a PR, remove the assignment with `--remove-assignee @me`.

## Base

Start new work from the latest default branch, not from whatever branch is checked out. That's often the previous PR's branch, left behind while that PR is still unmerged.

When the work builds on an unmerged PR, do one of two things:

- implement it against the default branch alone, without that PR's change;
- name the PR it needs, and let the user decide whether to merge that PR first or stack the new work on it.

Stack a branch or PR on another only when the user explicitly says to.
Why: stacking only settles merge order, and pays off only when something has to be built quickly on a dependency that can't merge yet. That's the user's call, not something implied by the dependency being checked out or by the new work using its code.

When the user wants several branches worked on in parallel, see `git-worktree-conventions` for where each one is checked out.

## Naming

Name a branch after the specific change it carries, like a short version of its PR title, not after the topic area it touches.

- Correct: `default-version-to-tag`, for a PR titled "Default the version to a tag such as `latest` when it's not given"
- Incorrect: `version-tags`, for the same PR
- Correct: `bump-setup-pnpm-action-v2.1.0`, for a PR bumping `setup-pnpm-action` to v2.1.0
- Incorrect: `bump-setup-pnpm-action`, for the same PR, since it fits every later bump too

Why: the name outlives the branch, since a merged PR keeps showing `merged … from <branch>` and offers to restore it. A topic name fits later work too, and once reused, `gh pr list --head <branch>` returns unrelated PRs and restoring the old branch collides with the new one.

Work that carries the same change every time it recurs, such as refreshing the lockfile before each release, still needs a name no earlier run used, so add a short random suffix, such as 8 hex characters from `openssl rand -hex 4`: `refresh-lockfile-3f2b9c1e`. Its PR title can stay the same each time.

Don't check whether the name is already taken; a name scoped to one change is unlikely to be reused for another.
