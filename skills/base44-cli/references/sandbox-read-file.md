# base44 sandbox read

Read file contents from an app's remote sandbox.

## Syntax

```bash
npx base44 sandbox read <paths...> [options]
```

## Arguments

| Argument | Description | Required |
|----------|--------------|----------|
| `<paths...>` | One or more file paths relative to the app root | Yes |

## Options

| Option | Description | Required |
|--------|-------------|----------|
| `--offset <n>` | 1-based start line | No |
| `--limit <n>` | Max lines to return from offset | No |
| `--branch <name>` | Target an app branch by exact name instead of `main` (global flag) | No |

## Examples

```bash
npx base44 sandbox read AGENTS.md
npx base44 sandbox read src/App.jsx src/main.jsx
npx base44 sandbox read src/App.jsx --offset 100 --limit 50
npx base44 sandbox read --branch feature-login src/App.jsx
```

## Notes

- CLI form of the `read_file` sandbox tool (base44-remote-dev skill) — same behavior and error codes.
- Prefer `--offset`/`--limit` on large files instead of pulling the whole file into context.
- Paths are confined to the app directory — traversal or absolute paths are rejected.
- Read-only — nothing to checkpoint.
