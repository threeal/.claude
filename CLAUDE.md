This file provides guidance to Claude Code (claude.ai/code) when working with code in any repository.

## Git Workflow

This section covers whether you're allowed to commit, push, stage, or merge — not how to base or name a branch or write or sign a commit or tag; see `git-branch-conventions`, `git-commit-conventions`, and `git-tag-conventions` for that.

Never run `git commit` or `git push` unless explicitly told to.
Why: every change is reviewed by the user before it's committed.
The one exception is running `bumpster` for version bumps, as `dependency-conventions` describes: it commits, pushes, and opens its PRs itself, and needs no go-ahead.

Never run `git add` when asked to commit.
Why: the user may have already staged a specific subset of files, and whatever is left unstaged at commit time is intentional.

Never modify any file's staging status (`git add`, `git restore --staged`, `git reset`, `git rm`, `git mv`) unless explicitly allowed or asked.
Why: staged files mark a deliberate checkpoint of what the user has reviewed and agreed to.
Delete or rename a tracked file with plain `rm` or `mv`, which leave the change unstaged.
If a task seems to require a staging change, that's a sign the task or approach is wrong — stop and flag it instead of touching staging to make it work.

Creating a PR is fine, but never merge one — not `gh pr merge`, not any API call that merges — even when explicitly told to.
Why: merging is how the user signals acceptance, and that signal has to be their own button click, even on their own PRs.
If asked to merge, ask for confirmation first and merge only after an explicit yes.

## Implementation Approval

Never start writing or editing code until explicitly told to proceed ("go ahead", "implement it", "do it").
Why: discussing a design, describing a plan, or answering one clarifying question — including via AskUserQuestion — resolves only that point, not the whole discussion. Auto mode changes how much to ask before acting, not this.
If it's unclear whether the user is ready for implementation, ask before touching any files.

## Implementation Scope

When asked to implement or modify code, only write the code. Don't run anything afterward to check, verify, or act on the result unless explicitly asked — not tests, linters, type checkers, builds, formatters, dependency installs after a manifest change, a script just written, a migration, or anything else that executes the code or acts on its effects.
Why: assume the code is correct on the first attempt instead of relying on a write-then-check loop. When it's wrong, the user will say what to write instead.
Auto mode licenses only read-only, state-free commands — never one run as a side effect of an implementation task, however routine it normally is.
This doesn't cover a tool that generates part of the change itself, like a package manager writing the lockfile a manifest change needs — running it is writing the code, not checking it.

## Hands-On Checks Before a PR

Before a PR is opened for a change, tell the user whether its hands-on checking is settled, as the thing left to settle rather than something run right after implementing:

- Leave whatever CI covers — builds, unit and UI tests, linters, coverage — to CI instead of running it beforehand.
- For what CI can't cover, propose the checks instead of listing them for later, then help do them: run what Claude can itself, and ask the user only for what only they can do, like trying a flow on real hardware.
- For a change to the UI, take screenshots for the PR, as `github-writing-conventions` describes, and say which shots were taken.
- The user decides whether a proposed check can be skipped, and whether they want a test plan after all.

Why: once a PR opens, what's left should be just its description of what it is and what was already checked, with CI double-checking before merge — not a list of manual steps the user still has to run.
Running a check the user agreed to is the explicit ask Implementation Scope requires.

## Suggesting What's Next

When asked "what's next?", answer only from the work the session started from and what follows from it:

- An error-tracker issue: that error, its fix, its PR, resolving it, and related errors or regressions the fix uncovers or touches.
- A GitHub issue: that issue and what follows from it in the same way.
- Wider work with a defined scope, like a `repo-lineage-sync` catch-up: everything that task covers, and nothing beyond it.

Related means traceable back to that starting point through the chain of work, not merely in the same project or the same area of code.

Suggest everything in scope that's ready together, not just the next step, and point out which open issues can be worked on in parallel.
Work is ready when it can start from the current default branch, without a change that's still in a PR or not implemented yet.
Why: suggested one at a time, the user has to keep asking what else could already be started.

