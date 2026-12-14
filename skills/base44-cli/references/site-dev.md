# base44 site dev

Run the site's dev server, with no local backend.

## Syntax

```bash
npx base44 site dev [-- <args>]
```

## Authentication

**Required**: No.

## What It Does

Runs the project's `site.serveCommand` (default `npm run dev`) directly against its backend same-origin — it starts **only** the frontend dev server, never a local backend. Anything after `--` is appended to the serve command verbatim.

This is the command a hosted sandbox environment needs: the frontend alone, reaching whatever backend is already running at the same origin. Contrast with `base44 dev`, the developer-machine command, which also runs a backend — locally by default, or the app's production one with `--remote` (see [dev.md](dev.md)).

## Example

```bash
# Start the site's dev server
npx base44 site dev

# Forward extra arguments to the underlying serve command
npx base44 site dev -- --host 0.0.0.0
```

## Requirements

- Must be run from a linked local project (`base44/.app.jsonc` present)
- Reads only `base44/config.jsonc`'s `site` block (or its defaults) — an invalid config elsewhere in the project does not block this command

## Notes

- Where the dev server binds is the underlying serve command's own business — in a sandbox, `@base44/vite-plugin` binds `0.0.0.0:5173` for Base44 apps; any other `serveCommand` must bind the address the sandbox exposes itself
- The process exits with the underlying serve command's exit code
- Use `base44 dev` instead when you also need a local or remote backend

## Related Commands

| Command | Description |
|---------|-------------|
| `base44 dev` | Run the local backend (and frontend, if configured) for day-to-day development |
| `base44 site install` | Install the site's dependencies before running its dev server |
