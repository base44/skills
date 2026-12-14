# base44 whoami

Display the currently authenticated user.

## Syntax

```bash
npx base44 whoami
```

## Authentication

**Required**: No — `whoami` never starts the login flow itself. If you're not logged in, it fails fast with an error and hints to run `npx base44 login` (or set `BASE44_API_KEY` / `BASE44_ACCESS_TOKEN` + `BASE44_REFRESH_TOKEN`), rather than prompting interactively.

## What It Does

- If a workspace API key is present (`BASE44_API_KEY` env var, prefixed `b44k_`), reports that instead of a logged-in user
- Otherwise, reads stored authentication data and displays the email of the currently logged-in user
- If logged into a non-default host (via `npx base44 login --hostname <host>`), appends `on <host>` to the output

## Output

```bash
$ npx base44 whoami
Logged in as: user@example.com
```

Logged into a non-default host:

```bash
$ npx base44 whoami
Logged in as: user@example.com on staging.base44.com
```

With a workspace API key set:

```bash
$ npx base44 whoami
Using workspace API key: b44k_abcd12
```

## Use Cases

- Verify you're logged in before running other commands
- Check which account you're currently using
- Confirm authentication is working properly
- Useful in scripts or CI checks to verify credentials

## Notes

- If you're not logged in, the command fails with an error (it does not start an interactive login) — run `npx base44 login` first
- The email displayed matches your Base44 account email
- If `BASE44_API_KEY` is set to a workspace API key, `whoami` reports the key (truncated) instead of an email — no interactive login is needed in that case
- The host suffix only appears when logged into a non-default host; the default `app.base44.com` is never shown
