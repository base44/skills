# base44 sandbox grep

Search files for a pattern in an app's remote sandbox.

## Syntax

```bash
npx base44 sandbox grep <pattern> [options]
```

## Arguments

| Argument | Description | Required |
|----------|--------------|----------|
| `<pattern>` | Search pattern | Yes |

## Options

| Option | Description | Required |
|--------|-------------|----------|
| `--path <path>` | Subtree to search, relative to the app root | No |
| `--no-regex` | Treat the pattern as a literal string, not a regex (pattern is a regex by default) | No |
| `--case-sensitive` | Case-sensitive match | No |
| `--glob <glob>` | File glob filter, e.g. `"*.tsx"` | No |
| `--max-results <n>` | Maximum number of match lines to return | No |
| `--branch <name>` | Target an app branch by exact name instead of `main` (global flag) | No |

## Examples

```bash
npx base44 sandbox grep "useEffect"
npx base44 sandbox grep "TODO" --path src --glob "*.tsx"
npx base44 sandbox grep "foo.*bar" --case-sensitive --max-results 20
npx base44 sandbox grep "literal[string]" --no-regex
```

## Notes

- CLI form of the `grep` sandbox tool (base44-remote-dev skill) — same behavior and error codes.
- The pattern is treated as a regex unless `--no-regex` is passed.
- Matching is case-insensitive unless `--case-sensitive` is passed.
- Read-only — nothing to checkpoint.
