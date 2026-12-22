# CLAUDE.md — Dev Launcher

A tiny Windows desktop app that shows a tile per dev project. Clicking a tile opens
a Windows Terminal tab in that project's folder and starts `claude` by default with
a prompt telling it to auto-start the app. The launch dialog can also start Codex.

## What's here
| File | Role |
|------|------|
| `DevLauncher.exe` | The app. A standalone .NET WinForms exe — **the window belongs to this exe** (this is why it pins to the taskbar correctly). Built from `DevLauncher.cs`. |
| `DevLauncher.cs` | Source for the exe. UI + tile launch logic. Also two helper modes: `--send-ctrl-c <pid>` (Stop button) and `--open-session ...` (scripted session requests, see below). |
| `apps.txt` | **Prompt overrides only** (no longer the tile list). Every folder under `C:\Dev` gets a tile automatically; an entry here (matched by path) overrides that tile's display name and initial prompt. Folders without an entry use the folder name + a generic default prompt. |
| `%APPDATA%\DevLauncher\` | **Per-user settings and caches, outside the repo** (see "Where settings live"): `accounts.txt`, `favorites.txt`, `recent.txt`, `view.txt`, the model lists, and the Logic Apps / Token Manager / Databricks caches and audit log. |
| `.env` | **Local config & secrets — git-ignored, stays next to the exe.** `KEY=VALUE` lines read by the `Env` class (`.env` next to the exe, loaded once, lazily). Holds the Logic Apps repo path + Azure ids (subscription/resource group/site/location), the Key Vault name, and the Databricks workspace host + token (`DATABRICKS_HOST`, `DATABRICKS_TOKEN`) for the 🧱 Secrets browser, and the OpenAI key (`OPENAI_API_KEY`) for 🎤 TALK in the launch dialog. Missing file/key falls back to a literal in code, so the app still runs without it. Copy `.env.example` → `.env` and fill in. |
| `.env.example` | Committed template for `.env` with placeholder values. |
| `DevLauncher.ico` | App icon (blue rounded tile + ⚡). Embedded in the exe and used by the shortcuts. |
| `AppLauncher.ps1` | **Legacy / unused.** The original PowerShell+WPF version. The exe no longer reads it. Kept for reference; safe to delete. |
| `Launch.vbs` | **Legacy / unused.** Old no-flash launcher for the PS1 version. |

Shortcuts pointing at `DevLauncher.exe`:
- Desktop: `Dev Launcher.lnk`
- Start Menu: `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Dev Launcher.lnk`

## How a tile launch works
On click, `Launch()` in `DevLauncher.cs` builds a PowerShell command:
```
$Host.UI.RawUI.WindowTitle = '<name>'; Set-Location -LiteralPath '<path>'; claude '<prompt>'
```
It is **Base64-encoded (UTF-16LE)** and passed as `-EncodedCommand` so quoting/special
chars can never break it. It launches via Windows Terminal:
```
wt.exe -w 0 new-tab --title "<name>" --suppressApplicationTitle -d "<path>" powershell.exe -NoExit -ExecutionPolicy Bypass -EncodedCommand <b64>
```
`--suppressApplicationTitle` locks the tab name so `claude` can't overwrite it.
If `wt.exe` isn't available it falls back to a plain `powershell.exe` window.

The agent supervisor uses its own launch path (`LaunchSupervisor`, see below).

Codex launches use the same `wt.exe` / PowerShell terminal path, with the agent
command changed to `codex --dangerously-bypass-approvals-and-sandbox
-m <model> -- <prompt>`.

## Launch dialog (the ✎ button)
The ✎ button on tiles/pills opens a launch dialog with these fields:
- **Provider dropdown** - Claude by default, or Codex.
- **Model dropdown** - Select Claude or Codex, then **Refresh models** to load
  the choices reported by that provider. For Claude, refresh uses the project's
  selected account (A or BA). The launcher remembers the last successful list
  separately for Codex and each Claude account. If refresh fails, the previous
  choices remain available. **No Claude model names are built in:** offline the list
  is the last successful refresh for that account, and before the first refresh it
  is only **Default model**. Claude's **Default model** lets Claude choose. An
  explicit selection passes the corresponding model ID to the provider. Codex also
  offers a short pinned list (`CodexCatalog.Pinned`, e.g. Astra 6.3 `gpt-6.3-astra`)
  even when Codex does not advertise it; before the first Codex refresh only the
  pinned models show. **Codex preselects the newest Astra in the list**
  (`CodexCatalog.NewestAstra`: highest `gpt-<version>-astra`), so a new Astra becomes
  the default as soon as it is listed. Account access
  determines which models can run. Astra and Fable selections include their
  respective instructions for planning, delegating and reviewing work.
- **Tab name (optional)** — overrides the terminal tab/window title for this
  launch only; empty = project name (current behavior).
- **Loop every N min (checkbox + numeric)** — wraps the final prompt as
  `/loop <N>m <prompt>` so Claude re-runs it on that interval.
- **Work until the goal is complete** appears when Codex is selected. Enter the
  outcome in the prompt field and check this option to start goal mode. Codex
  continues when ready, so there is no interval to set. In the session, use
  `/goal` to check progress and `/goal pause` to pause.
- **Read CLAUDE.md first (checkbox, default ON)** — prepends
  `Read CLAUDE.md first.` to the prompt. Skipped automatically if the prompt
  already mentions CLAUDE.md (the default prompts do), so it never stutters.
- **Simple com (checkbox, default ON)** — prepends `ExecCommPreamble`, a rule
  telling the session to communicate with Riley clearly and simply, like reports
  to a busy executive (bold plain-English verdict first, short steps, jargon
  translated inline, costs/status in the sentence, a one-line "Bottom line:",
  plain hyphens only). Sits under "Read CLAUDE.md first" in the dialog. Saves
  having to tell every new session how to report.
- **Handoff (checkbox, default OFF)** — prepends a "use the last available
  handoff to catch up" instruction. Sits *after* the CLAUDE.md lead-in and
  *before* the initial prompt.
- **Approve and Deploy PR (checkbox, default OFF)** — reveals a PR URL field and
  prepends an instruction to approve that pull request, deploy it end to end,
  and verify the deployment succeeds.
- **Review PR (checkbox, default OFF, 2026-12-22)** - uses the same PR URL field and prepends
  `ReviewPrPreamble`: review the change, approve it or request changes on GitHub, then Slack DM
  the PR's author with the verdict. No merge, deploy or code edits; if the author's Slack profile
  is uncertain the session asks instead of guessing. Ticking it clears Approve and Deploy PR, and
  the reverse. With an empty prompt box the default prompt is not sent.
- **Elephant Goldfish brainstorm (checkbox, default OFF)** - starts the session inside the
  Elephant Goldfish Model brainstorm skill (egm plugin) by sending
  `/egm:egm-brainstorm <everything else>` as the opening message. The skill is
  user-invoke-only (`disable-model-invocation`), so it MUST be a slash command at position 0;
  the CLAUDE.md / handoff / simple-com lead-ins ride inside as its arguments. With loop on it
  becomes `/loop <N>m /egm:egm-brainstorm ...`. Claude only (disabled for Codex). Needs the
  `egm@egm` plugin enabled for the account: on for `claude`, and installed for `claudeba`
  (`~/.claude-ba`) on 2026-12-02 after a BA project (mtw-vox) got "Unknown command". Each account
  has its OWN plugin install; a new account needs `$env:CLAUDE_CONFIG_DIR=<dir>; claude plugin install egm@egm`. For tier-3 (oversize) prompts, `Launch()`
  keeps the leading `/loop Nm` and `/egm:egm-brainstorm` on the command line and only moves the
  body to the file, so the skill still starts.
- **🎤 TALK** - speak the prompt instead of typing it; see "Talk instead of type" below.
- **Files and screenshots** - drag files into the prompt box, or paste a screenshot with
  Ctrl+V; see "Files and screenshots in the prompt" below.
- **Prompt (multiline)** — empty falls back to the project's default prompt,
  so the dialog can be used just to pick a model or rename the tab.
- **Run board agent loop (checkbox, default OFF, Claude and Codex)** - see "Board agent loop" below.
- **Start agent supervisor (checkbox, default OFF)** - see "Agent supervisor" below.

## Agent supervisor (launch dialog checkbox, 2026-12-12)
For projects with `script\supervisor.mjs` (the project's own long-running workflow driver;
cura is getting one). The **Start agent supervisor** checkbox in the launch dialog (under
"Run board agent loop") is greyed out with the tooltip "This project has no agent supervisor"
otherwise. Checked, it shows **Claude / Codex / Both** (default Both) and greys out every other
option (provider, model, Refresh, loop, goal, CLAUDE.md, Simple com, Handoff, Approve PR, Review PR,
Elephant Goldfish, board loop, prompt), because the supervisor picks its own models, prompts
and roles. Only Tab name still applies.
- **Start** (`LaunchSupervisor`) runs `node script/supervisor.mjs --agent claude|codex|both`
  in the project folder, in a tab of its OWN Windows Terminal window named
  `devlauncher-supervisor-<project>-<hash of the path>` (`Supervisors.WindowName`). Default tab title
  `<project> supervisor <agents>`. Same pattern as the old headless loop: PowerShell starts node
  with `Start-Process -NoNewWindow`, writes the lock, waits, prints "Supervisor ended (exit
  code N)" and the tab stays open. The tab gets `DEVLAUNCHER_EXE` (path of this exe) so the
  supervisor can open sessions (below), the usual `CLAUDE*` scrub, and `CLAUDE_CONFIG_DIR=~\.claude-ba`
  for a BA project unless the agents are codex only.
- **One supervisor per project, whatever its agents** (`Supervisors.Find`): lock file
  `%TEMP%\DevLauncher\loops\<path>-supervisor.lock` (pid / start ticks / tab / window / agents),
  plus the PEB scan for a `<project>\script\supervisor.mjs` node started elsewhere. Start while
  one runs **brings its window to the front** (`wt -w <window> focus-tab -t 0`) instead of starting
  another; an outside-started one gets a message naming its node pid. The dialog says "already
  running ... Start takes you to it".
- **Stop** (red button in the dialog while it runs) = Ctrl+C via `DevLauncher.exe --send-ctrl-c
  <pid>`, never a kill, so the supervisor's SIGINT handler can finish or release its card.
  Closing the tab maps to SIGINT too (close-guard preload). Ctrl+C reaches every process on that
  console, so the supervisor's child agents get it as well.
- **Contract for the project's supervisor**: accept `--agent claude|codex|both`; on SIGINT,
  release or finish its current card(s) and exit within a few seconds (Windows allows ~5 s
  after a tab close); print progress to stdout (it is the tab Riley watches).
- Tested 2026-12-12 with a stand-in supervisor (cura has none yet): start, second start focuses
  the window (no duplicate), Stop -> SIGINT -> "card released, exit 0", lock cleared.

## Open a session from a script (`--open-session`, 2026-12-12)
Any script on this machine (e.g. a supervisor handing off when a session's context fills up)
can ask for a new session tab by running the exe in helper mode. It works whether or not the
launcher window is open (a short-lived process builds the same tab a tile click would: same
account A/BA choice, env scrub, prompt escaping and oversize-prompt files) and then exits.
```
DevLauncher.exe --open-session --project <folder path or tile/folder name>
    [--provider claude|codex]   (default claude)
    [--model <id>]              (claude --model / codex -m; omit for the CLI default)
    [--title <tab name>]        (default: project name)
    --prompt <text> | --prompt-file <path to UTF-8 file>
    [--goal]                    (codex only: start in goal mode)
