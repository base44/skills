# base44 sandbox run

Run a shell command in an app's remote sandbox.

## Syntax

```bash
npx base44 sandbox run <command...> [options]
```

## Arguments

| Argument | Description | Required |
|----------|--------------|----------|
| `<command...>` | Shell command to execute (quote to keep as one) | Yes |

## Options

| Option | Description | Required |
|--------|-------------|----------|
| `--cwd <path>` | Working directory relative to the app root | No |
| `--timeout-ms <n>` | Timeout in milliseconds (default 120000, max 600000) | No |
| `--branch <name>` | Target an app branch by exact name instead of `main` (global flag) | No |

## Examples

```bash
npx base44 sandbox run "npm test"
npx base44 sandbox run ls -la --cwd src
npx base44 sandbox run "npx tsc --noEmit"
npx base44 sandbox run "npm run build" --timeout-ms 300000
```

## Notes

- CLI form of the `run_command` sandbox tool (base44-remote-dev skill) — same behavior and error codes.
- The CLI call succeeds (exits 0) as long as the HTTP request succeeds; the remote command's own exit code is reported inside the JSON result, not as the CLI's process exit code.
- `cwd` does not persist across separate `sandbox run` calls — pass `--cwd` each time, or chain with `&&` inside one command string.
- Output is capped (~1 MB); a long-running command is subject to `--timeout-ms` (default 120s, max 600s).
- **A command that changes files needs a checkpoint too.** Writes made by the command are committed but not checkpointed — only checkpoints appear in the builder's version history, and a Restore or Revert there discards everything written after the last checkpoint. Run `npx base44 sandbox checkpoint` when you finish a unit of work and always before you stop.
