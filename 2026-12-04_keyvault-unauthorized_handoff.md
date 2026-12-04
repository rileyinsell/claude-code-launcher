# 2026-12-04 - Token Manager "Unauthorized" on add-secret

## What happened
Riley got "Unauthorized" adding a secret with the Token Manager (key button).

## Root cause (verified)
- The `az` CLI default account was `riley@moderntechwizards.com` (Modern Tech Wizards tenant).
- Token Manager runs `az keyvault secret ...` with no `--subscription`, so it used the MTW login.
- Key Vault rejected it: `(Unauthorized) AKV10032: Invalid issuer` - wrong tenant, not missing rights.
- Same command with `--subscription "Ins Production Environment"` lists 1874 secret names fine.
- Riley (rcohen@insellerate.com) holds **Key Vault Secrets Officer** on `ins-prod-lg-kv-usw`, so add/set will work on the right account.

## What changed (follow-up, same day: option 2 chosen)
- `DevLauncher.cs`: new `VaultSub` / `VaultArgs`; all 6 `az keyvault secret` calls (list, show, set, ADD's check/set/read-back) now pass `--subscription <id>` from `KEYVAULT_SUBSCRIPTION_ID` (else `AZURE_SUBSCRIPTION_ID`), GUID-validated.
- Exe rebuilt; CLAUDE.md Token manager section documents it.
- Verified with Modern Tech Wizards still the default az account: LIST returned 1874 names, GET of a known secret succeeded. (A reflection test can't see `.env` because `Env` reads it next to `Application.ExecutablePath`, i.e. the host process; tested the exact command form instead.)
- ADD/SET not exercised end to end (would write to prod); Riley holds Secrets Officer, so it should succeed.

## Blocked on
Nothing.

## Suggested next prompt
"Open the Token Manager and confirm my new secret added with a green Verified."