```
- Prints one line to stdout, `OK opened ...` or `ERROR <reason>`. Exit code **0** opened,
  **2** bad request (missing prompt, unknown project, bad provider), **3** the tab could not be
  started. Every request is also appended to `%TEMP%\DevLauncher\session-requests.log`.
- `--project` with a slash or drive is a folder path; a bare name matches a tile name or a
  folder name under `C:\Dev`. `--model` must be a plain id (letters, digits, `.`, `_`, `-`).
- The prompt is sent verbatim (no CLAUDE.md / Simple com lead-ins): the caller writes the whole
  handoff prompt. Prefer `--prompt-file` for handoffs (any size, no quoting worries).
- Opens in the most recent Windows Terminal window (`-w 0`), like a tile click.
- Node usage (what the cura supervisor should call; `DEVLAUNCHER_EXE` is set in a supervisor
  tab started by the launcher, the fallback covers a supervisor started by hand):
```js
import { spawnSync } from "node:child_process";
const exe = process.env.DEVLAUNCHER_EXE || "C:\\Dev\\launcher\\DevLauncher.exe";
const r = spawnSync(exe, ["--open-session", "--project", process.cwd(), "--provider", "claude",
  "--model", "opus", "--title", "cura T341 handoff", "--prompt-file", handoffPath],
  { encoding: "utf8", timeout: 60_000 });
