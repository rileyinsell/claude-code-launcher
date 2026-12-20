# 2026-12-20 - Pinned bar in ABC order, starred first in search

## What happened
Riley asked for two changes to the launcher:
1. The pinned (favorites) bar sorted alphabetically instead of by folder modified date.
2. When searching, starred projects always show first.

## What changed
- `DevLauncher.cs`
  - `RebuildFavBar`: pills ordered by name, case-insensitive.
  - `ApplyFilter`: while the search box has text, starred matches move to the front (each
    group keeps its usual order). The pre-search grid order is saved in `unsearchedOrder`
    and restored when the search is cleared. `BuildGrid` resets it; a launch mid-search
    updates the saved order; starring/unstarring mid-search re-sorts.
- `DevLauncher.exe` rebuilt. `CLAUDE.md` updated (Favorites bar, Search + ordering).
- Commit: see `git log` (message "Launcher: pinned bar in ABC order, starred first in search").

## Tested
Reflection harness against the built exe with a throwaway settings folder
(3 favorites): pinned bar read `Aithena-Admin, aithena-score, aquasignal`; searching
"a" and "ai" put starred matches on top; clearing the search restored the exact
original order. Riley's real favorites file was not touched.

## Decided
- Alphabetical is case-insensitive.
- With an empty search box the grid order is unchanged (starred-first applies only while searching).

## Blocked
Nothing.

## Suggested next prompt
"Open the launcher and confirm the pinned bar and search order look right."
