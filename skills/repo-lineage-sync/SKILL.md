---
name: repo-lineage-sync
description: Process for catching a threeal repo up with changes its lineage parent made since the last sync — where to start, how to pick and port each change, and when the sync is done. TRIGGER - asked to sync, catch up, or bring a repo in line with its parent, or to port the parent's recent changes into a child repo.
---

Which repo is the parent, and what must stay uniform with it, come from `repo-lineage-uniformity`. Issues and PRs opened along the way follow `github-writing-conventions`.

## Starting

Compare the child with the parent's current `main`, and read the parent's issues and PRs since the last sync. Include drift from before the parent's latest release too, not just changes after it.

Lead with the changes that can be ported first and why they can go first, not a full inventory of every gap.
Why: each round is decided against the child's real state, so an up-front inventory goes stale once the first round merges.

## Each Round

Port in rounds until the child matches the parent. In each round, find every change that's valid on the child's current `main`, and propose them together. A change that needs another one waits until that one is merged, so look again after each merge for changes it made valid.

Suggest working on a round's changes in parallel, as `git-worktree-conventions` describes. If the user declines, port them one at a time.

Pick a round's changes by what they actually depend on in the child:

- Treat the parent's order as a starting guess, not proof. Check prerequisites against the child's real state — e.g. `pnpm why` for what pulls a package in — rather than reasoning about what probably does.
- Among changes that don't depend on each other, put first the ones that are easiest to merge and that shrink or simplify what later steps have to touch, such as removing a file later changes would otherwise have to keep in step, or adopting a convention later changes are written against.
  Why: porting those first leaves every later PR less to think about and less to update, while the parent's order carries no such benefit.
- Scope each PR by `github-writing-conventions`'s single-objective rule, even when the parent bundled several changes into one: a change the port can't land without stays in its PR, while cleanup an upgrade leaves unused becomes a follow-up.
- Skip the parent's intermediate steps when only the end state matters, such as going straight from tsup to Rolldown without the parent's tsdown step.
- Changes that touch the same files can still share a round. Say which PRs will need a rebase, and suggest a merge order. When two changes are tiny and edit the same few lines, port them in turn instead.

Before porting, judge whether the parent's pattern actually fits the child. If it doesn't, say why and suggest what to do instead. For a change to a starter README's "Make the template yours" step, judge each entry by `starter-readme-conventions` rather than copying it.

Open an issue only when the parent had one for the change; otherwise go straight to a PR.

- One child issue can cover several related parent issues, or one parent issue can be split across several.
- When the parent's issue follows a change from further up the lineage, link the closest issue whose reasoning fits the child. Usually that's the issue where the change started, not the parent's: copy the parent's issue, including that link, and change only repo-specific details, like the current version in a quoted field. When the parent's issue adapts the change with reasoning the child shares, such as an argument that only holds for actions, link the parent's issue instead, and keep the child's to what's specific to it.
  Why: the link puts the reasoning the child relies on one click away. A parent's issue that's mostly a pointer to the ancestor's only adds a click before it, while one that adapts the change holds reasoning the child would otherwise have to restate, and still leads on to the ancestor's.
- Where the parent's reasoning doesn't hold in the child — such as an argument that only makes sense for a template — write the child's own reasoning instead.
- Leave version bumps to Dependabot and Bumpster, as `dependency-conventions` describes, instead of porting them by hand. A bump that neither covers, such as a runner image, gets a PR with no issue behind it that links neither the parent's PR nor the ancestor's.
  Why: a bump stands on its own in each repo, like a Dependabot PR, so a link to where it started leads to no reasoning to follow.

Draft each issue in chat for review, and open it only once approved. Then implement each change on its own new branch made from the latest `main`, and stop there for review.

## Finishing

Pull both repos and diff everything again. Report the sync as done only when every remaining difference is deliberate to the child (its own application code, CI tests, README, and similar), a dependency version, or a challenge the child implemented ahead of its parent, still open there.
