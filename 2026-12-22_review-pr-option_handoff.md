# 2026-12-22 - Review PR option in the launch dialog

## What happened
Riley asked for a "Review PR" option under "Approve and Deploy PR": review the change, then Slack
the person who made the PR with either the approval or what needs to change.

## What changed
- `DevLauncher.cs`: `Review PR` checkbox, `LaunchOptions.ReviewPr`, `ReviewPrPreamble`. Shares the
  PR URL field; ticking it clears Approve and Deploy PR and the reverse. Greyed out in board and
  supervisor mode. An empty prompt box sends only the review, not the project's default prompt.
- `DevLauncher.exe` rebuilt, `CLAUDE.md` updated.
- Commit: see `git log` (message "Launcher: Review PR option in the launch dialog").

## Tested
Harness with a fake terminal: tick behavior, PR URL field, and the exact prompt text sent.
Not tested: a live review of a real PR with a real Slack message.

## Decided
- The session approves or requests changes on GitHub, but never merges, deploys or edits code.
- If the author's Slack profile is not certain, the session asks Riley instead of guessing.

## Blocked
Nothing. Dev Launcher must be closed and reopened to show the option.

## Suggested next prompt
"Use Review PR on a small real pull request and check the Slack message."
