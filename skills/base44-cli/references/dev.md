# base44 dev

Start local development for a linked Base44 project.

This command always starts the Base44 backend locally. If `base44/config.jsonc` defines `site.serveCommand`, it also runs your frontend dev server from the project root and wires it to the local backend automatically.

## Syntax

```bash
npx base44 dev [options]
```

## Options

| Option | Description | Required | Default |
|--------|-------------|----------|---------|
| `-p, --port <number>` | Port for the local Base44 backend | No | 4400 |
| `--remote` | Serve only the frontend, against your app's production backend | No | — |

## Authentication

**Required**: Yes. If not authenticated, you'll be prompted to login first.

## Requirements

- Must be run from a **linked local Base44 project**
- `base44/.app.jsonc` must exist
- `base44 dev` cannot be used with `--app-id` or `BASE44_APP_ID`
- `--port` cannot be combined with `--remote` — it configures the local backend, which `--remote` does not start
- `--remote` requires `site.serveCommand` to be configured in `base44/config.jsonc`; otherwise it fails explaining that there's no frontend to run
- `--remote` requires the app to have a published URL; it fails if the app was never published

## What It Does

1. Reads your linked local project configuration
2. Starts the local Base44 backend for entities, functions, and auth routes
3. Watches local Base44 resources and reloads them when they change
4. If `site.serveCommand` is configured, starts your frontend dev server from the project root
5. Injects `VITE_BASE44_APP_ID` and `VITE_BASE44_APP_BASE_URL` into the frontend process
6. Shuts everything down cleanly when you stop the command

## Frontend + Backend Behavior

`base44 dev` works for **both backend and frontend**:

- **Backend**: always runs locally
- **Frontend**: runs only when `base44/config.jsonc` includes `site.serveCommand`

Before using `base44 dev` for full-stack local development, verify your config:

```jsonc
{
  "site": {
    "serveCommand": "npm run dev"
  }
}
```

If `site.serveCommand` is missing, `base44 dev` still works, but it only starts the Base44 backend.

## Remote Mode (`--remote`)

`npx base44 dev --remote` starts no local backend: it runs only your frontend (`site.serveCommand`),
wired to your app's **production** backend — every read and write hits live data. Use it to develop
the UI against real content; default to plain `base44 dev` otherwise.

It injects `VITE_BASE44_APP_ID` and `VITE_BASE44_APP_BASE_URL` into the frontend process, with
`VITE_BASE44_APP_BASE_URL` pointing at the app's **published** site URL (not `localhost`).

Conditions:

- Fails if the project has no `site.serveCommand` configured — there would be nothing to run.
- Fails if the app has never been published (no published URL to point the frontend at). Publish the
  app (in the builder, or with `base44 deploy` / `base44 site deploy --publish`) before using `--remote`.
- `--port` is rejected together with `--remote`, since no local backend is started to bind it to.

## Examples

```bash
# Start local development on the default port
npx base44 dev

# Start the backend on a specific port
npx base44 dev --port 4500

# Frontend only, against the production backend (live data)
npx base44 dev --remote
```

## Notes

- Use this from a linked local project, not with `--app-id`
- When the frontend is running, the CLI streams backend and frontend output together
- If the frontend process exits, the local dev environment shuts down too
- Contrast with `base44 site dev`: that command also runs only the frontend, with no local backend, but wires it to reach its backend **same-origin** instead of pointing at production — it's meant for hosted sandboxes, not a developer's machine. See the `site dev` reference for details.
