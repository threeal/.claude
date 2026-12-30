---
name: dependency-conventions
description: Conventions for choosing and bumping the version of a dependency or tool, in any ecosystem. TRIGGER - about to run `bumpster`, or to add, change, or bump a versioned dependency or tool anywhere — a manifest dependency, the `packageManager` field, a GitHub Action tag in a workflow, a toolchain version, or similar.
---

## Use the Latest Version

Always use the latest stable version of a dependency whenever possible, and raise the declared minimum to it — e.g. `^1.1.2`, not `^1.1.0`, once 1.1.2 is out.
Why: a declared minimum is a compatibility promise, and CI only ever tests the version in the lockfile, which is the latest. A lower floor promises support for versions nothing checks — backward-compatibility work taken on before anyone needs it. Raising the floor only drops versions below it, and package managers already resolve to the newest compatible version, so the cost to a consumer shows up only when one is genuinely stuck on an older version. Dependabot's `versioning-strategy: increase` follows the same reasoning: raising the minimum changes nothing about what `^` allows above it, but rejects anything older than the latest outright. Cargo doesn't accept `increase`, only `auto` and `lockfile-only`, and its default raises a requirement only when the new version falls outside it, so Dependabot moves only the lockfile and the floor has to be raised by hand.

Write the full version even where a shorter form is accepted: `"4.6.7"`, as `cargo add` writes it, not `"4"`.
Why: a shortened requirement looks current but declares a floor at its omitted zeros — Cargo reads `"4"` as 4.0.0 and `"1.1"` as 1.1.0.

Look up the latest version from its source — the package registry, the Action's releases, the toolchain's release page — at the time of the change. Never copy it from another repo, an older lockfile, or memory.
Why: Dependabot opens and merges its PRs per repo on its own schedule, so a version found in another repo, even a lineage parent, only says when that repo's last bump was merged, not what's current or agreed on.

This applies to anything with a version, not just npm packages: the `packageManager` field, GitHub Action tags, toolchain versions, and so on.

"Whenever possible" leaves room for real constraints:

- A release still inside pnpm's `minimumReleaseAge` window or Dependabot's cooldown isn't available yet.
- A peer dependency or an incompatible change can hold a package back.
- An action that installs tools from manifests bundled with its own releases, like `taiki-e/install-action`, follows its major tag (`@v2`) instead of an exact version. Its releases are mostly manifest updates for unrelated tools, so an exact pin freezes the installed tools and turns each of those releases into a Dependabot PR, while the major tag keeps the installed tools themselves at their latest version.

Lower a floor only when a real consumer — another project, or someone else — is blocked by it, and then keep it there deliberately. Outside that and the constraints above, treat the latest-version rule as absolute.

## Bumping a Version

Never write a standalone version bump by hand when Dependabot or Bumpster covers it:

- Leave what Dependabot covers in the repo, such as manifest dependencies and Action tags, to Dependabot.
- Bump what [Bumpster](https://github.com/threeal/bumpster) covers, such as Node.js, pnpm, Go, and dprint plugins, by running it. It opens a PR per bump, with no need to ask first.

Why: both already open these PRs, with the lockfile updated, so a hand-written bump only duplicates one.

Bump by hand only what neither covers, such as a runner image. A version change that another change can't land without, like adding a new dependency, stays in that change's PR.

### Running Bumpster

Run it on a clean working tree, checked with `git status` first, since `--yes` discards uncommitted changes. Under the `git-worktree-conventions` layout, run it from `alfa`, since it needs the default branch.

```sh
GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=gpg.program GIT_CONFIG_VALUE_0="$HOME/.claude/gpg-no-prompt" bumpster --yes -s -S
```

This bumps every outdated tool and signs the commits; to bump only one, name it, as in `bumpster node --yes -s -S`. The variables point git at the signing wrapper, so a locked key fails instead of hanging; when it does, follow `git-commit-conventions`.

Afterwards:

- Switch back to the branch the checkout was on, since Bumpster ends on the last bump's branch.
- Assign the user to each PR it opened with `gh pr edit <number> --add-assignee @me`, since Bumpster doesn't.