if (r.status !== 0) throw new Error(`launcher refused: ${r.stdout.trim()}`);
```
- Tested 2026-12-12 against cura: claude (`--model sonnet`, 3,056-char prompt file with quotes,
  apostrophes, `&` and `|`) and codex (`-m gpt-6.2-sol`, project given by name) both opened with
  the right title, model and intact prompt; missing prompt and unknown project returned exit 2.

## Launch details added 2026-12-12
- Board mode greys out the prompt add-ons (Loop, Elephant Goldfish, Read CLAUDE.md, Simple com,
  Handoff, Approve PR, Review PR) and a greyed option never applies, even if it was ticked before board
  mode was switched on (fixed 2026-12-12; earlier builds still applied them). Codex goal mode is
  ticked for board mode and the earlier tick comes back when board mode is switched off.
- A tab title or folder containing `;` is escaped as `\;` for `wt.exe` (`WtArg`): Windows
  Terminal splits its command line on `;`, even inside quotes.
- Tests: set `DEVLAUNCHER_WT_EXE` (process environment) to a fake terminal exe that records its
  command line; every tab launch then goes there instead of Windows Terminal (`Env.TerminalExe`).
  `wt.exe` resolves through its App Paths registry entry, so a fake on PATH is NOT picked up.

## Board mode (launch dialog "Run board agent loop" checkbox, 2026-12-12)
Opens a NORMAL interactive session (same tab, same `Launch()` path as every other launch)
so Riley can type into it at any time, and gives it the project's board kickoff prompt:
`docs/process/kickoff-claude.md` or `docs/process/kickoff-codex.md` (handled in
`LaunchWithPrompt`). The checkbox is offered only when the project has one of those files
(`BoardAvailable`; tooltip otherwise). `{{STOP_RULE}}` in that file becomes "for exactly one
card, then stop and report" (**One card**) or "until there is nothing left you can take"
(**Continuous**). The prompt box stays enabled as **EXTRA INSTRUCTIONS (OPTIONAL)** and is
appended as "Extra instructions from Riley for this session: ...". The model picker stays
enabled. Codex gets goal mode ticked automatically. The prompt add-ons (Loop, Elephant
Goldfish, Read CLAUDE.md, Simple com, Handoff, Approve PR, Review PR) are greyed out and do NOT apply
(Riley, 2026-12-12: the kickoff prompt carries its own instructions). Default tab title
"<project> board <agent>". A missing or unreadable kickoff file shows a message box.
The earlier headless runner (`script/agent-loop.mjs` in a tab, `LaunchAgentLoop`) was
deleted on 2026-12-12; its lock / Ctrl+C / close-guard machinery lives on in `Supervisors`.

Prompt composition order matters and is fixed in `LaunchWithPrompt()`:
`/loop <N>m /egm:egm-brainstorm Read CLAUDE.md first. Use the last available handoff… <Simple-com rule> <Fable rule> <prompt>` —
claude only parses a slash command at position 0, so `/loop` must come first and
the CLAUDE.md + handoff + simple-com instructions ride *inside* the looped prompt
(loop being on can't break it). The prepends are applied in reverse of display
order (Fable rule, then Simple-com, then handoff, then CLAUDE.md, then `/loop`)
so the final text reads top-down.

Dialog buttons are custom flat dark-theme buttons (`MakeDialogButton`) — default
WinForms buttons render black-on-grey and are unreadable on the dark forms.

## Where settings live (2026-12-12)
Per-user settings and caches are in `%APPDATA%\DevLauncher\` (`Settings.Dir`; override with
the `DEVLAUNCHER_SETTINGS_DIR` environment variable, for tests). The repo holds code, docs,
`.env.example` and `apps.txt` only.
- In the settings folder: `accounts.txt` (A/BA per project), `favorites.txt` (stars),
  `recent.txt` (launch times), `view.txt` (tiles/rows), `codex-models.json`,
  `claude-models.json`, `claudeba-models.json` (last successful model refresh),
  `logic-apps.txt`, `logic-apps-consumption.txt`, `secrets.txt`, `databricks-secrets.txt`,
  `databricks-secrets-audit.log`. All formats are unchanged. Also `transcriber-mic.txt` (new,
  never lived next to the exe).
- **Migration:** at startup `Settings.MigrateAll()` copies any of those files that still sit
  next to the exe into the settings folder if it has none yet. It copies, never moves.
- **Kept in the repo:** `apps.txt` (prompt overrides; it is launcher configuration that is
  reviewed like code). `.env` stays next to the exe, git-ignored, as before.
- Every name above stays in `.gitignore` so an old exe writing next to itself cannot put
  them back into git.
- `recent.txt`: a normal launch merges the file from disk first (newest time per project
  wins) and rewrites it; an `--open-session` request only appends one line. Reading takes
  the newest time per project, so duplicate lines are harmless.

## Folder viewer (the 📁 button)
Every tile, row, and favorites pill has a 📁 button that opens `FolderViewerForm`
— a dark VS Code-style browser for that project: explorer on the left, file
content on the right, draggable splitter between. Left side has two modes,
toggled by header pills:
- **FOLDER** — normal directory tree, lazy-loaded (children read only on expand,
  so node_modules can't stall it). Hidden items skipped.
- **MODIFIED** — every file flat, sorted by modified date desc. Skips `.git`,
  `node_modules`, `.vs`, `__pycache__`, `bin`, `obj`, `.idea` and caps at 2000
  rows (`MaxFlatFiles`). Rows are color-coded by recency (<24h cyan, <7d normal,
  older dim). Scans once per window, on first switch to the mode.
The header also has a **search box** (Ctrl+F focuses it): live name search over
all files *and* folders. One recursive scan builds a cached index (`EnsureIndex`,
shared with MODIFIED mode, same skips, newest first); results show in the list
pane — folders in cyan, "folder" in the size column, capped at 500
(`MaxSearchResults`). Esc or clicking a mode pill clears the search and restores
the mode. Folders open in Explorer on double-click.
Single-clicking a file shows it in the right pane (read-only, Consolas, with a
name/size/lines/modified strip). Binary files (NUL byte in the sample) and the
tail beyond 2 MB (`MaxPreviewBytes`) aren't rendered — the strip says so instead.
**⧉ COPY** puts the viewed file's full text on the clipboard; **⧉ PATH** copies
its full path (works for a selected folder too); **OPEN ↗** (or double-click on
the left) opens the file with its default app. The window opens
at up to 1400×880 (clamped to the working area).

## Logic Apps launcher (the 🧩 button)
Azure-blue 🧩 button in the header, left of the 🔑 token manager. Opens
`LogicAppsForm` — a searchable list of **both Standard workflows and Consumption
logic apps**; **single-clicking a name opens that item's designer in the Azure
portal** in the default browser. Search box filters live (case-insensitive
substring), Esc clears, Enter opens the selected/top match. Live count shown
("290 logic apps", "12 logic apps (of 290)" while filtering); the REPULL status
breaks it down as "N logic apps (X standard · Y consumption)". Each row carries
its type in a dim right-aligned badge ("standard" / "consumption") and is colored
by type — Standard cyan, Consumption amber. Items are `LaItem` objects (name +
`Consumption` flag + `Rg`) in the ListBox, so click/Enter hand the whole item to
`OpenWorkflow`.

- **Two kinds, two sources, two caches, two URLs:**
  - **Standard** workflows are the immediate subfolders of the logic-apps repo
    (`LOGIC_APPS_REPO` in `.env`, ~278). Cached in `logic-apps.txt`. Deep-link is
    the EMA `WorkflowMenuBlade` designer under the shared site
    (`AZURE_RESOURCE_GROUP` / `AZURE_LOGIC_APP_SITE` / `AZURE_LOGIC_APP_LOCATION`),
    `%2F`-escaped. Verified byte-exact against the known-good
    `Agave_AutoCompleteCalls-Migrated` link — don't reshape it.
  - **Consumption** logic apps are standalone `Microsoft.Logic/workflows`
    resources, **each in its own resource group**, enumerated across the
    subscription via `az resource list --resource-type Microsoft.Logic/workflows`.
    Cached in `logic-apps-consumption.txt` as `name|resourceGroup`. Deep-link is
    the classic resource blade `#@/resource/subscriptions/…/providers/
    Microsoft.Logic/workflows/<name>/logicApp` (the `logicApp` menu id is the
    consumption designer) using the item's **own** `Rg`, not `AZURE_RESOURCE_GROUP`.
- **↻ REPULL** first **`git pull`s the Standard repo** so the list is always
  current (the Standard source is a local folder scan, so a repo that's behind
  silently hides new workflows). The pull runs on a **background thread** (60s
  timeout, button disabled while it runs) via `git pull --ff-only --autostash`:
  `--ff-only` never merges or rewrites history, and `--autostash` sets aside and
  restores any uncommitted work, so **a pull can never wipe local changes** — if
  it can't fast-forward (diverged commits) it fails harmlessly and the scan uses
  whatever is on disk. Any skip/failure is appended to the final status as
  `(git pull skipped: …)` (via the `gitPullNote` field) so a stale list is never
  silent; `RunGit`/`GitPull` in `DevLauncher.cs` do the work. Then it rescans the
  repo for Standard (synchronous, fast) and rewrites `logic-apps.txt`, then fires
  the `az resource list` query for Consumption on a **background thread** (120s
  timeout) and rewrites `logic-apps-consumption.txt`. Cached Consumption entries
  stay visible during the query so the list never blanks. On open both caches load
  and merge; if both are empty it auto-repulls once (which now also git-pulls).
  Needs an interactive `az login` for the Consumption half; the Standard half
  works offline (the git pull just fails harmlessly with no network).
- **Staleness guards (2026-11-16, after the repo silently sat 120 commits behind and
  `Servbank_Take_To_New_Lead` never showed):**
  - **Freshness check on open** (`CheckFreshOnOpen`): a background `git fetch` +
    `rev-list --count HEAD..@{u}` (`BehindCount`). Behind → full REPULL automatically.
    Up to date or offline → `RescanStandardFromDisk()` (instant folder rescan, so a repo
    updated outside the launcher can't hide behind a stale cache). Offline shows amber.
  - **Self-heal for "untracked working tree files would be overwritten"**
    (`ClearIdenticalUntracked`): this git error was the original cause (local copies of
    `sessions/*.md` that GitHub also added). Each blocking file is compared by git blob
    hash (`hash-object` vs `rev-parse @{u}:path`, so CRLF settings don't matter); only if
    ALL are identical are they deleted and the pull retried. Any file that differs is left
    untouched and named in the warning.
  - **Loud warnings**: `gitPullNote` now goes FIRST in the status (via `FinalStatus`) and
    turns green to amber; after any pull, `BehindCount` confirms the repo is level with
    GitHub. The status label is 3 lines tall (was 1, which truncated the note).
  - `RunGit` drains stderr asynchronously (avoids a pipe-buffer deadlock).
  - Test harness pattern: a console exe that `Assembly.LoadFrom`s DevLauncher.exe, creates
    `LogicAppsForm` by reflection and prints the `status` label - with its own `.env`
    next to it pointing at a throwaway bare-repo + behind clone. Scenarios covered:
    identical duplicate (heals), differing duplicate (kept, amber), up to date, offline.
- **Config is `.env`-only** — nothing sensitive is compiled into the source. The
  literals passed to `Env.Get(...)` are non-secret fallbacks (empty for the
  Azure ids), so a missing `.env` degrades gracefully: Standard needs the repo
  path + site; Consumption needs only `AZURE_SUBSCRIPTION_ID`. Missing config
  shows a "configure .env" status rather than leaking values.

## Token manager (the 🔑 button)
Gold 🔑 button in the header, right of the 🧩 launcher. Opens `SecretGrabberForm`
(window titled **Token Manager**) — GET a secret from the production Key Vault
**and** SET a new value back into it, both via the `az` CLI on a background thread.
Vault name from `.env` (`KEYVAULT_NAME`). Every vault call also passes `--subscription` (`KEYVAULT_SUBSCRIPTION_ID`, else `AZURE_SUBSCRIPTION_ID`, GUID-checked; built once as `VaultArgs`), so it always uses the Insellerate login even when another `az` account (e.g. Modern Tech Wizards) is the default. Without it the vault answers `(Unauthorized) AKV10032: Invalid issuer` (wrong tenant, not missing rights; 2026-12-04). Requires an interactive `az login` with
Key Vault Secrets access (Secrets User for GET, Secrets Officer for SET).

- **Searchable secret list.** The SECRET NAME box doubles as a search box: typing
  filters a live dropdown (`secretList`) of the vault's secret **names** below it
  (case-insensitive substring; a count label shows "N secrets" / "M of N"). Single-
  clicking a name (or Enter on a selected one) fills the name box and immediately
  GETs it; Down-arrow from the name box jumps into the list. The names come from
  `az keyvault secret list --query "[].name" -o tsv` and are cached in `secrets.txt`
  (names only, never values — git-ignored). **↻ LIST** re-queries the vault and
  rewrites the cache (60s timeout, buttons disabled while it runs, background
  thread). On open the cache loads; if it's empty the form lists once automatically.
- **GET** runs `az keyvault secret show --query value -o tsv` for the named secret
  and fills the VALUE box (masked; 👁 reveals, ⧉ COPY copies). Unchanged behavior.
- **SET** writes the VALUE box back under SECRET NAME (`az keyvault secret set`),
  creating the secret or adding a new version. **Guards:**
  - A confirm dialog fires first — SET is destructive/outward-facing (it overwrites
    the value the vault returns for that name).
  - The value is passed to `az` via a **temp `--file`**, not the command line, so
    arbitrary characters can't break shell quoting or inject. The temp file is
    written UTF-8-no-BOM and **deleted in a `finally`** so the secret never lingers
    on disk.
  - The secret NAME is validated to `[0-9a-zA-Z-]` (same rule as GET) before it's
    interpolated into the `cmd.exe` arg — so the name is injection-safe too.
- The VALUE box is now editable; its `TextChanged` keeps `currentValue` in sync so
  ⧉ COPY always copies exactly what's shown (fetched or freshly typed).
- **➕ ADD NEW SECRET section** (below COPY): its own NAME + VALUE boxes (value masked,
  👁 reveals) and an **ADD** button. `DoAdd()` refuses a name already in the cached
  list, confirms, then on a background thread: (1) `az keyvault secret show` to make
  sure the name is really free (anything but `SecretNotFound` aborts, so ADD can
  **never overwrite** — that's SET's job), (2) `secret set` via the same temp
  `--file` trick (deleted in `finally`), (3) **reads the value back and compares it
  to what was typed**. Green "Verified" only when the read-back matches; then the
  boxes clear and the name joins the searchable list + `secrets.txt`. Shared helpers:
  `RunAz` (sync az call with timeout) and `ValidSecretName`.

## Databricks Secrets browser (the 🧱 button)
Databricks-red 🧱 button in the header, left of the 🧩 Logic Apps launcher. Opens
`DatabricksSecretsForm` — a searchable list of **every secret scope/key in the
workspace**; single-clicking (or Enter/▶ GET on) an entry fetches that secret's
**value** (masked; 👁 reveals, ⧉ COPY VALUE copies; ⧉ scope/key copies the
`scope/key` path). **Read-only — it never writes a secret** (no SET, unlike the
🔑 Key Vault manager).

- **Talks to the Databricks REST API directly with a PAT** — no CLI or `az`/
  `databricks` login needed. `DATABRICKS_HOST` + `DATABRICKS_TOKEN` come from
  `.env`; requests send `Authorization: Bearer <token>` over TLS 1.2 via
  `HttpWebRequest`. JSON is parsed with `JavaScriptSerializer`
  (**needs `/r:System.Web.Extensions.dll`** at build — see the rebuild command).
- **↻ LIST enumerates everything**: `GET /api/2.0/secrets/scopes/list`, then
  `GET /api/2.0/secrets/list?scope=<s>` per scope, on a background thread. Each
  scope is wrapped in try/except — a scope the token can't read is reported in the
  status ("N scope(s) not readable") instead of failing the whole list. Results
  cache to `databricks-secrets.txt` (`scope\tkey` per line, **names only**).
- **GET one value**: `GET /api/2.0/secrets/get?scope=<s>&key=<k>` on a background
  thread; the response `value` is base64 — decoded to UTF-8 text for display.
  Values come back for scopes the token has READ ACL on (verified working for
  both `DATABRICKS`- and `AZURE_KEYVAULT`-backed scopes on the prod workspace).
- **Search is client-side** over the cached list (scope OR key substring, case-
  insensitive) so typing never hits the API — only ↻ LIST and GET do. This is
  the desktop equivalent of the spec's "cache 5 min / don't hammer on keystroke".
- **Audit**: every LIST and GET appends one line (`UTC-timestamp  user=<name>
  ACTION`) to `databricks-secrets-audit.log`, best-effort (never blocks the op).
- **Config is `.env`-only** — empty fallbacks in code, so a missing host/token
  shows a "configure .env" status and disables the buttons rather than leaking.

## Talk instead of type (🎤 TALK in the launch dialog, 2026-12-17)
`DictationBar`, directly above the prompt box in the launch dialog (✎). **TALK** starts, **STOP**
ends and sends the audio to OpenAI; the words are inserted in the prompt at the cursor. Riley
asked for it here and not as a separate window (2026-12-17).
- **Config (`.env`)**: `OPENAI_API_KEY` (copied from `aithena-llm/.env`), optional
  `OPENAI_TRANSCRIBE_MODEL` (default `whisper-1`).
- **Capture** (`MicRecorder`): Windows `waveIn` API by P/Invoke, 16 kHz mono 16-bit, 40 ms buffers
  on a background thread. No extra DLLs. The microphone choice is kept in `transcriber-mic.txt`
  in the settings folder (empty = Windows default).
- **Sound wave** (`WaveView`): one bar per 40 ms buffer, height = loudness in decibels
  (-55 dB to -8 dB). Status says "I can hear you", "quiet right now", or after 3 s with no
  sound, "I can't hear anything".
- **START while talking** finishes the text first and then launches (`FinishThen`); if no words
  arrive it does not launch. Closing with an unfinished recording asks first.
- **Silence is never sent** (under 0.2 s in total above `HeardLevel`): Whisper invents sentences
  from silence.
- **Long recordings** are cut into pieces of at most 10 minutes at the quietest moment (`Cuts`),
  because the API refuses files over 25 MB. Recording stops by itself at 2 hours.
- **Failures keep the recording** in memory (`pending`): TALK becomes TRY AGAIN and DISCARD
  RECORDING appears. Audio is never written to disk.
- Board mode keeps the bar (for the extra instructions); supervisor mode greys it out.
- **Testing**: load the exe by reflection, put 16 kHz PCM in `pending` and call `Transcribe()`
  (`.env` must sit next to the test exe). Use `PrintWindow` for screenshots; `DrawToBitmap`
  draws dropdowns white.

## Files and screenshots in the prompt (`PromptBox`, 2026-12-22)
The launch dialog's prompt box is a `PromptBox` (a `TextBox` subclass).
- **Drag in files or folders** (or copy them in Explorer and Ctrl+V): their full paths are
  inserted at the cursor, one per line, in double quotes when they contain a space. A drop never
  replaces selected text.
- **Paste a picture** (Ctrl+V, Shift+Insert): saved as `screenshot-<date>-<time>.png` in
  `%APPDATA%\DevLauncher\screenshots\`, and `[Screenshot: <path>]` goes in the text. The session
  opens the file from that path. Right-click > Paste is greyed out by Windows when the clipboard
  holds only a picture. Nothing deletes these files automatically (a resumed session may need them).
- **Text wins** when the clipboard has both text and a picture (Excel, Word).
- Works for Claude and Codex, and in board mode's extra instructions; off in supervisor mode.
- `Launch()` no longer turns curly quotes in the prompt into ASCII, because that broke the path
  of a file with a curly apostrophe in its name. `PsLiteral` doubles them instead.
- Testing the clipboard: wait about 500 ms after setting it. Windows locks it briefly, and an
  immediate WM_PASTE comes back empty even in a plain `TextBox`.

## Tiles vs rows (the ▦ / ☰ toggle)
The header has a view toggle next to search. **Tiles** is the classic grid;
**rows** renders each project as a full-width line (name · path · modified date
· ★ ✎ 📁). Both carry `AppEntry` in `Control.Tag`, so search/filter/MRU work in
either mode. Rows restretch on window resize. Persisted in `view.txt`;
`BuildGrid()` rebuilds the whole grid whenever the mode flips.

## Per-project account (the A / BA button)
Each tile and row has a small account toggle in its action group (left of ★). It shows
**A** (the default `claude` account, understated grey) or **BA** (the second account
`claudeba`, glowing amber). Clicking it flips the project between the two and **auto-saves**
immediately to `accounts.txt` — no dialog. `claudeba` is a PowerShell profile function that
points `CLAUDE_CONFIG_DIR` at the second account and adds `--dangerously-skip-permissions`;
it sets its own config dir *after* the tab's `envScrub` wipes `CLAUDE*` vars, so the switch
survives. `Launch()` calls `AccountFor(app)` to pick the CLI: an explicit `accounts.txt`
entry wins; otherwise the legacy names `mixotrophic`/`rileys-orchestrator` default to
`claudeba`; otherwise `claude`. Adding a third account is a one-line change to `SecondCli`
plus turning the toggle into a cycle (see `ToggleAccount`).

## Look & feel
Neon-dark theme throughout: near-black base (`#070D1A`), cyan accents (`#22D3EE`),
palette colors used as *accents* (gradient wash + left edge bar painted in
`Paint` handlers) over dark tiles rather than solid tile fills. Favorites pills
are cyan capsules with a glowing outline. Tile names auto-shrink
(`FitTileFont`, 11.5pt→8pt, two-line wrap) so long project names are never cut
off. The main window opens at up to 1280×820 (clamped to the working area).

## Favorites bar
Each tile/row has a ★ toggle (in the action button group with ✎ and 📁). Starring
pins the project as a neon capsule pill on a favorites bar between the header and
the grid; pills launch on click and are in **alphabetical order** by name (Riley, 2026-12-20;
was folder modified date). Each pill carries its own ✎ (custom-prompt launch dialog) and 📁
(folder viewer) buttons on its right edge.
Persisted as folder paths in `favorites.txt`; the bar hides when nothing is starred.

## Search + ordering
- The header has a search box (top-right): typing filters tiles by name,
  **Enter launches the top visible match**, **Esc clears**. The ➕ New Project tile
  hides while a search is active.
- **While searching, starred matches come first** (Riley, 2026-12-20), each group keeping
  its normal order; Enter therefore launches the top starred match. `ApplyFilter` saves the
  grid order in `unsearchedOrder` when a search starts and puts it back when the box is cleared.
- **Tiles = all folders under `C:\Dev`**, ordered by folder `LastWriteTime`
  (most recently modified first). Hidden folders are skipped. `LoadApps()` scans
  the folder on startup — no list to maintain. Every `Launch()` still stamps
  `recent.txt` and moves its tile to the front for the current session. Tiles
  carry their `AppEntry` in `Control.Tag`; the filter keys off that.

## Customizing a tile's prompt
Edit `apps.txt` (overrides only — folders show up without an entry). One entry per
line, `#` lines are comments:
```
Name | C:\Path\To\Folder | What Claude should do first (the initial prompt)
```
Matched to a folder by path. Reopen the launcher to pick up changes. Keep `|` out
of the prompt text (it's the delimiter). An apps.txt entry pointing outside
`C:\Dev` still gets a tile (appended after the scanned folders).

## Rebuilding the exe (only when DevLauncher.cs changes)
```powershell
$csc = "$env:WINDIR\Microsoft.NET\Framework64\v4.0.30319\csc.exe"
Get-Process DevLauncher -ErrorAction SilentlyContinue | Stop-Process -Force   # release the file first
& $csc /nologo /target:winexe /out:DevLauncher.exe /win32icon:DevLauncher.ico `
    /r:System.Windows.Forms.dll /r:System.Drawing.dll /r:System.Web.Extensions.dll DevLauncher.cs
```
Build target is .NET Framework `csc` (always present on Windows). `winexe` = no console window.

## Gotchas / hard-won notes
- **Taskbar pinning must be the exe, not a PowerShell host.** Earlier versions launched
  PowerShell and the pin captured PowerShell instead. The exe owns its own window now —
  don't reintroduce a "launch powershell then exit" stub.
- **Windows 11 (24H2) blocks programmatic pinning** of both taskbar AND Start (`Access denied`).
  Pinning is a manual right-click → Pin to taskbar. Don't waste time scripting it.
- **Pasted prompts need TWO escaping layers — both were once missing.** A prompt pasted from
  Outlook/Word hits two distinct Windows quoting traps; `Launch()` now handles both (see the
  helpers above it). Verified end-to-end against the real `claude.exe`.
  1. *Curly "smart" quotes (PowerShell layer).* PowerShell treats the Unicode curly single-quotes
     (U+2018/2019/201A/201B) as string delimiters too — not just ASCII `'`. A curly apostrophe
     ("I've", "don't") closed the `claude -- '...'` string early and the rest got parsed as
     PowerShell code (`ampersand not allowed` / `missing terminator`). For name/path,
     `NormalizeQuotes()` maps the curly singles to ASCII `'` BEFORE doubling. For the prompt,
     `PsLiteral()` doubles each one as it is, so the text (and any file path in it) stays exact.
  2. *Double-quote stripping (native-arg layer).* Windows PowerShell 5.1 wraps a native-command arg
     with spaces in `"..."` but does NOT escape the arg's own `"`, so a JSON/quoted prompt loses its
     quotes and then word-splits on the now-unquoted spaces — `claude` receives only the first chunk
     and the prompt looks "cut off" (e.g. `{ objection: Already`). `WinArgInner()` applies the
     standard `CommandLineToArgvW` escaping (`"` -> `\"`, backslash-run doubling). Only the **prompt**
     needs this (it's the only field passed to `claude.exe` as an argv element); name/path are
     consumed by PowerShell itself. So: prompt = `WinArgInner` then `PsLiteral` (both layers), name/path =
     `PsSingleQuote` (curly + `'`->`''` only). Don't collapse these back to a bare
     `.Replace("'", "''")`.
- **Launching the launcher from inside a Claude Code session used to taint every tab.**
  A DevLauncher started from a Claude session inherits `CLAUDE_CODE_CHILD_SESSION` (new
  claude thinks it's a nested child → "Transcript saving is off" warning) plus the
  color-suppressing vars Claude Code sets for subprocesses (claude UI loses its colors) —
  and passes them to every tab it opens. `Launch()` now scrubs `CLAUDE*`, `NO_COLOR`, and
  `FORCE_COLOR` from the tab's environment (the `envScrub` block) before starting claude,
  so launches are clean no matter where the launcher was started from.
- **Huge prompts can't ride the command line — there are TWO length limits, handled
  separately.** Windows caps a command line around 32K chars. `Launch()` handles prompts in
  three tiers (the launch dialog's prompt box itself is uncapped — `MaxLength = 0`):
  1. **Small** (escaped ≤ `InlinePromptMax`, 1500): passed inline, verbatim.
  2. **Medium** (1500 < escaped ≤ `CmdLinePromptMax`, 31000): the *outer* `-EncodedCommand`
     (UTF-16LE + Base64) would blow past 32K, so the prompt is written to
     `%TEMP%\DevLauncher\prompt-<guid>.txt`; the tab reads it into `$__p`, deletes it, and
     runs `claude -- $__p`. The file holds the `WinArgInner`-escaped text (NOT the raw
     prompt): PowerShell passes a variable to a native exe without escaping embedded `"`, so
     the argv escaping must already be baked in — same trick as the inline path, minus the
     single-quote layer. **This only shrinks the OUTER command** — the prompt still lands on
     `claude.exe`'s own command line, so it can't fix tier 3.
  3. **Too large for claude.exe's own argv** (escaped > `CmdLinePromptMax`): otherwise the
     final `claude`/`claudeba` invocation fails *inside the tab* with Win32 206 (*"The
     filename or extension is too long"*) — the profile function calls `claude.exe` with the
     prompt as an argument, and that command line overflows. So `Launch()` writes the **raw**
     prompt to `<project>\.devlauncher-prompt-<guid>.md` and passes claude a short note
     telling it to read that file and delete it. The argv stays tiny, so a prompt can be any
     size. Trade-off: a tier-3 prompt is read from a file rather than received directly, so a
     leading slash command (e.g. `/loop`) in an oversize prompt won't be parsed — rare, since
     oversize prompts are pasted mega-prompts, not slash commands.
- The icon is generated with `System.Drawing`; `DrawString` needs a `RectangleF`, not a `Rectangle`.
- XAML in the old PS version needed `xmlns:x` declared or `x:Name` fails to parse (legacy file only).