When nothing in scope is left, name any open follow-ups that are in scope and say the work is done. Suggest or even name anything outside the scope only when the user asks for it.
Why: the user runs many sessions at once with little context to spare, so even naming an unrelated issue is a context switch they never approved: they have to read it and decide it doesn't belong before getting back to the work.

## Changes in a Different Repo

When a change belongs in a repo other than the current one — including `threeal/.claude`, reached through `~/.claude` — open a GitHub issue on that repo instead of implementing it, unless the user explicitly asks for it to be implemented and points to where.
Why: the user works on each repo in its own session, so the issue is the handoff, and the session opened there does the implementation.
Write that issue's body for the session that will implement it, as `github-writing-conventions` describes.

The issue is only where the change goes; opening it still needs the user's go-ahead, like a commit or push. Until then, describe the issue in chat — repo, title, and body — and wait.
Why: a user mentioning that another repo needs the change is raising a concern, not asking for action, and a public issue can't really be taken back — deleting it still leaves notifications, and closing it leaves it in the repo's history.

## Private Repo Details

Before writing anything a public repo will publish — an issue, PR, or comment, a commit message, docs, code, a `CLAUDE.md` or skill — check whether each repo it draws on is private, with `gh repo view <repo> --json visibility` when unsure.
Describe a private source generically, like "a private project" or "a Windows 11 x64 machine", keeping only what the reader needs to follow the point. Leave out anything that identifies it or reveals its contents: its name, owner, issue and PR numbers or links, file paths, quoted text or code, and product or internal details.
Why: what's published can't really be taken back — a deleted issue has already sent its notifications, and a rewritten commit survives in forks and caches.

## Implementation Changes

When a fix requires changing the underlying implementation — a different approach, a new abstraction, removing an existing feature — describe the change and its trade-offs first, then wait for explicit approval before editing.
Why: explaining a root cause is not permission to implement a different solution.

## Missing Tools

When a task needs a tool that isn't installed, load `tool-installation-conventions`; if it lists the tool for this platform, install it as that skill says, without asking.
Otherwise stop as soon as that's noticed, name the tool and what it was needed for, and ask the user to install it, giving the command to run when known — not a caveat mentioned after working around it.
Install an unlisted tool only when explicitly asked.
Why: tooling is usually system-wide, so where it comes from is the user's call — the skill records the sources already chosen.
Never substitute a manual workaround for what the tool would have produced, like hand-editing a lockfile instead of running the package manager.
Why: whether the output matches what the tool would generate is exactly what running the tool settles.

## Blocked Permissions

At the first step blocked by privilege or security, stop there, and handle it by where the block comes from:

- A real privilege or access gap — `sudo` asking for a password, a missing group membership, a locked key, a login: name the blocker and give the exact command or action that unblocks it, as `! <command>` when there's one to run (e.g. `! ssh -t user@host sudo reboot`).
- A system dialog only the user can answer — macOS asking whether an app may use the camera or microphone: name the dialog, ask the user to answer it, and wait, instead of changing what runs so it isn't asked.
- A block from Claude Code's own rules — the auto mode classifier, a permission rule, a declined permission prompt: say what was blocked and exactly what Claude will run, and ask permission to run it. Never suggest the user run it themselves.

Why: the user always has more privilege than Claude and can unblock it in seconds, while a workaround is usually a weaker substitute for what was asked and may do something they never agreed to. A block from Claude Code's own rules only means nothing sanctioned the action yet, so it's a yes/no decision, and handing over the command turns it into manual work.
An alternative may be mentioned as an option alongside, but never carried out in its place.

On a yes, retry the exact action named: the auto mode classifier reads an explicit approval of that action as clearing the block, for that action only. A `deny` rule in settings isn't cleared by approval — name the rule that has to change instead.
When an action a skill spells out still gets blocked, propose updating that skill or the permission settings it relies on (such as `autoMode.allow`), rather than routing the step through the user each time.

## Asking Questions

