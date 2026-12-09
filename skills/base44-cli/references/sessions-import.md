# base44 sessions import

Continue a Claude Code or Codex session in Base Code.

## Syntax

```bash
npx base44 sessions import [session-link] [options]
```

## Options

| Option | Description | Required |
|--------|-------------|----------|
| `[session-link]` | A claude.ai session address (`https://claude.ai/code/session_…`) | No |
| `--current` | Import the session this command runs inside | No |
| `--file <path>` | Import this session file as is | No |
| `--token <key>` | One-time import key from Base Code (no login needed) | No |

Pass exactly one of: a session link, `--current`, or `--file <path>`. Passing more than one is an error.

The global `--branch <name>` names a GitHub branch with this session's work; repeat it for each branch the session touched.

## Authentication

**Required**: No, when `--token <key>` is passed (a one-time import key from Base Code). Otherwise yes — you'll be prompted to login first.

## What It Does

1. Resolves which session to import: the given link, `--current`, `--file <path>`, or (in an interactive terminal with none of those) a picker listing local Claude Code / Codex sessions
2. Reads and prepares the session content (including any images it references), refusing anything over 50 MB
3. Determines the source branch from the current git checkout, unless the session came from a link or `--file` (those carry their own branch context)
4. Uploads the session (and any artifacts) to Base Code, retrying on rate limiting or transient GitHub errors
5. Reports the branch the session landed on and a URL to open it

## Example

```bash
# Interactive picker (local Claude Code / Codex sessions in this folder)
npx base44 sessions import

# From a claude.ai session link
npx base44 sessions import https://claude.ai/code/session_abc123

# The session currently running
npx base44 sessions import --current

# A session file directly
npx base44 sessions import --file ./session.jsonl

# Re-import onto specific GitHub branches
npx base44 sessions import --current --branch feature-a --branch feature-b

# No login needed, using a one-time import key
npx base44 sessions import --file ./session.jsonl --token <key>
```

## Requirements

- Must be authenticated (`npx base44 login`), unless `--token <key>` is passed
- In non-interactive mode (`--json`, CI/CD, no TTY) without `--current`, `--file`, or a link, the command fails — there is no picker to fall back to

## Output

```bash
$ npx base44 sessions import --current

This uploads the full conversation to Base Code.
✓ Imported 42 messages from Claude Code into branch "feature-login".

Open it: https://app.base44.com/...
```

Re-importing the same session only sends what's new:

```
✓ Added 3 new messages from Claude Code to "feature-login".
```

Or, if nothing changed:

```
✓ Nothing new to import. "feature-login" already has every message.
```

## Notes

- Uploads the **full conversation** — review what the session contains before importing something sensitive
- Artifacts the session references (e.g. images) are uploaded alongside it; any that can't be sent are reported with a reason
- Never pass a session link or `--token` value to anything that logs command arguments — this command itself never reports them
- Pass the global `--json` flag for a machine-readable result, including the branch, message counts, and artifact counts
