# base44 sandbox edit

Apply exact old→new string edits to a file in an app's remote sandbox.

## Syntax

```bash
npx base44 sandbox edit <path> [options]
```

## Arguments

| Argument | Description | Required |
|----------|--------------|----------|
| `<path>` | File path relative to the app root | Yes |

## Options

| Option | Description | Required |
|--------|-------------|----------|
| `--edits-json <json>` | JSON array of edits (if omitted, read from stdin) | No* |
| `--dry-run` | Return the unified diff without writing | No |
| `--branch <name>` | Target an app branch by exact name instead of `main` (global flag) | No |

\* Provide `--edits-json` or pipe it via stdin; the command fails if neither is given and stdin is a TTY.

Each edit is `{ "old_text": "...", "new_text": "...", "replace_all"?: true }`. `old_text` must be a non-empty string and must be unique in the file unless `replace_all` is set. All edits in a call apply atomically (all-or-nothing).

## Examples

```bash
echo '[{"old_text":"foo","new_text":"bar"}]' | npx base44 sandbox edit src/x.ts
npx base44 sandbox edit src/x.ts --dry-run --edits-json '[{"old_text":"a","new_text":"b","replace_all":true}]'
npx base44 sandbox edit --branch feature-login src/App.jsx --edits-json '[{"old_text":"Welcome","new_text":"Welcome back"}]'
```

## Notes

- CLI form of the `edit_file` sandbox tool (base44-remote-dev skill) — same behavior and error codes (e.g. `EDIT_TEXT_NOT_FOUND`, `EDIT_TEXT_NOT_UNIQUE` — make `old_text` unique or pass `replace_all`).
- Preferred over `sandbox write` for existing files — surgical edits avoid clobbering and produce a reviewable diff.
- Use `--dry-run` to confirm the diff before committing to a change, especially for multi-edit calls.
- **Writes are committed but not checkpointed.** Only checkpoints appear in the builder's version history, and a Restore or Revert there rolls the app back to the last checkpoint, discarding everything written after it — including this edit. Run `npx base44 sandbox checkpoint` when you finish a unit of work and always before you stop.