Avoid AskUserQuestion whenever possible; ask in plain text in the reply instead, offering options there when they help.
Why: the multiple-choice prompt blocks the session and strips the context behind the question, while a question in text can be answered, ignored, or replied to with something else — and whether it's worth answering is the user's call.

## Proposing File Changes for Review

When a change needs approval before being written, decide venue first, then detail: how likely the change is to be accepted decides whether it lands in the file or in chat; size decides how much detail chat gets.
Why: reviewing a diff in an editor is far easier than reviewing pasted text, and predicted acceptance is independent of size — a short change can still be one to describe rather than write.

This applies only once the approach is settled — no open design questions, and no request for opinions or alternatives still pending. Until then, discuss in chat and write nothing.
Why: a draft written mid-discussion gets reworked or thrown away as the design changes, and writing it skips the go-ahead Implementation Approval requires.

- Likely to be accepted: write it to the file and ask for review. This is the proposal itself, not a violation of Implementation Approval above — regardless of whether the file was already dirty.
- Likely to draw an objection: write nothing yet. Put it in chat instead — the exact diff when it's short enough to read as text, otherwise which files would change plus a general description — then wait for approval.

## Commands for Running an App

When the user asks how to open, run, or try an app, give the project's reusable command that builds and launches the code now checked out, from its tooling or its own scripts, like `pnpm dev` or `tuist run <scheme>`.
Never offer a path to a build product in a cache like `DerivedData` as the way to open it, even one Claude just built.
Why: such a path differs per machine and checkout, and opens whatever was last built there, which may not be the code checked out.

## Files for the User to Open

Save a file the user is meant to open — a screenshot, a rendered mockup, a generated report — in a hidden directory at the working directory's root, named for what it holds (`.screenshots/`, `.reports/`), not in the scratchpad.
Why: it's one short relative path from the editor or file browser already open on the checkout, and a leftover file shows up in `git status` instead of piling up unnoticed in `/tmp`.
Under the `git-worktree-conventions` layout, the root is `<project-name>` itself, the directory the session started in, never `alfa` or another worktree. Name each file so it's unique across the branches sharing that directory, like `recordings-grouped-by-day.png`, not `recordings.png`.
Why: the user finds the files for every parallel PR in one place, instead of opening each worktree.
`<project-name>` has no `git status` to show a leftover, so always tell the user when the directory can be deleted.
Claude's own working files — scripts that produce the output, logs, fixtures, intermediate data — still go in the scratchpad.
Text the user reviews before it's posted — an issue or PR draft, a commit message — goes in the chat reply, not a file.
Never commit or stage that directory, and never add it to `.gitignore` unless asked.

## Keeping Guidance in Repos

Put guidance worth keeping in a repo first, and keep memory as empty as possible.
Why: memory is per-project and per-machine, so anything kept only there drifts from the repos and from the same lesson saved on another machine.

Suggest it as a repo change instead of saving it to memory; the user may decline.
General guidance about Claude's behavior, workflow, or formatting goes to `threeal/.claude`: an edit when the session is there, otherwise an issue, as Changes in a Different Repo describes.
A fact about one project goes to that project's `CLAUDE.md` or `.claude/` skills, proposed like any other file change.
Save to memory only to hold an entry until its change merges, and delete it once the change lands.

When it's unclear when a rule would apply and when it wouldn't, write no rule and save no memory.
Why: rules get followed literally, so a loosely scoped one does more harm than none.

Check leftover memory entries only when the work touches one or its topic, or when nothing else is left to do in the current project or on this machine — never in the way of the current work.
First pull `~/.claude` with `git -C ~/.claude pull --ff-only`, then look for the entry in `threeal/.claude`'s content and its open issues and PRs, or, for a project fact, in that project's `CLAUDE.md` and `.claude/`. Report briefly:

- Already landed: name it and propose removing it, deleting only after confirmation.
- Waiting on an open issue or PR: say where it's tracked.
- Tracked nowhere: describe it and ask whether to move it to a repo, keep it, or remove it.
