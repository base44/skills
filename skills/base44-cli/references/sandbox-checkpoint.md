# base44 sandbox checkpoint

Save a restore point in the builder's version history for an app's remote sandbox. Run this after each unit of work.

## Syntax

```bash
npx base44 sandbox checkpoint [options]
```

## Options

| Option | Description | Required |
|--------|-------------|----------|
| `--name <name>` | Optional title, ideally a short summary of what changed (defaults to an auto-generated title) | No |
| `--branch <name>` | Target an app branch by exact name instead of `main` (global flag) | No |

## Examples

```bash
npx base44 sandbox checkpoint
npx base44 sandbox checkpoint --name "before refactor"
npx base44 sandbox checkpoint --branch feature-login --name "wired up login form"
```

## Notes

- CLI form of the `create_checkpoint` sandbox tool (base44-remote-dev skill).
- **Why this matters:** sandbox writes (`sandbox write`, `sandbox edit`, file changes from `sandbox run`) are committed but not checkpointed. Only checkpoints appear in the builder's version history, and a Restore or Revert there rolls the app back to the *last checkpoint* — discarding everything written after it, with no way to recover it. Run `sandbox checkpoint` when you finish a unit of work, and always before you stop working, so the user's next Restore/Revert lands on your work instead of erasing it.
- Pending changes are flushed and committed first, so the checkpoint always anchors to your latest code.
- If a recent auto-commit can't yet be confirmed durable, the server may refuse with a retryable "flush pending" condition rather than checkpoint stale state — retry shortly after.
- A short, descriptive `--name` helps the user pick the right version later; omit it and the server auto-generates one.
