---
name: github-release-conventions
description: Conventions for GitHub releases — whether a change warrants one, creating it as a draft, title, tag, and release notes format. TRIGGER - deciding whether a change warrants a release, about to push a release tag, run `gh release create` or `gh release edit`, or otherwise create or publish a GitHub release.
---

## Deciding Whether to Release

Release only when something the repo ships to its users changed:

- A template ships itself — its files, tooling and setup — to derived projects, so a tooling-only change such as a new lint rule or a reordered pre-commit hook warrants a release.
- Any other repo, such as a library, app or action, ships what it exports or outputs, so a tooling-only change gets no release of its own and waits for the next release that changes what's published.

Each repo decides for itself, so catching a repo up with a release of its parent in the `repo-lineage-uniformity` graph doesn't warrant a release of its own unless what it ships changed.
Why: a release with nothing new for its users only adds noise to a version history that's supposed to track what they get.

Before recommending a release, check every dependency and tool against its latest version, looked up as `dependency-conventions` describes — `pnpm outdated` or the ecosystem's equivalent, the GitHub Actions in workflows, the Node.js version, and the `packageManager` field — and list whatever is behind alongside the recommendation, so the user can update or skip each one first.
Why: skipping an update for a release is the user's call, but only once they know it's outstanding, and Dependabot's open PRs can't tell them: they lag behind new releases and never cover what Dependabot can't bump, like Node.js and pnpm.

Once the direct dependencies are current, refresh the lockfile with the package manager's in-range update — `pnpm update`, `cargo update`, or the ecosystem's equivalent — so transitive dependencies move to the newest versions their ranges allow without changing any declared range.
Why: the check above covers only what's declared, and Dependabot bumps only direct dependencies, so a transitive one stays at whatever version was first locked until something depending on it is bumped.
Wait until every direct bump, Dependabot's or Bumpster's, has merged; run before that, the update also raises the direct dependencies' ranges in the manifest, overlapping PRs Dependabot is about to open.
Open the refresh straight as a PR titled "Refresh the lockfile", without an issue first, on a branch named as `git-branch-conventions` describes for recurring work, and list in its body each transitive dependency whose version changed.

## Creating the Release

Leave every release as a draft, and let the user publish it.
Why: publishing is the user's sign-off, like merging a PR — a published release can't be fixed once releases are immutable, and publishing can start workflows such as one publishing a package.

Set only the title and release notes; anything else on the release is left to the user when they publish it.

When the repo has a workflow that creates a draft release on a tag push, push the signed tag, wait for that workflow to create the draft, then fill it in, replacing its generated notes:

```
gh release edit v1.2.3 --title "Version 1.2.3" --notes-file notes.md
```

Otherwise, create the draft directly:

```
gh release create v1.2.3 --verify-tag --draft --title "Version 1.2.3" --notes-file notes.md
```

## Title and Tag

Title a release `Version X.Y.Z`, for tag `vX.Y.Z` — or `X.Y.Z` where the ecosystem's convention is to tag without the prefix, such as a Swift package.
Why: a tag that breaks its ecosystem's convention stands out from the packages around it; SwiftPM accepts `v1.2.3`, but Swift packages are tagged `1.2.3`, while Go modules require the `v`.

Create the tag as a signed annotated tag whose message is the same `Version X.Y.Z` as the release title — see `git-tag-conventions` for how to sign it.

## Release Notes

```
## What's Changed

### Breaking Changes

- **Label** — what users must change, and why ...

### New Features

- **Label** — the action now ...

### Improvements

- **Label** — ... is now ..., so ...

### Bug Fixes

- **Label** — ... no longer ...

### Dependency Updates

- `package` bumped to 1.2.3

### Development Changes

- **Label** — the bundler is now ...

**Full Changelog**: https://github.com/<owner>/<repo>/compare/v1.2.2...v1.2.3
```

Omit any `###` section with nothing in it.

Write every entry except dependency bumps as a short bold label naming the change, an em dash, then a present-tense description of how things behave now and, when it isn't obvious, what that means for the reader.

Describe what changed in the repo and what it means for someone using it, never what derived or child projects have to do to catch up, even in a template's breaking changes. The rest of the lineage process stays out too, as `github-writing-conventions` describes for issues and PRs.
Why: a template's reader uses it or started a project from it, while keeping other repos in sync with it matters only to the maintainer.

- Correct: `**Linting** — Oxlint replaces ESLint, so rules are now configured in its own config file.`
- Incorrect: `**Linting** — Oxlint replaces ESLint, so projects following the template need to move their rules over.`

Put a fixed defect under `Bug Fixes`, never `Improvements`, so a patch release shows what it fixed and a minor release shows whether it's worth upgrading for.

List only shipped dependencies under `Dependency Updates`. Tooling changes that don't reach users — bundler, CI, lint rules, devDependency bumps — go under `Development Changes`, which never on its own warrants a release (see Deciding Whether to Release above).
