# base44 create

Creates a new Base44 project from a template. This command is framework-agnostic and can either scaffold a complete project or add Base44 configuration to an existing project.

## Critical: Non-Interactive Mode Required

ALWAYS provide both the project name AND `--path` flag. Without both, the command opens an interactive TUI which agents cannot use properly.

WRONG: `npx base44 create`
WRONG: `npx base44 create my-app`
RIGHT: `npx base44 create my-app -p ./my-app`

## Syntax

```bash
npx base44 create [name] --path <path> [options]
```

## Arguments & Options

| Argument/Option | Description | Required |
|--------|-------------|----------|
| `name` | Project name (positional argument) | Yes* |
| `-p, --path <path>` | Path where to create the project | Yes* |
| `-t, --template <id>` | Template ID (see templates below) | No |
| `--deploy` | Build and deploy the site (includes pushing entities) | No |
| `--no-skills` | Skip AI agent skills installation (skills are added by default) | No |
| `-w, --workspace <id>` | Workspace (organization) ID to create the app in (defaults to your personal workspace) | No |

*Required for non-interactive mode. Both `name` and `--path` must be provided together.

## Template Selection (CRITICAL - Choose Appropriately)

**You MUST select the most appropriate template based on user requirements:**

| Template ID | When to Use | Example Scenarios |
|-------------|-------------|-------------------|
| `tanstack-start` (default) | Creating a NEW web app from scratch | "Create a task app", "Build me a dashboard", "Make a SaaS app" |
| `backend-only` | Adding Base44 to an EXISTING project OR using a different framework (Next.js, Vue, Svelte, etc.) | "Add Base44 to my project", "I want to use Next.js", "I already have a frontend" |

**Default Choice:** When the user asks to "create an app" or "build a project" without naming a framework, use `tanstack-start` (it is also what `create` picks when you pass no `--template`): a full-stack [TanStack Start](https://tanstack.com/start) app — React 19, Tailwind, shadcn/ui, server-rendered pages, and **server functions and server routes** for server code. It has **no backend functions**: anything a backend function would do is a server function inside the app (see [The `tanstack-start` template](#the-tanstack-start-template)).

`backend-and-client` is the retired id of the full-stack template; it still works and creates `tanstack-start`.

## The `--path` Flag

- **For `tanstack-start` (new projects):** Use a new subfolder path
  ```bash
  npx base44 create my-app -p ./my-app
  ```
- **For `backend-only` (existing projects):** Pass the template explicitly and use `-p .` in the current directory
  ```bash
  npx base44 create my-app -p . -t backend-only
  ```

## The `tanstack-start` Template

What you get:

```
my-app/
├── AGENTS.md / CLAUDE.md          # Conventions for coding agents — read it before changing the app
├── base44/
│   ├── config.jsonc               # site: npm ci / npm run build / npm run dev (no outputDirectory)
│   └── entities/task.jsonc        # Example entity with access rules
├── src/
│   ├── routes/__root.jsx          # The HTML document and providers (there is no index.html)
│   ├── routes/index.jsx           # Example page: loader + server-function mutations
│   ├── routes/api/tasks.js        # Example server route (GET /api/tasks)
│   ├── lib/server-fns.js          # Server functions (createServerFn)
│   ├── lib/auth-middleware.js     # context.getBase44(), requireUser, requireUserRoute
│   ├── start.js                   # Applies the Base44 middleware to every request
│   ├── components/ui/             # shadcn/ui kit; components/auth/ holds ready auth pages
│   └── api/base44Client.js        # Browser SDK client
├── package.json + package-lock.json
├── vite.config.js                 # base44(), cloudflare(), tanstackStart(), react() — keep all four
└── wrangler.jsonc                 # Worker entry + nodejs_compat
```

Key facts:

- **The project is a git repository** with the scaffold as its first commit (unless it was created inside an existing repository).
- **Server code** runs as server functions (`createServerFn` in `src/lib/server-fns.js`) and server routes (`src/routes/api/*.js`), each receiving `context.getBase44()` — a Base44 SDK client acting as the visitor. Follow the TanStack Start references of the `base44-platform-*` skills (`base44-platform-backend-functions`, `-frontend`, `-entities`, …) for the conventions.
- **Run it** with `npx base44 dev` and open the URL it prints (see [dev.md](dev.md)).
- **Deploy it** by commit: commit, then `npx base44 deploy -y --build --git-hash $(git rev-parse HEAD)` (see [deploy.md](deploy.md)).
- The example page and `Task` entity are placeholders: replace them with the app being built.

## Workflow: Using `backend-only` with External Frameworks

**CRITICAL: The project folder MUST exist BEFORE running `base44 create` with `backend-only`**

The `backend-only` template only adds Base44 configuration files - it does NOT create a frontend. If you need a frontend with a specific framework:

```bash
# Step 1: Initialize the frontend project FIRST
npm create vite@latest my-app -- --template react  # or vue, svelte, etc.
# OR: npx create-next-app@latest my-app
# OR: any other framework's init command

# Step 2: Navigate into the created folder
cd my-app

# Step 3: Install Base44 CLI
npm install --save-dev base44

# Step 4: Add Base44 configuration
npx base44 create my-app -p . -t backend-only
```

**WARNING:** Do NOT:
- Create an empty folder manually, then try to run `npx create vite` inside it (will fail - folder exists)
- Run `base44 create` with `backend-only` expecting it to create a frontend (it won't)

**DO:**
- Run the external framework's init command FIRST (it creates its own folder)
- Then run `base44 create` inside that folder with `-p .`

## Examples

```bash
# RECOMMENDED: Create a full-stack TanStack Start project (for new apps)
npx base44 create my-app -p ./my-app

# Create it and deploy it in one step (pushes entities, installs, builds, deploys by the initial commit, publishes)
npx base44 create my-app -p ./my-app --deploy

# Add Base44 to an EXISTING project (must be inside the project folder)
npx base44 create my-app -p . -t backend-only

# Create without adding AI agent skills
npx base44 create my-app -p ./my-app --no-skills

# Create in a specific workspace (organization)
npx base44 create my-app -p ./my-app --workspace 507f1f77bcf86cd799439011
```

## Workspaces

By default the app is created in your personal workspace. Use `-w, --workspace <id>` to create it in a different workspace (organization) instead — find workspace IDs with `npx base44 workspace list` (see [workspace-list.md](workspace-list.md)). In interactive mode, if you belong to more than one workspace and don't pass `--workspace`, the CLI prompts you to pick one.

## What It Does

1. Applies the selected template to the target path
2. Creates a `base44/` folder with configuration files
3. Registers the project with Base44 backend
4. Creates `base44/.app.jsonc` with the app ID
5. Makes the project a git repository with the scaffold as its first commit (skipped when the folder is already inside a git repository)
6. If `--deploy` is used:
   - Pushes any entities defined in `base44/entities/`
   - Runs install and build commands (for templates with frontend)
   - Deploys the site to Base44 hosting — a full-stack build by the initial commit, then publishes it (created inside an existing repository, it stops after the build and prints the `deploy --git-hash` command to run once you commit)
