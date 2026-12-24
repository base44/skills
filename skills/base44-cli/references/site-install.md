# base44 site install

Install the site's dependencies with its configured command.

## Syntax

```bash
npx base44 site install
```

## Options

This command takes no options.

## What It Does

Reads the project's `site.installCommand` (from `base44/config.jsonc`, default `npm install`) and runs it in the project root. Nothing else — it does not build, deploy, or touch any app/API state.

## Authentication

**Required**: No (`requireAuth: false`, `requireAppContext: false`).

Local only: there is no app to resolve and no API call, so a machine that has never logged in (e.g. a build sandbox) can still install a project's dependencies.

## Requirements

- Reads project config only (via `readProjectSettingsOrDefaults`); an invalid or missing config falls back to defaults rather than failing
- No linked app (`base44/.app.jsonc`) is required
- No login is required

## Examples

```bash
# Install the site's dependencies using the configured installCommand
npx base44 site install
```

```bash
$ npx base44 site install
Installing site dependencies...
✓ Dependencies installed

Installed with npm install
```

## Notes

- This is a genuinely new command (not present in earlier CLI versions), so a machine that only needs a project's dependencies no longer has to go through `create`, `scaffold`, or `eject`.
- Uses `site.installCommand` if configured, otherwise defaults to `npm install` (the same default `base44 create` scaffolds).
- Runs via a shell in the project root; any package manager works as long as `installCommand` names it (e.g. `"pnpm install"`, `"yarn install"`).
