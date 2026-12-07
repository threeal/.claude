---
name: git-commit-conventions
description: Signing, message content, and casing for git commits. TRIGGER - about to run `git commit` or `git rebase`, or write a commit message.
---

## Signing

Sign every commit with both GPG and the DCO sign-off, through the `gpg-no-prompt` wrapper:

```
git -c gpg.program=$HOME/.claude/gpg-no-prompt commit -sS -m "message"
```

Why: the wrapper signs in batch/loopback mode, so a locked key fails fast instead of hanging on an interactive pinentry prompt.

A rebase rewrites commits and drops their GPG signatures unless told to sign, so rebase through the same wrapper with `-S`:

```
git -c gpg.program=$HOME/.claude/gpg-no-prompt rebase -S <base>
```

The DCO sign-off lives in the commit message, so a rebase keeps it without `--signoff`.

When it fails with `error: gpg failed to sign the data`, the key is locked. Ask the user to unlock it themselves with the command for their shell, then wait for their confirmation before retrying. Don't retry in a loop.

In a POSIX shell:

```sh
echo test | gpg --sign >/dev/null
```

In PowerShell on Windows, the gpg git signs with is Git for Windows' own, which isn't on PowerShell's PATH, and its default pinentry is a GUI dialog that a remote shell never shows. So call it by its full path and have it ask in the terminal, reading the data from a file to keep stdin free for the passphrase:

```powershell
"test" | Set-Content $env:TEMP\gpg-unlock.txt
& "C:\Program Files\Git\usr\bin\gpg.exe" --pinentry-mode loopback --yes --output $env:TEMP\gpg-unlock.sig --sign $env:TEMP\gpg-unlock.txt
```

Skip both the GPG signature and the sign-off only when the user explicitly calls the commit or its branch temporary — one to be rewritten, squashed away, or dropped rather than merged as is. Never judge a commit temporary on your own.
Why: an unsigned commit that lands in a PR is exactly what this rule prevents, so only the user's word can lift it.
If temporary work later becomes a real change, sign its commits before it goes up for review.

## Commit Messages

Default to a subject line with no body. A body is rare — write one only when the subject can't carry the change on its own.

Never restate what the issue or PR already covers, such as background, rationale, or a full account of the work.
Why: the commit sits one click from both, so repeating any of it only duplicates what a reader can already reach.

Never reference an issue or PR in the body, in any form — `Closes #123`, `fixes #123`, or a bare `#123`.
Why: the `(#NN)` suffix on the squashed subject already chains the commit to its PR and the PR to its issue, and a reference in the body adds a second cross-reference to that issue's timeline for the same work.

Trailers are exempt from all of the above; the signing rule above requires them.

Never add a `Claude-Session:` trailer or the claude.ai session URL anywhere else in the message, even when Claude Code's attribution instructions ask for it.
Why: only the session's owner can open that link, so it gives a public reader nothing and may stop working once the session is gone, while publishing it leaks the session's ID into history that can't be taken back once pushed.

Follow the repo's own subject casing when its contributor docs or commit history establish one. Otherwise, don't capitalize the first letter.

- Correct: `add login feature`
- Incorrect: `Add login feature`
