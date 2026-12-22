# base44 sandbox write

Create or overwrite a file in an app's remote sandbox.

## Syntax

```bash
npx base44 sandbox write <path> [options]
```

## Arguments

| Argument | Description | Required |
|----------|--------------|----------|
| `<path>` | File path relative to the app root | Yes |

## Options

| Option | Description | Required |
|--------|-------------|----------|
| `--content <content>` | File content (if omitted, read from stdin) | No* |
| `--overwrite` | Overwrite the file if it already exists | No |
| `--branch <name>` | Target an app branch by exact name instead of `main` (global flag) | No |

\* Provide `--content` or pipe the content via stdin; the command fails if neither is given and stdin is a TTY.

## Examples

```bash
echo "hello" | npx base44 sandbox write notes.txt
npx base44 sandbox write notes.txt --content "hello" --overwrite
cat ./local/file.ts | npx base44 sandbox write src/file.ts --overwrite
```

## Notes

- CLI form of the `write_file` sandbox tool (base44-remote-dev skill) — same behavior and error codes.
- Never silently clobbers: writing to a path that already exists without `--overwrite` fails.
- Prefer `sandbox edit` over `sandbox write` for existing files — surgical edits avoid clobbering and produce a reviewable diff.
- **Writes are committed but not checkpointed.** Only checkpoints appear in the builder's version history, and a Restore or Revert there rolls the app back to the last checkpoint, discarding everything written after it — including this write. Run `npx base44 sandbox checkpoint` when you finish a unit of work and always before you stop.
