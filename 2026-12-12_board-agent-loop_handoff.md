# 2026-12-12 - Board agent loop option in the launch dialog

## What happened
Riley asked for a "Run board agent loop" option in the Launch dialog (Claude and Codex) that
starts `node script/agent-loop.mjs --agent claude|codex --once|--watch` in a terminal tab.

## What changed (uncommitted, see "Blocked / open")
- `DevLauncher.cs`
  - New `AgentLoops` static class: availability check, lock files, outside-loop detection
    (reads every node.exe command line + working folder from its PEB), close-guard preload,
    Stop via a `--send-ctrl-c <pid>` helper mode of the exe (`Program.Main` now takes args).
  - `LauncherForm.LaunchAgentLoop`: refuses a second loop per project + provider, builds the
    PowerShell tab (Start-Process node -NoNewWindow, WaitForExit in try/finally, -NoExit).
  - Launch dialog: checkbox + One card (test) / Continuous, note, running-loop line, Stop loop
    button; prompt and prompt-shaping options disabled while checked; model picker disabled.
  - `LaunchOptions.AgentLoop` / `AgentLoopContinuous`; dialog grew 64 px.
- `CLAUDE.md`: new "Board agent loop" section.
- `DevLauncher.exe` rebuilt.

## Decisions
- **Model picker disabled, not passed.** `agent-loop.mjs` has `--model`, but it sets the whole
  card session, not the planner/reviewer roles (Claude roles are subagents pinned in
  cura `.claude/agents/*.md`; Codex runs every stage in one session). Per-role pass-through
  is impossible without changing the loop, which Riley ruled out.
- Also disabled Loop every / Elephant Goldfish / Read CLAUDE.md / Simple com while the loop is
  checked (they only shape a prompt the loop never receives).
- Tab close: Windows sends CTRL_CLOSE, Node turns it into SIGHUP, the loop only handles SIGINT.
  Fixed from the launcher side with `node --import <temp>\close-guard.mjs` (maps SIGHUP to the
  loop's SIGINT handler). Nothing in cura changed.
- Stop is only offered for loops the launcher started; an outside loop's console can be shared
  with other tools (for example another Claude session), so it is reported, never signalled.

## Tests
- Fake loop (scratchpad): Stop button path and closing a real Windows Terminal window both ran
  the full SIGINT release (two child node calls) and cleared the lock.
- cura, Codex one card: tab "cura loop codex" showed the normal start lines (health ok, next card
  T314, claim, worktree, "Running codex on T314"), finished at 19:33 UTC with "Done after 1 card(s)",
  released T314, and the tab printed "Agent loop ended (exit code 0)" and stayed open.
- cura, Claude one card (run 19:38 UTC, after the outside loop ended): normal start lines, claimed
  T298, then the loop's own worktree health check found free memory at the 2 GB minimum
  ("LOW"), released T298 cleanly and exited 0 with "Done after 0 card(s)". Launcher side passed;
  no card was worked because the machine was low on memory.
- Duplicate refusal: verified live. Another session's hand-started `--agent claude --once` loop
  (node pid 24520, card T312) is detected and a launcher Claude loop is refused.

## Blocked / open
- Code is NOT committed: the working tree already held another session's uncommitted changes
  (model refresh work in DevLauncher.cs, CLAUDE.md, .gitignore), so a commit would mix them.
  Riley to decide: commit together on a branch + PR, or have that session land first.

## Suggested next prompt
"Commit the board agent loop work on a branch and open a PR (check the other uncommitted
launcher changes first), then run request-pr-approval."
