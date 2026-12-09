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
| `--build` | Build the site before deploying (skips the interactive build prompt) |
| `--no-build` | Deploy without building (skips the interactive build prompt) |
| `--git-hash <hash>` | Deploy the site by the commit its build came from, through the deployments API, instead of uploading an archive |
| `--overwrite` | With `--git-hash`, replace the build that commit already has instead of failing |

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

# 2. Build the frontend (if you have one)
npm run build

# 3. Deploy everything
npx base44 deploy -y
```

## What It Does

1. Reads project configuration from `base44/config.jsonc`
2. Detects available resources (entities, functions, actors, agents, agent skills, connectors, site)
3. Shows a summary of what will be deployed
4. Asks for confirmation (unless `-y` flag is used)
5. If the project has a site, asks whether to build it first (unless `--build`/`--no-build` was passed; non-interactive runs default to no build so CI stays unchanged) — building through the CLI injects the app id (`VITE_BASE44_APP_ID`) that a bare `npm run build` leaves unset
6. Deploys all resources in sequence:
   - Sets app visibility (if configured)
   - Pushes entity schemas
   - Deploys functions
   - Deploys actors
   - Pushes agent skill files
   - Pushes agent configurations
   - Pushes auth configuration
   - Pushes connector configurations
   - Uploads site files
7. Handles OAuth authorization for any new connectors that require it
8. Displays the dashboard URL and app URL (if site was deployed)

## Removed Resources

`deploy` never removes remote functions, actors, or connectors that aren't in your local files. To remove them, use `functions deploy --force`, `actors delete`, or `connectors push --force`. Entities, agents, and agent skills are fully synced, so remote ones missing locally are removed.

If a connector fails to sync, `deploy` fails after the rest of the resources and the site have shipped.

## Connector OAuth Flow

If any connectors require authorization after deployment, the CLI will prompt you to open your browser to complete OAuth. In non-interactive environments (CI/CD, no TTY), OAuth prompts are skipped automatically.

```
Some connectors still require authorization. Run 'base44 connectors push' or open the links above in your browser.
```

## Deploying by Commit (`--git-hash`)

Passing `--git-hash <hash>` deploys the site through the deployments API by the commit its build came from, instead of uploading a plain archive. `--overwrite` lets a repeat deploy for the same commit replace the build already recorded there instead of failing. Most projects don't need this — it's for pipelines that want deployments addressed by commit. See [site-deploy.md](site-deploy.md) for the full behavior (this flag works the same way here and in `site deploy`).

## Requirements

- Must be run from a linked Base44 project directory
- Must be authenticated (run `npx base44 login` first)
- For site deployment, build first — either let `deploy` build for you (`--build`, or answer yes to the prompt) or run `npx base44 build` yourself beforehand; a bare `npm run build` leaves the app id unset and every API call on the deployed site fails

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
