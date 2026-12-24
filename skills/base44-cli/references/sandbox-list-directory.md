# base44 sandbox ls

List directory entries in an app's remote sandbox.

## Syntax

```bash
npx base44 sandbox ls [path] [options]
```

## Arguments

| Argument | Description | Required |
|----------|--------------|----------|
| `[path]` | Directory relative to the app root (default: app root) | No |

## Options

| Option | Description | Required |
|--------|-------------|----------|
| `--recursive` | List nested entries | No |
| `--max-depth <n>` | Max depth when recursive (1-10, default 3) | No |
| `--include-hidden` | Include dotfiles | No |
| `--branch <name>` | Target an app branch by exact name instead of `main` (global flag) | No |

## Examples

```bash
npx base44 sandbox ls
npx base44 sandbox ls src/pages
npx base44 sandbox ls --recursive --max-depth 2
npx base44 sandbox ls --include-hidden
npx base44 sandbox ls --branch feature-login src
```

## Notes

- This is the CLI form of the `list_directory` sandbox tool described in the base44-remote-dev skill — same behavior and error codes, shorter command name.
- Resolves the app from `--app-id`, `BASE44_APP_ID`, or a local `.app.jsonc` — no `config.jsonc` required.
- Without `--branch`, targets the app's `main` branch; the name must match one of the active branches from `npx base44 branches list`.
- `--max-depth` only applies with `--recursive`.
- Read-only — nothing to checkpoint.
