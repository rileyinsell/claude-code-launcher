# 2026-12-02 - Elephant Goldfish brainstorm checkbox

## What happened
Riley asked for a launch-dialog checkbox that starts a session straight into the
Elephant Goldfish Model brainstorm skill (`/egm:egm-brainstorm <prompt>`).

## What changed
- `DevLauncher.cs`: new "Elephant Goldfish brainstorm" checkbox (left column, under Loop,
  pink text, default off, disabled for Codex). `LaunchOptions.EgmBrainstorm`;
  `LaunchWithPrompt()` prepends `/egm:egm-brainstorm ` after the CLAUDE.md lead-in and
  before `/loop`. Oversize (tier-3) prompts keep leading slash commands on the command line.
- `CLAUDE.md`: documented the checkbox and the new composition order.
- Rebuilt `DevLauncher.exe`.
- Commit: see `git log` (message "Add Elephant Goldfish brainstorm launch checkbox").

## Verified
- A harness drove the real dialog (ticked the box, typed a prompt, clicked START). The
  new tab's Claude transcript shows `<command-name>/egm:egm-brainstorm</command-name>`
  with the prompt as args, and the EGM Brainstorm skill body loaded.
- Regex split for oversize prompts checked for plain, loop+egm, and no-slash cases.

## Decided
- Slash command must be at position 0 because the skill is user-invoke-only.
- Lead-ins (CLAUDE.md, handoff, simple com) ride inside the skill arguments.

## Blocked / open
- The `claudeba` account (`~/.claude-ba`) does not have the `egm@egm` plugin enabled, so
  BA-account projects (mixotrophic, rileys-orchestrator) would get "unknown command".
  Fix if wanted: run `/plugin` in a claudeba session and enable egm. Riley's call.

## Suggested next prompt
"Enable the egm plugin for the claudeba account and confirm the brainstorm checkbox works on mixotrophic."
