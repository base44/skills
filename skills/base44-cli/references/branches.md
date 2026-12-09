# base44 branches

Discover an app's branches, for use with the global `--branch <name>` option.

## Syntax

```bash
npx base44 branches list
```

## Authentication

**Required**: Yes. If not authenticated, you'll be prompted to login first.

## What It Does

Lists the app's branch names and statuses: `main` (the app's primary branch, always listed first and always `active`) plus every other `active` branch the app has.

## Example

```bash
$ npx base44 branches list

main (active)
feature-login (active)

2 branches
```

Pass the global `--json` flag for a machine-readable result:

```bash
$ npx base44 branches list --json
{"branches":[{"name":"main","status":"active"},{"name":"feature-login","status":"active"}]}
```

## Requirements

- Must be run from a linked Base44 project directory, or with `--app-id <id>` / `BASE44_APP_ID` set
- Must be authenticated

## Notes

- Branches that have been merged or deleted are not listed
- A branch's exact name (not its id) is what the global `--branch <name>` option expects
- `--branch` is only accepted by commands that support it — currently the `sandbox` commands (`ls`, `read`, `write`, `edit`, `grep`, `run`, `checkpoint`) and `sessions import` (which accepts it multiple times)
- Passing `--branch` to a command that doesn't support it is an error: `--branch is not supported by this command`
- `main` needs no `branches list` lookup — it's always a valid `--branch main`, even if `branches list` is slow or fails
