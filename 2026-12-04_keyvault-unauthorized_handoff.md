# 2026-12-04 - Token Manager "Unauthorized" on add-secret

## What happened
Riley got "Unauthorized" adding a secret with the Token Manager (key button).

## Root cause (verified)
- The `az` CLI default account was `riley@moderntechwizards.com` (Modern Tech Wizards tenant).
- Token Manager runs `az keyvault secret ...` with no `--subscription`, so it used the MTW login.
- Key Vault rejected it: `(Unauthorized) AKV10032: Invalid issuer` - wrong tenant, not missing rights.
- Same command with `--subscription "Ins Production Environment"` lists 1874 secret names fine.
- Riley (rcohen@insellerate.com) holds **Key Vault Secrets Officer** on `ins-prod-lg-kv-usw`, so add/set will work on the right account.

## What changed
Nothing in code. No commits. (This file only.)

## Options
1. Quick: `az account set --subscription "Ins Production Environment"` (but flips the default for MTW work too).
2. Durable: have Token Manager pass `--subscription <AZURE_SUBSCRIPTION_ID>` (already in `.env`) on every keyvault call, so it ignores whichever account is default.

## Blocked on
Riley's pick between option 1 and 2.

## Suggested next prompt
"Make the Token Manager always use the Insellerate subscription from .env, rebuild, and verify a GET works while MTW is the default az account."
