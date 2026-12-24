# base44 site deploy

Deploy built site files to Base44 hosting.

## Table of Contents

- [Syntax](#syntax)
- [Authentication](#authentication)
- [Prerequisites](#prerequisites)
- [Options](#options)
- [Two Deploy Lanes](#two-deploy-lanes)
- [How It Works](#how-it-works)
- [Interactive Flow](#interactive-flow)
- [Typical Workflow](#typical-workflow)
- [Configuration](#configuration)
- [Error Handling](#error-handling)
- [Use Cases](#use-cases)
- [Notes](#notes)

## Syntax

```bash
npx base44 site deploy [options]
```

`base44 deploy` (top-level, no `site`) is a related but **different, broader** command: it deploys *all* project resources (entities, functions, actors, agents, connectors, auth config, file buckets, visibility) in addition to the site, sharing `--yes`/`--build`/`--no-build`/`--git-hash`/`--overwrite`. Unlike `site deploy`, its `--git-hash` lane **auto-publishes** the site once deployed (it has no `--publish`/`--concurrency` options of its own) — see that command's own reference (`deploy.md`) for details.

## Options

| Option | Description | Required |
|--------|-------------|----------|
| `-y, --yes` | Skip confirmation prompt | No |
| `--build` | Build the site before deploying (skips the build prompt) | No |
| `--no-build` | Deploy without building (skips the build prompt) | No |
| `--git-hash <hash>` | Deploy by the commit the build came from, through the deployments API (7-64 hex chars) | No |
| `--publish` | Serve this build in production once it is deployed. Only meaningful with `--git-hash` | No |
| `--overwrite` | Replace the build the commit already has, instead of failing with `DEPLOYMENT_EXISTS`. Only meaningful with `--git-hash` | No |
| `--concurrency <n>` | Parallel asset uploads (whole number, 1-50) | No, default `3` |

Use `-y` flag for non-interactive/automated deployments:

```bash
npx base44 site deploy -y
```

## Authentication

**Required**: Yes. If not authenticated, you'll be prompted to login first.

## Prerequisites

- Must be run from a Base44 project directory
- Project must have `site.outputDirectory` configured in project config (or rely on the default `./dist`)
- Site must be built before deploying — pass `--build` or run your build command first
- **SPA only** (archive lane, no `--git-hash`): Base44 hosting supports Single Page Applications with a single `index.html` entry point. All routes are served from `index.html` (client-side routing).
- **Full-stack / Worker builds require `--git-hash`**: if the project produced a full-stack artifact (a Cloudflare Worker, detected via wrangler config), deploying without `--git-hash` fails — a Worker build has no archive form and can only ship by the commit it came from.

## Options Deep Dive: Two Deploy Lanes

`site deploy` has two lanes, selected by whether `--git-hash` is passed. **`--git-hash` is no longer gated behind any environment variable** — both lanes are always available.

### Archive lane (no `--git-hash`) — the legacy/default path

- Creates an archive of the site's `outputDirectory` and uploads it directly
- Goes live immediately — this lane both deploys and publishes in one step, as before
- Fails if the project produced a full-stack (Worker) artifact, with a hint to pass `--git-hash`

### Deployments API lane (`--git-hash <hash>`)

- Hashes static assets into a manifest; only new/changed files are uploaded (content-addressed)
- If `@base44/vite-plugin` left source maps in `.base44/source-maps/` with a `manifest.json`, they are declared and uploaded too. A map the server leaves out, or one that fails to upload, is a **warning only and never fails the deploy**. Map uploads stop after 60 seconds so a slow connection can't hold up the build; maps not uploaded by then are skipped with a warning.
- For a full-stack build, the Worker's config and compiled modules are shipped and completed at finalize instead of a plain static manifest.
- **Deploying is not publishing.** This lane builds the app at that commit but does **not** put it live — the platform's own build step is its main caller, and for a builder-managed app, publishing happens from the builder. Pass `--publish` to also publish it (equivalent to running the same step on demand). Without `--publish`, the command prints a note that production still serves its previous build.
- Deploying a different build for a commit that already has one **fails with `DEPLOYMENT_EXISTS`** unless `--overwrite` is passed. Deploying the exact same build again still succeeds and changes nothing.
- `--concurrency <n>` controls parallel asset/source-map uploads (default 3, max 50).

## How It Works

### Archive lane (no `--git-hash`)

1. Reads project configuration
2. Optionally builds the site first (prompts unless `--build`/`--no-build` was passed)
3. Prompts for deployment confirmation showing the output directory (unless `-y`)
4. Fails if the project is a full-stack/Worker build (needs `--git-hash` instead)
5. Creates an archive of site files from the output directory
6. Deploys to Base44 hosting and goes live
7. Returns the app URL

### Deployments API lane (`--git-hash <hash>`)

1. Reads project configuration
2. Optionally builds the site first
3. Prompts for deployment confirmation (unless `-y`)
4. Detects a full-stack (Worker) artifact or a static build
5. Builds an asset manifest (content hashes) and uploads only what the server doesn't already have
6. Declares and uploads any private source maps (warn, never fail)
7. Finalizes the deployment at `gitHash`, reporting a `deploymentId`
8. If `--publish` was passed, publishes the deployment so production serves it and prints the app URL; otherwise prints a note that production is unchanged

## Interactive Flow

Archive lane (default, no `--git-hash`):

```bash
$ npx base44 site deploy

Deploy site from ./dist? (yes/no) yes

Creating archive and deploying site...

✓ Site deployed successfully

Visit your site at: https://my-app.base44.app
```

Deployments API lane, with `--git-hash` and `--publish`:

```bash
$ npx base44 site deploy --git-hash $(git rev-parse HEAD) --publish -y

Deploying site...
Found 42 static assets (3 new)
Uploaded 3 of 3 assets

✓ Site deployed
Publishing site...
✓ Site published

App URL: https://my-app.base44.app

Deployment dep_abc123 (commit 9f8e7d6c5b4a)
```

## Typical Workflow

```bash
# 1. Build your site using your framework's build command
npm run build

# 2. Deploy to Base44 (archive lane, goes live immediately)
npx base44 site deploy

# Or: build + deploy in one step
npx base44 site deploy --build -y

# Or: deploy a specific commit's build through the deployments API,
# without publishing it yet
npx base44 site deploy --git-hash $(git rev-parse HEAD) -y

# Later, publish that exact build
npx base44 site deploy --git-hash $(git rev-parse HEAD) --publish -y

# Re-deploying a different build for a commit that already has one
npx base44 site deploy --git-hash $(git rev-parse HEAD) --overwrite -y
```

## Configuration

The `site.outputDirectory` in your project configuration should point to where your framework outputs built files:

- Vite: typically `./dist` (also the default when unset)
- Next.js: typically `./.next` or `./out`
- Create React App: typically `./build`
- Custom: whatever your build tool outputs to

`site.installCommand` (default `npm install`) and `site.buildCommand` (default `npm run build`) are used by `--build` and by `base44 site install` / `base44 build`.

## Error Handling

If site configuration is missing:
```bash
$ npx base44 site deploy
Error: No site configuration found in project
```

If you cancel the deployment:
```bash
Deploy site from ./dist? (yes/no) no
Deployment cancelled
```

If the project is a full-stack/Worker build and `--git-hash` was not passed:
```bash
Error: A full-stack build deploys by the commit that produced it, and none was given.
Hint: Pass it with --git-hash, e.g. --git-hash $(git rev-parse HEAD).
```

If a different build already exists for that commit (deployments API lane, no `--overwrite`):
```bash
Error: DEPLOYMENT_EXISTS
Hint: re-run with --overwrite
```

## Use Cases

- Deploy your site after making changes
- Push new versions of your application
- Deploy after updating content or functionality
- Ship a specific commit's build and publish it on demand (`--git-hash` + `--publish`), e.g. from CI
- Part of your CI/CD pipeline

## Notes

- `base44 deploy` (top-level) deploys the site as part of deploying all project resources, using the same two lanes — but its `--git-hash` lane auto-publishes, where `site deploy`'s does not (see `deploy.md`).
- Without `--git-hash`, the archive lane both deploys and publishes immediately, as before.
- With `--git-hash`, deploying is **not** publishing — add `--publish` to also go live. This is deliberate: the platform's own build step is this lane's main caller, and for a builder-managed app, production is repointed from the builder.
- `--git-hash` is no longer gated behind `BASE44_DEPLOYMENTS_API`; that env var now does nothing.
- Source map uploads are best-effort: a map that's missing, oversized, or fails to upload only produces a warning, never a failed deploy.
- Previous deployments are preserved (versioned) in Base44.
