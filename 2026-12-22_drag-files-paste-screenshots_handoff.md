# 2026-12-22 - Drag files and paste screenshots into the launch prompt

## What happened
Riley asked to drag a file into the launch dialog's prompt box and see its path, and to paste a
screenshot there so the new session gets it.

## What changed
- `DevLauncher.cs`: new `PromptBox` (drag and drop, paste of pictures and copied files). The
  text insertion helper moved there from `DictationBar`. The hint under the box mentions both.
- `Launch()` keeps curly quotes in the prompt exactly (`PsLiteral`), so a file with a curly
  apostrophe in its name still has a working path.
- `DevLauncher.exe` rebuilt. `CLAUDE.md` updated ("Files and screenshots in the prompt").
- Commit: see `git log` (message "Launcher: drag files and paste screenshots into the prompt").

## Tested
Harness against a scratch build with a throwaway settings folder:
- Drop handler with a file and a folder, picture paste (bitmap and PNG), copied file, text plus picture.
- Launch path through a fake terminal, short and long prompt with quotes, curly apostrophe and a
  screenshot path: the text received matched exactly.
- A real `claude -p` session read the words in a pasted test picture.
- Not tested: a real mouse drag from Explorer (the drop code was called directly), and a Codex session.

## Decided
- Screenshots go to `%APPDATA%\DevLauncher\screenshots\`, not the project, so they cannot be
  committed by accident. They are not deleted automatically.

## Blocked
Nothing. Dev Launcher was open during the rebuild; it has to be closed and reopened once.

## Suggested next prompt
"Add a cleanup for pasted screenshots older than 30 days."
