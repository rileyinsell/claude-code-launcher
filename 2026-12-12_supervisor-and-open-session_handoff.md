# 2026-12-12 Agent supervisor start/stop + scripted session requests - handoff

## What happened
Riley's goal: start one thing per project from the launcher and the project's autonomous workflow keeps running. Added two things to Dev Launcher (details in CLAUDE.md, sections "Agent supervisor" and "Open a session from a script"):

1. **Start agent supervisor** checkbox in the launch dialog (Claude / Codex / Both). Runs `node script/supervisor.mjs --agent <x>` in the project folder, in its own named Windows Terminal window (`devlauncher-supervisor-<project>`), tab stays open. One per project: a second Start brings the running window to the front. Every other option greys out (supervisor picks models, prompts, roles). Greyed with a tooltip when the project has no `script/supervisor.mjs`.
2. **Stop** button = Ctrl+C (existing `--send-ctrl-c` helper), never a kill. Closing the tab also maps to SIGINT (existing close-guard).
3. **`DevLauncher.exe --open-session`** helper mode: `--project --provider --model --title --prompt|--prompt-file [--goal]`. Prints OK/ERROR, exit 0/2/3, logs to `%TEMP%\DevLauncher\session-requests.log`. Supervisor tabs get `DEVLAUNCHER_EXE` so the supervisor knows where the exe is.

## Changed (DevLauncher.cs, CLAUDE.md; exe rebuilt and restarted)
- `AgentLoops`: `FindSupervisor`, `SupervisorAvailable`, `SupervisorWindow`, `FocusWindow`; lock file gains window + agents lines; `FindExternal` takes the script name.
- New `SessionRequest` class + `LauncherForm.OpenSessionFromRequest`; `Launch()` now returns an error string and has a quiet mode.
- `LaunchSupervisor`; dialog row + radios; dialog 30 px taller; Stop message no longer wiped after a stop.
- **Not committed**: the working tree already held about 800 lines of uncommitted changes from earlier sessions (see 2026-12-12_board-mode-interactive_handoff.md). Commit everything together once Riley has reviewed. Only this log is committed.

## Test results (2026-12-12)
- cura dialog: "Start agent supervisor" greyed (cura has no `script/supervisor.mjs` yet), everything else normal.
- Stand-in supervisor (scratchpad `cura-sim`, not cura): checkbox on greys all other options; Start -> tab up in ~1 s with `--agent both`, `DEVLAUNCHER_EXE` set; second Start -> no new process, supervisor window became the foreground window; Stop (dialog button and the real exe helper) -> "SIGINT received: releasing card" -> "released, exiting 0", lock cleared.
- `--open-session` against real cura from a node script: Claude `--model sonnet` with a 3,056-char prompt file full of quotes/apostrophes/&/| opened intact; Codex `-m gpt-6.2-sol` by project name opened; missing prompt and unknown project -> exit 2. Two test tabs ("cura handoff test claude" / "... codex") were left open for Riley to close.

## Decided
- Supervisor contract (for the cura session building it): accept `--agent claude|codex|both`; on SIGINT release/finish the card and exit within ~5 s; log progress to stdout.
- Session requests use a command-line helper (no server, no port, works with the launcher window closed).

## Blocked / open
- cura's `script/supervisor.mjs` does not exist yet (owned by another session). Live test against the real supervisor once it lands.

## Suggested next prompt
"cura now has script/supervisor.mjs. From Dev Launcher start it for Both, confirm a second Start focuses it, have it hand off a session via DevLauncher.exe --open-session, then Stop it and confirm its card was released."
