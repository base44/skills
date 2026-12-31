# base44 dev

Start local development for a linked Base44 project.

This command always starts the Base44 backend locally. If `base44/config.jsonc` defines `site.serveCommand`, it also runs your app's dev server from the project root and serves the whole app on **one URL — the one the command prints** (`http://localhost:4400` by default). Open that URL, not the dev server's own port (Vite's 5173).

## Syntax

```bash
npx base44 dev [options]
```

## Options

| Option | Description | Required | Default |
|--------|-------------|----------|---------|
| `-p, --port <number>` | Port for the front door (the URL to open) | No | 4400 |
| `--remote` | Serve only the frontend, against your app's production backend | No | — |

## Authentication

**Required**: Yes. If not authenticated, you'll be prompted to login first.

## Requirements

- Must be run from a **linked local Base44 project**
- `base44/.app.jsonc` must exist
- `base44 dev` cannot be used with `--app-id` or `BASE44_APP_ID`

## What It Does

1. Reads your linked local project configuration
2. Starts the local Base44 backend for entities, functions, and auth routes
3. Watches local Base44 resources and reloads them when they change
4. If `site.serveCommand` is configured, starts your app's dev server from the project root, with `VITE_BASE44_APP_ID` and `VITE_BASE44_APP_BASE_URL` injected
5. Serves everything on one origin (the "front door"): `/api/apps/**` and `/api/app-logs/**` are the local Base44 backend; every other request — pages, assets, HMR, and the app's **own** `/api/*` routes — goes to the app's dev server, carrying the platform's SDK headers (`Base44-App-Id`, `Base44-Api-Url`, a local service-role credential)
6. Shuts everything down cleanly when you stop the command

## Full-Stack Apps (TanStack Start)

Server functions and server routes build their Base44 client from the platform's headers (`createClientFromRequest`, exposed as `context.getBase44()` in the `tanstack-start` template). Only the front door sets those headers, so:

- **Open the URL `base44 dev` prints.** On the dev server's own port, `context.getBase44()` throws because the headers are missing.
- Server code runs in `workerd`, as in production. Local secrets for it go in `.dev.vars` (`NAME=value`, git-ignored); `secrets.get("NAME")` from `base44:runtime` reads them.
- Verify a change by loading the page through the front door (pages are server-rendered, so a broken loader fails the HTML request), submitting its forms, and `curl`-ing any server route you added.
- The local backend starts empty and is seeded with your CLI account as an admin user.

**Private or workspace apps:** a page load without a session redirects to the CLI's own `/login` page ("Continue as <your account>"), which signs you in and keeps the session in a cookie, so server-rendered pages act as you. A public app is never gated; if it has no `/login` page of its own (the `tanstack-start` template has none), the CLI serves the same sign-in page there, so `navigateToLogin()` works locally. Local data lives in memory: restarting `base44 dev` or editing an entity file clears it.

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

`npx base44 dev --remote` starts no local backend: it runs your app's dev server (`site.serveCommand`) behind the same front door, with the platform's paths proxied to your app's **production** backend — every read and write hits live data. Use it to develop the UI against real content; default to plain `base44 dev` otherwise. It takes `--port` too.

## Examples

```bash
# Start local development on the default port
npx base44 dev

# Serve on a specific port
npx base44 dev --port 4500

# Frontend only, against the production backend (live data)
npx base44 dev --remote
```

## Notes

- Use this from a linked local project, not with `--app-id`
- When the frontend is running, the CLI streams backend and frontend output together
- If the frontend process exits, the local dev environment shuts down too
- A `508` response mentioning `Base44-Dev-Forwarded` means the app's dev server sent a request back to the CLI: narrow a Vite `/api` proxy to `/api/apps` and `/api/app-logs`, or update `@base44/vite-plugin`
