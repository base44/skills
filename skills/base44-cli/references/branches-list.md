# base44 branches list

List an app's `main` branch plus every active branch name, for use with `--branch`.

## Syntax

```bash
npx base44 branches list
```

## Options

| Option | Description | Required |
|--------|-------------|----------|
| (none) | | |

## Examples

```bash
npx base44 branches list
npx base44 branches list --json
```

```bash
$ npx base44 branches list
main (active)
feature-login (active)

└ 2 branches
```

With `--json`:

```bash
$ npx base44 branches list --json
{"branches":[{"name":"main","status":"active"},{"name":"feature-login","status":"active"}]}
```

## Notes

- `main` is always listed first and is synthetic — it isn't fetched from the server, it just represents the app's default branch.
- Every other row comes from the server and is filtered to `status: "active"` — merged or deleted branches are omitted.
- The names this prints are exactly what the global `--branch <name>` flag expects (sandbox commands, `sessions import`). A name that doesn't match an active branch, or matches more than one, is rejected by the consuming command, not by `branches list` itself.
- Requires authentication and an app context (`--app-id`, `BASE44_APP_ID`, or a local `.app.jsonc`), like other app-scoped commands.
