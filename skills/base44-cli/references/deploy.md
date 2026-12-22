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
| `--build` | Build the site before deploying (pre-answers the build prompt with "yes", skipping it) |
| `--no-build` | Deploy without building (pre-answers the build prompt with "no", skipping it) |
| `--git-hash <hash>` | Deploy the site by the commit the build came from, through the deployments API (7-64 hex chars; invalid values are rejected) |
| `--overwrite` | Replace the build the commit already has (only meaningful together with `--git-hash`) |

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
9. **Site** - Built files from `site.outputDirectory` (if configured)

## Examples

```bash
# Interactive mode - shows what will be deployed and asks for confirmation
npx base44 deploy

# Non-interactive - skip confirmation (for CI/CD or agent use)
npx base44 deploy -y
```

## Typical Workflow

```bash
# 1. Make your changes (entities, functions, frontend code)

# 2. Deploy everything — interactively asks whether to build the site first
npx base44 deploy

# Or, non-interactively, build then deploy in one step
npx base44 deploy -y --build

# Or pre-build yourself and skip the build prompt
npm run build
npx base44 deploy -y --no-build
```

## What It Does

1. Reads project configuration from `base44/config.jsonc`
2. Detects available resources (entities, functions, actors, agents, agent skills, connectors, site)
3. Shows a summary of what will be deployed
4. Asks for confirmation (unless `-y` flag is used)
5. If the project has a `site` block with a linked app: asks whether to build the site first (runs `site.buildCommand` with the app id injected), unless `--build`/`--no-build` pre-answers it
6. Deploys all resources in sequence:
   - Sets app visibility (if configured)
   - Pushes entity schemas
   - Deploys functions
   - Deploys actors
   - Pushes agent skill files
   - Pushes agent configurations
   - Pushes auth configuration
   - Pushes connector configurations
   - Uploads site files (through the deployments API when `--git-hash` is given, otherwise via archive upload)
7. Handles OAuth authorization for any new connectors that require it
8. Displays the dashboard URL and app URL (if site was deployed)

## Removed Resources

`deploy` never removes remote functions, actors, or connectors that aren't in your local files. To remove them, use `functions deploy --force`, `actors delete`, or `connectors push --force`. Entities, agents, and agent skills are fully synced, so remote ones missing locally are removed.

If a connector fails to sync, `deploy` fails after the rest of the resources and the site have shipped.

## Deploying By Commit (`--git-hash`)

`--git-hash <hash>` ships the site through the deployments API (the same lane `base44 site deploy` uses), addressed by that commit, and publishes it — so a full-stack build's worker ships too, not just static assets. Without `--git-hash`, the site deploys through the archive upload and goes live as before.

- A **full-stack build** (one with a Worker, not just static assets) cannot deploy without `--git-hash` — the command fails up front asking for it, since a worker build has no archive form to fall back to.
- Deploying a different build for a commit that already has one **fails with `DEPLOYMENT_EXISTS`** unless you pass `--overwrite` to replace it. Deploying the exact same build again still succeeds and changes nothing.
- `--overwrite` only applies together with `--git-hash`.

```bash
# Deploy the current checkout's build, addressed by its commit
npx base44 deploy -y --git-hash $(git rev-parse HEAD)

# Re-deploy a different build for a commit that already has one
npx base44 deploy -y --git-hash $(git rev-parse HEAD) --overwrite
```

## Connector OAuth Flow

If any connectors require authorization after deployment, the CLI will prompt you to open your browser to complete OAuth. In non-interactive environments (CI/CD, no TTY), OAuth prompts are skipped automatically.

```
Some connectors still require authorization. Run 'base44 connectors push' or open the links above in your browser.
```

## Requirements

- Must be run from a linked Base44 project directory
- Must be authenticated (run `npx base44 login` first)
- For site deployment, the site must be built first — either beforehand (e.g. `npm run build`) or by answering "yes" to the build prompt (or passing `--build`)
- A full-stack (Worker) build additionally requires `--git-hash <hash>`

## Output

After successful deployment:
- **Dashboard**: Link to your app's management dashboard
- **App URL**: Your deployed site's public URL (if site was included)

## Notes

- If no resources are found, the command exits with a message
- Use individual commands (`entities push`, `functions deploy`, `actors deploy`, `agents push`, `agent-skills push`, `connectors push`, `site deploy`) if you only want to deploy specific resources
- The site must be built before deployment. Interactively, you'll be asked whether to build it first (unless `--build`/`--no-build` pre-answers the prompt). Non-interactively, the project is **not** built unless you pass `--build` — if you already built it yourself, pass `--no-build` explicitly for clarity (both are optional; omitting both in non-interactive mode silently skips the build, same as `--no-build`)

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
