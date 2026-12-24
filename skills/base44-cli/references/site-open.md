# base44 site open

Opens the published site in your default web browser.

## Syntax

```bash
npx base44 site open
```

## Authentication

**Required**: Yes. If not authenticated, you'll be prompted to login first.

## What It Does

1. Fetches the site URL from Base44
2. Opens the site in your default browser
3. Displays the site URL in the terminal

## Example

```bash
$ npx base44 site open

Site opened at https://my-app.base44.app
```

## Requirements

- Must be run from a linked Base44 project directory
- Must be authenticated (run `npx base44 login` first)
- Site must have been deployed and published at least once

## Error Handling

If the app has never been published, the command says so clearly instead of a confusing "App not found":

```bash
$ npx base44 site open
Error: This app has not been published yet, so it has no site URL
Hint: Publish the app in the Base44 builder, or deploy its site with 'base44 deploy'
```

## Notes

- The command will not open a browser when running non-interactively (no TTY, e.g. in CI, or with the global `--json` flag) — it still prints/returns the URL, but does not launch a browser
- Use this command to quickly view your deployed site
- The site URL is also displayed after deploying with `base44 site deploy` or `base44 deploy`
