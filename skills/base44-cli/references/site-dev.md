# base44 site dev

Run the site's dev server, with no local backend.

## Syntax

```bash
npx base44 site dev [-- args...]
```

## Options

| Option | Description | Required |
|--------|-------------|----------|
| `[args...]` (after `--`) | Arguments appended to the `serveCommand`, after a `--` | No |

This command takes no flags of its own — everything after `--` is forwarded as-is to the configured `serveCommand`.

## What It Does

Runs the project's `site.serveCommand` (from `base44/config.jsonc`), exactly as written, with:

- **No local Base44 backend started** — the frontend is expected to reach its backend **same-origin** (this is the shape `@base44/vite-plugin` sets up in a hosted sandbox, binding to `0.0.0.0:5173`)
- Anything the caller passes after `--` appended, and only that

If `site.serveCommand` is not configured, it falls back to `npm run dev` — serving the frontend is this command's whole job, unlike `base44 dev`, where an absent `serveCommand` just means "no frontend to run."

## Authentication

**Required**: No (`requireAuth: false`).

## Requirements

- Must be run from a project with a linked local app (`base44/.app.jsonc`) — reads the app id, not the project's resource files, so an invalid resource file does not block it
- Reads project config only; `site.serveCommand` is optional (defaults to `npm run dev`)

## Examples

```bash
# Run the configured serveCommand as-is
npx base44 site dev

# Forward extra args to the serveCommand (needs a second `--` to reach
# the underlying script, since the first `--` is npm's own separator)
npx base44 site dev -- -- --config wrapper.mjs
```

## Notes

- Contrast with `base44 dev` (always starts a local backend) and `base44 dev --remote` (frontend only, wired to the **production** backend). `site dev` is the third shape: frontend only, with its backend reachable same-origin — built for hosted sandboxes, not a developer's own machine.
- Where the dev server binds is the `serveCommand`'s own business; in a Base44-scaffolded app, `@base44/vite-plugin` binds `0.0.0.0:5173`. A custom `serveCommand` must bind whatever address the sandbox exposes itself.
- This is a genuinely new command (not present in earlier CLI versions) — added alongside `base44 site install` to let hosted sandboxes run a site's dependencies and dev server without going through `create`, `scaffold`, `eject`, or a full `base44 dev`.
