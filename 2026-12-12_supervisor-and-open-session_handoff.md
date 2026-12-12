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

## Follow-up the same day: review, fixes, one commit
Riley asked for a fresh review of ALL uncommitted launcher work (this session's plus ~800 earlier lines from other sessions), fixes, a full retest, and one commit pushed.
- Reviewer (fresh agent, read-only) found 4 bugs + loose ends. Fixed:
  1. Board mode greyed out the prompt add-ons but they still applied (Simple com, Read CLAUDE.md, and any Loop / Elephant Goldfish / Handoff / Approve PR ticked beforehand). Greyed now means off.
  2. Codex "Work until the goal is complete" stayed ticked after leaving board mode; the earlier tick is restored.
  3. A `;` in a tab title or folder split the Windows Terminal command; escaped as `\;` (`WtArg`), checked against real wt 1.25.
  4. An unreadable kickoff file crashed the launcher; now a message box.
  5. Also: stale comments, supervisor hint text, SupervisorAgents default "both", `--open-session --model` validated, a bare `--project` name is never treated as a relative folder, supervisor window name includes a path hash (no collisions).
- Added `DEVLAUNCHER_WT_EXE` test switch (`Env.TerminalExe`): wt.exe resolves via its App Paths registry entry, so a fake on PATH is ignored. One early test run therefore opened a real tab in a scratch folder (its claude was closed straight away; the empty tab may still be open).
- Retest (all pass): 10 launch-option scenarios captured through a fake terminal (tile, defaults, tricky quoting + loop + handoff + egm, model, approve PR, Codex Astra 6.3 + goal, Codex plain, Fable, 2.9k and 38k prompts), quote/backslash/curly-apostrophe escaping, 4 fix scenarios, `--open-session` validation, supervisor start / no duplicate / Stop with the real terminal, every window opens (launcher, folder viewer, Logic Apps, Token Manager, Databricks), real model refresh for Codex, Claude A and Claude BA (~1 s each).
- Open questions for Riley are in the final report of this session (board mode and Simple com, Codex default model, dead headless-loop code, offline Claude model list).

## Second follow-up the same day: Riley's decisions on the open questions
1. Simple com in board mode stays off (already the behaviour after the review fix).
2. Codex preselects the newest Astra in the list (`CodexCatalog.NewestAstra`, highest `gpt-<version>-astra`; 6.3 today, 6.10 beats 6.9).
3. Deleted the old headless board runner (`LaunchAgentLoop`, agent-loop lock/Find/Stop-loop paths). The shared machinery is now the `Supervisors` class. Board mode is now offered when the project has `docs/process/kickoff-claude.md` or `kickoff-codex.md` (it used to check for `script/agent-loop.mjs`, which board mode no longer runs).
4. No built-in Claude model names: offline = last successful refresh per account, else only "Default model". The hard-coded Codex offline list is gone too; the pinned Codex list (Astra 6.3 etc.) remains because Codex does not advertise those.
5. `recent.txt`: `--open-session` appends one line; a normal launch merges the file from disk before rewriting; reading keeps the newest time per project.
6. Repo `rileyinsell/claude-code-launcher` is PUBLIC (not private). Access: rileyinsell (admin), echou24 (write); no pending invites, no deploy keys, 0 forks. No secret values found in current files or history; public content includes two email addresses in 2026-12-04_keyvault-unauthorized_handoff.md, the prod Key Vault name, internal project names, and (until this commit) the settings files. Visibility NOT changed: Riley's call.
   Settings moved to `%APPDATA%\DevLauncher\` (`Settings` class, migrated by copy at startup, verified byte-identical): accounts, favorites, recent, view, model lists, Logic Apps / Token Manager / Databricks caches and audit log. Removed from the repo (git rm) and git-ignored. Kept in repo: `apps.txt` (prompt configuration). `.env` stays next to the exe.
- Retest, all pass: 10 launch scenarios + 4 fix scenarios through the fake terminal (with `DEVLAUNCHER_SETTINGS_DIR` pointing at a throwaway folder), model list rules, newest Astra, recent.txt append + merge while the launcher is open, board availability (cura on, launcher off), board prompt has no add-ons, supervisor start / no duplicate / Stop with the real terminal, all five windows open.
