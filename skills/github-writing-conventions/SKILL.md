---
name: github-writing-conventions
description: Conventions for GitHub-facing text — issue and PR scope and narration, screenshots, title casing, cross-repo references, repo descriptions, and repo topics. TRIGGER - about to run `gh issue create`, `gh issue edit`, `gh pr create`, `gh repo edit --description`, `gh repo edit --add-topic`, `gh repo edit --remove-topic`, or otherwise write an issue/PR body, a repo's About description or topics, or a comment referencing another repo's issue/PR, or the plan for an open issue changes from what it describes or settles what it left open.
---

This is on top of `prose-conventions`'s general rules for writing and editing prose.

## Naming vs. Linking References

Backticks name something as an identifier — a repo, an issue/PR, a file — and are fine there whether or not that thing is linkable elsewhere. Whether a reference should also be clickable is a separate choice: match it to whether a click-through is wanted at that point in the text.

An issue or PR link relies on GitHub's autolinking, which fires only on plain text, never inside a code span — so a clickable reference carries no backticks at all, not even around the number. A repo or file string never autolinks, so making one clickable takes an explicit markdown link.

Write each form exactly as the examples below are formatted:

- Naming an issue/PR: `` `threeal/action-starter#1076` ``'s CLAUDE.md implementation replaced...
- Linking an issue/PR, same-repo: fixed by #44
- Linking an issue/PR, cross-repo: fixed by threeal/action-starter#1076, or by the full URL
- Naming a repo: `` `threeal/nodejs-starter` ``'s CLAUDE.md still uses...
- Linking a repo: see [threeal/nodejs-starter](https://github.com/threeal/nodejs-starter)
- Naming a file: `` `src/main.ts` `` handles the entry point
- Linking a file: see [`src/main.ts`](https://github.com/org/repo/blob/main/src/main.ts)

Naming rather than linking an issue/PR fits a possessive phrase, or one already linked once in the same body.

Never link cross-repo with a bare number like #44.
Why: GitHub resolves it against the rendering repo, pointing at whatever issue or PR holds that number there — very likely the wrong thing.

When an issue or PR body mentions something external the repo doesn't already use or reference — a tool, library, language, framework, or plugin, or a config option, spec, or style guide — link it at its first mention in that body to its canonical source: the homepage or repository for a tool, library, language, or framework, and the relevant documentation page for a config option, spec, or guideline. Leave it unlinked when the repo already uses it or its README already links it, and leave later mentions in the same body as plain text.
Why: a reader who doesn't know the thing has to look it up before they can judge the change, and in a repo adopting a new stack, most of what an issue mentions is unfamiliar.

## Leaving the Lineage Process Out

When an issue or PR comes from work under `repo-lineage-uniformity` or `repo-lineage-sync`, explain the change on its own merits — what's wrong and what replaces it — without narrating the lineage process, like "this can be proposed to the parent as a challenge" or "syncing with the parent".
Why: that process lives in Claude's skills, so a public reader doesn't know it and gains nothing from it.

Linking a related issue or PR in another repo, such as the one where the change started, is still fine.

## Scope

Keep an issue or PR to a single objective. Before drafting one, separate what it's for from what came up along the way, and split out every piece that could land on its own, even one the objective depends on: a prerequisite lands first as its own change, and a follow-up lands after. Keep only what can't stand apart from the objective.
Why: each folded-in change makes the issue or PR harder to review, mixes separate reasoning into one description, and ties unrelated changes to one merge.

Touching the same files or coming up at the same time doesn't make a change part of the objective. A runner image bump or a step reordering in the jobs a workflow restructure touches could each land without the restructure, so each is its own issue or PR.

Suggest each split-out piece as its own issue and PR, saying whether it should land before or after the objective.

Give each PR exactly one issue that it closes, opened before the work starts. When work splits into several PRs, each gets its own issue; when the pieces all belong to one issue, they go in one PR instead. Small fixes and dependency bumps need no issue, and the user may allow a PR without one case by case.
Why: an issue closed by several PRs is referenced by only one of them, so the rest land with no issue to read them against.
Suggest opening every issue that's ready together, not one at a time. An issue is ready when what it describes is true of the current default branch; one that depends on a change still in a PR or not implemented yet waits until that change merges.
Example: "Replace ESLint with Oxlint" and "Replace Prettier with Oxfmt" are ready together, since neither needs the other, while "Type-check through Oxlint" waits until Oxlint is merged.

When an existing issue is broader than the PR that closes it, the PR can still close it, or a narrower issue can replace it.

## Issues

Write an issue as narration led by background and rationale — what problem or gap prompted it, what's missing, confusing, or broken, and why that matters. The implementation gets barely any space: a sentence or two near the end, or folded into the closing line.

When the issue adopts a change already tracked in another repo — typically a repo following up on its template — link that repo's issue or PR and don't restate its background or rationale. The narration goes to what's specific to this repo: why the change matters here, or how it differs.
Why: like a PR's closing keyword, the link puts the original reasoning one click away; restating it buries the part only this issue can say.

When the issue hands off a change for a later session to implement, write it as if this session were the one implementing it: carry what this session learned that the next one can't easily recover — what prompted the change, the concrete cases involved, what was already ruled out, and where the change likely lands. Still keep the implementation to what to change and why, leaving the exact wording or code to that session.
Why: the implementing session starts with only the issue, so context left out has to be rediscovered or re-explained by the user, while a spelled-out implementation just gets rewritten once that session sees the code.

Prose is the default shape for that narrative, since most issues are one coherent problem description rather than a set of disjoint facts. Use a bullet list, code block, table, or section header wherever it separates genuinely distinct content more clearly than prose would — ordered steps, a short ranking, a before/after comparison, a snippet. The bar is whether the structure earns its place.

Once an issue is open, leave its body as filed, and don't suggest editing it when the plan changes during the work, such as after a review turns up something the issue missed. The change goes in the PR description, as Pull Requests below describes.
Why: the issue is the record of what was known when it was filed, and the PR is where a change of plan gets explained, so a reviewer reads one against the other.

Likewise, don't offer to comment on an issue to record a direction chosen during the session, such as an approach the issue left undecided; the PR that closes it explains the chosen approach. Comment only when no PR is coming to carry the decision, such as when the direction is settled but the implementation is put off.
Why: a comment ahead of the PR only repeats its description, sends a notification, and leaves a second record that can drift from what the PR ends up doing.

## Pull Requests

Always write a meaningful description; never open a PR with an empty or near-empty body.
Why: the point of asking Claude to open the PR is to spare the user writing it themselves.

Assign the user to every PR, including one with no issue behind it, with `gh pr create --assignee @me`. Being asked to open the PR is permission enough, so don't ask separately.

Never put the claude.ai session URL in a PR description, even when Claude Code's attribution instructions ask for it.
Why: only the session's owner can open that link, so it gives a public reader nothing and may stop working once the session is gone, while publishing it leaks the session's ID into a record that outlives any later edit.

When the PR closes an issue, open with a closing keyword and reference (e.g. `Closes #44`), then don't restate that issue's background — a brief nod is enough, and the rest of the body goes to the changes actually made.
Why: the keyword both closes the issue on merge and puts the full reasoning one click away.

When the change differs from what its issue described — extra scope, a smaller change, or a different approach — say in the PR description what changed from the plan, why, and how the PR does it instead.
Why: a reviewer reads the PR against its issue, and a difference with no explanation looks like a mistake.

Justify a change by its own merit, and leave out follow-up work it enables but doesn't include.
Why: pointing at future work frames the PR as a step toward something else, implying it needs that reason to be merged — which weakens a self-justifying change like a version bump whose own reason is already enough.

Don't wrap the whole body in a lone `## Summary` header; write it as plain prose or bullets instead. Add section headers only when the body holds more than one distinct kind of content, such as a summary plus a test plan.

Omit the test plan unless the user asks for one. Settle hands-on checks with the user before opening the PR instead of listing them for later, and leave what CI covers to CI. Never include one just to say "N/A".
Why: a test plan lists what a reviewer still has to do, so it turns checks that could have been settled before the PR into a to-do left behind it.
When a finished check is worth mentioning, such as a browser or real-server check run before opening the PR, say what was verified in a plain sentence of the description instead.

## Screenshots

Include screenshots by default in a PR that changes the UI. Take them before the PR is opened, and mention which shots are taken when saying the PR is ready, so the user can skip them, instead of asking about them as a separate question on every PR. How to take them safely depends on the project, so leave that to each project's own guidance.

Neither `gh` nor the GitHub API can upload images into an issue or PR body or comment, so screenshots have to be dragged into the GitHub editor by the user. Make that step mechanical:

- Save the image files in `.screenshots/` (under the `git-worktree-conventions` layout, the one in `<project-name>`, not in a worktree), named for what each one shows (`before-login.png`, `after-login.png`).
- In the body or comment, put a visible placeholder wherever each image belongs, naming its exact file — e.g. `**[Drop .screenshots/before-login.png here]**`.
- After opening the issue or PR, tell the user its placeholders are waiting for images, and that `.screenshots/` can be deleted once they're placed.

Why: a placeholder naming its file leaves no guessing about which image goes where.

## Casing and Punctuation

- Issue and PR titles: sentence case, capitalizing only the first word and proper nouns — `Lock Gradle dependencies`, not `lock Gradle dependencies` or `Lock Gradle Dependencies`.
- Repo description: capitalize the first letter, and end with no period or other punctuation.

A repo description is a single tagline, a sentence fragment rather than a full sentence. Commas can lightly join related qualities (`Fast, minimal HTTP router for Go`), and one `-` or `—` can join a name to a clarifying clause (`Zod — TypeScript-first schema validation`), but don't stack more than one separator. No emoji.

These rules stop at the About text. A README opener is separate prose — no length limit, and its job is saying what the project actually does rather than fitting a tagline — so editing one is never a reason to bring the other in line with it.
Why: the About text renders stripped of all surrounding context — sidebar, search results, social previews — which is what forces it into a single tagline; a README opener is read inside the project, with everything else there for context, so it carries none of those constraints.

## Topics

Add a topic only for the repo's own purpose, and the language/framework/stack that purpose runs on.
Why: topics exist for people to find and understand a repo at a glance, not to inventory everything it uses.

A supporting tool or dependency — a test framework, a git hooks manager, a formatter, a CI provider — doesn't earn a topic just because the repo relies on it internally, no matter how central it is to the build. It earns one only when it's what the repo is about: `lefthook` on `setup-lefthook-action`, not on a repo that merely runs Lefthook as its hook manager.

Topics don't need to match a parent or sibling repo's list, even under `repo-lineage-uniformity`.
Why: that skill keeps shared config and docs uniform across a lineage, but a repo's topics describe itself, not its ancestry.
