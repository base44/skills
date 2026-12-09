# base44 site deploy

Deploy built site files to Base44 hosting.

## Table of Contents

- [Syntax](#syntax)
- [Authentication](#authentication)
- [Prerequisites](#prerequisites)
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

## Options

| Option                   | Description                                                                                  |
| ------------------------ | ---------------------------------------------------------------------------------------------- |
| `-y, --yes`              | Skip confirmation prompt                                                                      |
| `--build`                | Build the site before deploying (skips the interactive build prompt)                          |
| `--no-build`             | Deploy without building (skips the interactive build prompt)                                  |
| `--git-hash <hash>`      | Deploy by the commit the build came from, through the deployments API, instead of uploading an archive |
| `--overwrite`            | With `--git-hash`, replace the build that commit already has instead of failing                |
| `--concurrency <n>`      | Parallel asset uploads with `--git-hash` (1-16, default 8)                                    |
| `--publish`              | With `--git-hash`, also serve this build in production once deployed                           |

Use `-y` flag for non-interactive/automated deployments:

```bash
npx base44 site deploy -y
```

## Authentication

**Required**: Yes. If not authenticated, you'll be prompted to login first.

## Prerequisites

- Must be run from a Base44 project directory
- Site must be built before deploying — pass `--build` (or answer yes to the prompt) to let this command build for you, or build first yourself with `npx base44 build`
- **SPA only** (archive path, no `--git-hash`): Base44 hosting supports Single Page Applications with a single `index.html` entry point. All routes are served from `index.html` (client-side routing).

## Two Deploy Paths

`site deploy` has two different transports, chosen by whether `--git-hash` is passed:

- **Archive deploy (default, no `--git-hash`)** — zips the output directory and uploads it as one unit to Base44's hosting. This is the original, simpler path described below.
- **Deployments-API deploy (`--git-hash <hash>`)** — uploads each built file individually (and a Cloudflare Worker's modules, for a full-stack app with a server of its own) addressed by the commit it came from. A deploy for a commit that was already deployed fails unless `--overwrite` is passed. This path does **not** make the build live by itself — add `--publish` to also serve it in production, otherwise the deploy is recorded but production keeps serving its previous build (useful for pre-deploying a build and publishing it separately, e.g. after a manual check).

Most projects should use the default archive path (plain `base44 site deploy [-y]`). `--git-hash` is for pipelines that need deploys addressed by commit and the option to stage a build before publishing it.

## How It Works (archive path)

1. Reads project configuration
2. Builds the site first if `--build` was passed or you answer yes to the prompt
3. Prompts for deployment confirmation showing the output directory
4. Creates an archive of site files from the output directory
5. Deploys to Base44 hosting
6. Returns the app URL

## How It Works (`--git-hash` path)

1. Reads project configuration and builds the site first if `--build` was passed or you answer yes to the prompt
2. Declares every file in the output directory (and the Worker's modules, for a full-stack app) by path, size, and digest, keyed to `--git-hash`
3. Uploads each file to its own presigned URL (parallelism controlled by `--concurrency`)
4. Reports the resulting `deploymentId`
5. If `--publish` was passed, points production at this deployment; otherwise production is left on whatever it was serving before

## Interactive Flow

```bash
$ npx base44 site deploy

Deploy site from ./dist? (yes/no) yes

Creating archive...
Uploading to Base44...
Deploying...

✓ Deployment successful!

Visit your site at: https://my-app.base44.app
```

With `--git-hash` and `--publish`:

```bash
$ npx base44 site deploy --git-hash abc1234 --publish -y

Found 42 static assets (3 new)
Uploaded 42 of 42 assets
✓ Site deployed

App URL: https://my-app.base44.app

Deployment dep_abc123 (commit abc1234567890)
```

Without `--publish`, the same run instead prints:

```
Not published: production still serves its previous build. Run again with --publish to serve this one.
```

## Typical Workflow

```bash
# Let the command build and deploy in one step
npx base44 site deploy --build -y

# Or build through the CLI yourself first (injects the app id), then deploy
npx base44 build
npx base44 site deploy
```

Build through `npx base44 build` or `site deploy --build`, not a bare `npm run build` — the CLI injects `VITE_BASE44_APP_ID`, which a bare build command leaves unset, breaking every API call on the deployed site.

## Configuration

The `site.outputDirectory` in your project configuration should point to where your framework outputs built files, and defaults to `./dist` when `site` is missing or doesn't set it:

- Vite: typically `./dist`
- Next.js: typically `./.next` or `./out`
- Create React App: typically `./build`
- Custom: whatever your build tool outputs to

## Error Handling

Missing site config is no longer an error — it silently falls back to the defaults above (`./dist`, `npm run build`, etc.), with a warning logged if the config is invalid rather than merely absent.

If you cancel the deployment:
```bash
Deploy site from ./dist? (yes/no) no
Deployment cancelled
```

With `--git-hash`, deploying a commit that was already deployed fails unless `--overwrite` is also passed.

## Use Cases

- Deploy your site after making changes
- Push new versions of your application
- Deploy after updating content or functionality
- Part of your CI/CD pipeline
- `--git-hash` + `--publish`: pipelines that deploy by commit and want an explicit, separate publish step

## Notes

- Always build your site before deploying (or pass `--build` to have this command do it)
- The command deploys whatever is in your output directory
- Make sure your build completed successfully before deploying
- Previous deployments are preserved (versioned) in Base44
- Pass the global `--json` flag for a machine-readable result: `{ appUrl, published }` on the archive path, `{ deploymentId, gitHash, published }` with `--git-hash`
- Deployment is immediate and updates your live site
