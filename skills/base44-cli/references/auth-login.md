# base44 login

Authenticate with Base44 using device code flow.

## Syntax

```bash
npx base44 login [options]
```

## Options

| Option | Description | Required |
|--------|-------------|----------|
| `--hostname <host>` | Base44 host to log in to and use from then on (default: `app.base44.com`). Accepts a bare hostname or a full URL. | No |

## Authentication

**Required**: No (this is the login command itself)

## How It Works

The login command uses OAuth 2.0 device code flow for authentication:

1. Generates a device code for authentication
2. Displays a verification code and verification URI
3. Directs you to visit the URI and enter the code
4. Polls for authentication completion (up to device code expiration)
5. Retrieves access and refresh tokens upon successful authentication
6. Fetches and displays your user information
7. Saves authentication data locally with expiration timestamp

## Interactive Flow

```bash
$ npx base44 login

Please visit: https://auth.base44.com/device
Enter code: ABCD-EFGH

Waiting for authentication...
✓ Successfully authenticated!

Logged in as: user@example.com
```

## Logging In To a Non-Default Host

By default, login authenticates against `app.base44.com`. To log in to a different Base44 host (for example a dedicated tenant), pass `--hostname`:

```bash
# Bare hostname
npx base44 login --hostname tenant.base44.com

# Full URL also works
npx base44 login --hostname https://tenant.base44.com
```

- The host is saved together with your login, so every later command (`deploy`, `whoami`, etc.) targets that same host automatically — you don't need to pass `--hostname` again.
- `npx base44 whoami` shows the non-default host alongside the logged-in email.
- `npx base44 logout` clears the saved host along with the session.
- A saved login is never sent to a different host: if `BASE44_API_URL` points elsewhere, commands fail as "not logged in" rather than reusing the saved credentials against the wrong host, and the saved login is left intact.
- Precedence for which host a command uses: `login --hostname` (only during the `login` invocation itself) > `BASE44_API_URL` environment variable > `.env` files > the host saved from a previous login.

## Session Management

- Authentication tokens are stored locally on your device
- Tokens include expiration timestamps
- The session persists across CLI sessions
- Other commands will automatically use your stored credentials
- Use `npx base44 logout` to clear your session
- Use `npx base44 whoami` to check your current authentication status

## Notes

- You only need to login once per device
- If your session expires, you'll be prompted to login again when running authenticated commands
- The CLI automatically prompts for login when you run commands that require authentication
