# base44 build

Build the site with the Base44 app id injected — use instead of a bare `npm run build`.

## Syntax

```bash
npx base44 build
```

## Authentication

**Required**: No. The app id is read from the linked project, not from a login.

## What It Does

1. Resolves the project's build target (`site.buildCommand`, default `npm run build`, and the output directory)
2. Runs that build command with `VITE_BASE44_APP_ID` set to the project's app id
3. Reports the app id the build was built with

## Why Not `npm run build`

A bare `npm run build` leaves `VITE_BASE44_APP_ID` unset. The bundle then can't resolve its own app, and every API call on the deployed site fails at runtime — a bug that only shows up after deploying, not during the build itself. `npx base44 build` (and `--build` on `deploy`/`site deploy`) injects the id so the bundle is correct from the start.

## Example

```bash
$ npx base44 build

Building site...
✓ Site built successfully

Site built with app id app_123
```

## Requirements

- Must be run from a linked Base44 project directory (or with an app resolvable from context)
- Project is not required to have a `base44/config.jsonc` — a Builder-managed repo with no CLI config still builds, using the default build command (`npm run build`)

## Notes

- This command does not deploy anything — follow it with `npx base44 site deploy` or `npx base44 deploy`
- `npx base44 deploy --build` and `npx base44 site deploy --build` run the same build step for you, so you rarely need to call `build` directly in a deploy workflow
- No credential is required: a publish/build sandbox can run this before a deploy key even exists

## Related Commands

| Command | Description |
|---------|-------------|
| `base44 deploy --build` | Build then deploy all project resources |
| `base44 site deploy --build` | Build then deploy only the site |
