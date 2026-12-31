# base44 deploy

Deploys all project resources (entities, functions, actors, agents, agent skills, connectors, and site) to Base44 in a single command.

## Syntax

```bash
npx base44 deploy [options]
```

## Options

| Option | Description |
|--------|-------------|
| `-y, --yes` | Skip confirmation prompt |
| `--build` / `--no-build` | Build the site first (`site.buildCommand`, with the app id injected), or skip building, without asking |
| `--git-hash <hash>` | Deploy the site by the commit the build came from, through the deployments API, and publish it. **Required for full-stack (TanStack Start) builds** |
| `--overwrite` | With `--git-hash`: replace the static build that commit already has |

## What It Deploys

The command automatically detects and deploys:

1. **Entities** - All `.jsonc` files in `base44/entities/`
2. **Functions** - All functions in `base44/functions/`
3. **Actors** - All realtime actors in `base44/actors/`
4. **Agents** - All agent configurations in `base44/agents/`
5. **Agent Skills** - All skill files in `base44/agent-skills/`
6. **Connectors** - All connector configurations in `base44/connectors/` (added and updated, never removed)
7. **Auth Config** - Authentication settings from `base44/auth/` (if present)
8. **Visibility** - App visibility (`public`, `private`, or `workspace`) from the `visibility` field in `base44/config.jsonc` (if set)
9. **Site** - The built app: a full-stack build's Worker and assets (found through `.wrangler/deploy/config.json`, which `@cloudflare/vite-plugin` builds emit), or the static files in `site.outputDirectory`

## Examples

```bash
# Interactive mode - shows what will be deployed and asks for confirmation
npx base44 deploy

# Non-interactive - skip confirmation (for CI/CD or agent use)
npx base44 deploy -y

# Full-stack (TanStack Start) app: commit, then build and deploy by that commit
git add -A && git commit -m "Describe the change"
npx base44 deploy -y --build --git-hash $(git rev-parse HEAD)
```

## Full-Stack Apps (TanStack Start)

A full-stack build is a Cloudflare Worker plus its static assets, and it is deployed **by the commit that produced it**:

1. Commit your changes (`git add -A && git commit -m "…"`). The `tanstack-start` template starts as a git repository, so there is always a `HEAD`.
2. Run `npx base44 deploy -y --build --git-hash $(git rev-parse HEAD)`. It pushes entities and other resources, builds, uploads the Worker and only the assets the server doesn't already have, and **publishes** — the command prints the app URL.

Without `--git-hash` a Worker build fails before anything ships ("A full-stack build deploys by the commit that produced it, and none was given"). Each deploy is addressed by its commit, so commit again before redeploying changed code. Secrets are not deployed from `wrangler.jsonc` or `.dev.vars`: set them with `npx base44 secrets set NAME=value`.

## Typical Workflow

```bash
# 1. Make your changes (entities, functions, frontend code)

# 2. Deploy everything, building the site first (the CLI injects the app id into the build)
npx base44 deploy -y --build

# Full-stack (TanStack Start) apps: commit first, then deploy by that commit
npx base44 deploy -y --build --git-hash $(git rev-parse HEAD)
```

## What It Does

1. Reads project configuration from `base44/config.jsonc`
2. Detects available resources (entities, functions, actors, agents, agent skills, connectors, site)
3. Shows a summary of what will be deployed
4. Asks for confirmation (unless `-y` flag is used)
5. Deploys all resources in sequence:
   - Sets app visibility (if configured)
   - Pushes entity schemas
   - Deploys functions
   - Deploys actors
   - Pushes agent skill files
   - Pushes agent configurations
   - Pushes auth configuration
   - Pushes connector configurations
   - Uploads the site (by commit, then publishes it, with `--git-hash`)
6. Handles OAuth authorization for any new connectors that require it
7. Displays the dashboard URL and app URL (if site was deployed)

## Removed Resources

`deploy` never removes remote functions, actors, or connectors that aren't in your local files. To remove them, use `functions deploy --force`, `actors delete`, or `connectors push --force`. Entities, agents, and agent skills are fully synced, so remote ones missing locally are removed.

If a connector fails to sync, `deploy` fails after the rest of the resources and the site have shipped.

## Connector OAuth Flow

If any connectors require authorization after deployment, the CLI will prompt you to open your browser to complete OAuth. In non-interactive environments (CI/CD, no TTY), OAuth prompts are skipped automatically.

```
Some connectors still require authorization. Run 'base44 connectors push' or open the links above in your browser.
```

## Requirements

- Must be run from a linked Base44 project directory
- Must be authenticated (run `npx base44 login` first)
- For site deployment, must run `npm run build` first

## Output

After successful deployment:
- **Dashboard**: Link to your app's management dashboard
- **App URL**: Your deployed site's public URL (if site was included)

## Notes

- If no resources are found, the command exits with a message
- Use individual commands (`entities push`, `functions deploy`, `actors deploy`, `agents push`, `agent-skills push`, `connectors push`, `site deploy`) if you only want to deploy specific resources
- The site must be built before deployment - this command does not run `npm run build` for you

## Related Commands

| Command | Description |
|---------|-------------|
| `base44 entities push` | Push only entities |
| `base44 functions deploy` | Deploy only functions |
| `base44 actors deploy` | Deploy only actors |
| `base44 agents push` | Push only agents |
| `base44 agent-skills push` | Push only agent skills |
| `base44 connectors push` | Push only connectors |
| `base44 auth push` | Push only auth config |
| `base44 site deploy` | Deploy only the site |
| `base44 visibility <level>` | Set only the app's visibility |
