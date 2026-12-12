# 2026-12-12 Board mode opens an interactive session - handoff

## What happened
Riley wanted the launch dialog's "Run board agent loop" checkbox to open a normal Claude or Codex session (one he can type into) that works the Cura task board on its own, with Astra 6.3 selectable. The headless `script/agent-loop.mjs` path could not do that: no way to interject, and `codex exec` on Codex CLI 0.167.1 refuses gpt-6.3-astra with a ChatGPT sign-in.

## What changed (DevLauncher.cs, rebuilt with csc, exe restarted)
- `LaunchWithPrompt`: with AgentLoop on, read `docs/process/kickoff-<agent>.md` from the project, fill `{{STOP_RULE}}` from the One card / Continuous radio, append the prompt box as extra instructions, force Codex goal mode, default the tab title to "<project> board <agent>", then continue down the normal interactive `Launch()` path.
- "Read CLAUDE.md first" lead-in is also skipped when the prompt mentions AGENTS.md (Codex reads that file).
- Dialog `applyLoopState`: prompt box stays enabled (label "EXTRA INSTRUCTIONS (OPTIONAL)"), model picker and Refresh stay enabled, goal check ticked for Codex, new hint and note text, the running-loop lock check is no longer consulted.
- CLAUDE.md: note at the top of the "Board agent loop" section.
Not committed: the working tree already held about 800 lines of uncommitted changes from earlier work that are not mine; commit them together once reviewed.

## Decided
- Board mode = interactive session + kickoff prompt from the project repo (Cura commit e8bdcb31 has both prompts). The headless loop stays available from the command line for unattended runs.

## Blocked / open
- Not yet clicked through by Riley; the build succeeded and the exe runs. Test: Cura tile, pencil, Codex, Astra 6.3, Run board agent loop, Continuous, Start.
- Headless Codex on 6.3 needs Codex CLI 0.177.3 (`npm i -g @openai/codex@latest` when no Codex session is running).

## Suggested next prompt
"Open Dev Launcher, launch Cura in board mode for Codex on Astra 6.3 (Continuous), confirm the tab opens and claims a card, then do the same for Claude."
