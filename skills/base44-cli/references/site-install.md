# base44 site install

Install the site's dependencies with its configured command.

## Syntax

```bash
npx base44 site install
```

## Authentication

**Required**: No. This command calls no API and resolves no app — it only reads local project config.

## What It Does

Runs the project's `site.installCommand` (default `npm install`) in the project root.

## Example

```bash
$ npx base44 site install

Installing site dependencies...
✓ Dependencies installed

Installed with npm install
```

## Requirements

- Reads only `base44/config.jsonc`'s `site` block (or its defaults) — an invalid config elsewhere in the project does not block this command
- No linked app or login needed — a machine that has never logged in (e.g. a build sandbox) can still install a project's dependencies

## Notes

- Equivalent to running the project's own install command directly, but reads it from `base44/config.jsonc` so the right command is always used
- Follow with `npx base44 build` or `npx base44 site dev`

## Related Commands

| Command | Description |
|---------|-------------|
| `base44 build` | Build the site with the app id injected |
| `base44 site dev` | Run the site's dev server |
