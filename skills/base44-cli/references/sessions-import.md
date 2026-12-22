# base44 sessions import

Continue a Claude Code or Codex session in Base Code (Base44's hosted coding agent UI). Uploads the full local conversation transcript so it keeps going there, as a new or existing branch.

## Syntax

```bash
npx base44 sessions import [session-link] [options]
```

## Arguments

| Argument | Description | Required |
|----------|--------------|----------|
| `[session-link]` | A claude.ai session address (`https://claude.ai/code/session_…`) | No* |

\* Pass exactly one of: a session link, `--current`, or `--file <path>`. With none of the three and an interactive terminal, the command shows a picker of local sessions instead.

## Options

| Option | Description | Required |
|--------|-------------|----------|
| `--current` | Import the session this command is being run inside | No |
| `--file <path>` | Import this session file as is | No |
| `--token <key>` | One-time import key from Base Code (no login needed) | No |
| `--branch <name>` | A GitHub branch name to associate with this session's work; repeat for more than one (global flag, `supportsBranch: "many"`) | No |

## Examples

```bash
# Interactive picker: lists local Claude Code / Codex sessions in this folder
npx base44 sessions import

# Continue the session this command is running inside
npx base44 sessions import --current

# Import a specific session file
npx base44 sessions import --file ~/.claude/projects/-my-app/abc123.jsonl

# Continue a claude.ai cloud session (requires Claude Code installed & logged in
# to the same claude.ai account; checks it out via `claude --teleport`)
npx base44 sessions import https://claude.ai/code/session_abc123

# Using a one-time import key pasted from Base Code (skips CLI login)
npx base44 sessions import --token <key>

# Associate the imported work with one or more GitHub branches
npx base44 sessions import --current --branch feature-login --branch feature-signup
```

## How it picks a session

1. If a session link is given, it downloads that claude.ai cloud session (via `claude --teleport`, which checks out the session's branch in a temporary clone of the current repo's `origin`).
2. Else if `--file <path>` is given, that file is uploaded as is.
3. Else if `--current` is given, it locates the session this process is running inside (`CLAUDE_CODE_SESSION_ID` / `CODEX_THREAD_ID`, or the newest matching rollout).
4. Else, in an interactive terminal, it lists local Claude Code and Codex sessions found in the current folder (newest first, up to 20) and prompts you to pick one.
5. In a non-interactive run (`--json`, CI) with none of the above, it fails asking you to pass `--current`, a link, or `--file`.

Only one of a session link, `--current`, or `--file` may be given at once.

## Notes

- Requires an app context (`--app-id` / `BASE44_APP_ID` / `.app.jsonc`) but **not** CLI login when `--token` is supplied — the one-time key from Base Code's "Import session" dialog authenticates the upload instead.
- Uploads the **full conversation transcript**, plus any attached images/artifacts it can collect, to Base Code. Artifacts it can't send are reported with a reason, not silently dropped.
- Sessions over 50 MB are rejected before upload.
- Each run sends a fresh idempotency key; retrying the *same* invocation (e.g. after a transient 503/429) reuses it so the server returns the original result instead of creating a duplicate branch. A brand-new `sessions import` call always gets a new key.
- Re-running `sessions import` against a session already imported **appends only the new messages** to its existing branch rather than erroring, as long as the session hasn't diverged; if it has (e.g. you continued it differently in Base Code after the first import), re-import is rejected and you're pointed at the existing branch to start fresh from there.
- The GitHub branch check: the source session's git branch is only sent when inferred from the **local working directory itself** (not used with a session link or `--file`, since those may come from anywhere). The server may reject a branch that isn't pushed to GitHub yet — push it and re-run.
- `--skip-push-check` is accepted but hidden/no-op — kept only so prompts written before the push check was removed still run without erroring.
- `--token` and the session content are deliberately excluded from error telemetry.
- On success, prints how many messages were imported/added and a link to open the branch (or session) in Base Code.

## Troubleshooting

| Situation | What happens |
|-----------|---------------|
| No local sessions found and no `--file` | `No Claude Code or Codex sessions found in this folder. Pass --file <path>.` |
| Non-interactive run with no link/`--current`/`--file` | Fails asking you to choose one explicitly |
| More than one of link / `--current` / `--file` given | `Pass only one of: a session link, --current, or --file.` |
| Session link isn't a valid claude.ai address | Rejected; copy the address from the browser bar, not "Copy link" |
| Claude Code not installed/logged in (session-link import) | Fails naming Claude Code as a prerequisite |
| Session already imported and unchanged | Reports "nothing new to import" rather than erroring |
| Session changed since it was imported, re-import attempted | Rejected — import into a **new** branch from Base Code instead |
| Branch not pushed to GitHub | Rejected — push the branch, then re-run |
| App's repo not connected to GitHub | Rejected — connect the repository in Base Code first |
| `--token` expired or already used | Rejected — copy a fresh key/prompt from Base Code's Import session dialog |
