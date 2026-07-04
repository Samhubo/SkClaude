---
name: commit
description: Stage the right changes and create a clean conventional-commit from the actual diff. Invoke when the user asks to commit, save work, or check in changes.
---

# Commit

Turn the working tree into one well-scoped commit with a message that reflects what the
diff actually does. Only commit when asked.

**Read the diff first.** Run `git status` and `git diff` (and `git diff --staged`) in one
batch. The message describes what changed and why, derived from the diff itself — never a
generic guess. If unrelated changes are mixed together, stage only the coherent set and
say what you left out; don't bundle unrelated work into one commit.

**Match the repo's convention.** Check `git log --oneline -15` for the existing style
(conventional-commits `type(scope):`, prefix tags, casing, whether bodies are used).
Follow what's there rather than imposing a format. Default to conventional-commits only
if the history has no clear pattern.

**Message content.** Subject: imperative mood, ~50 chars, no trailing period. Add a body
only when the "why" isn't obvious from the subject — wrap at ~72 cols, explain intent and
consequence, not a line-by-line restatement of the diff.

**Branch safety.** If on the default branch (`main`/`master`), create a topic branch
before committing rather than committing directly. Never `git add -A` blindly when
untracked files (logs, secrets, build artifacts, scratch files) are present — stage
deliberately.

**Don't push unless asked.** Committing is not pushing. Stop after the commit and report
the branch and short hash. Append the required trailer to every commit message:

```
Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>
```

**Report.** State the branch, the short SHA, and the subject line. If you split off or
skipped changes, say exactly what remains uncommitted.
