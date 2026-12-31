# MCP Module

The consent step of connecting an AI client (e.g. Claude, an MCP-compatible tool) to the app's own MCP server, via `base44.mcp`.

- **`base44.mcp`** — User authentication mode only. There's no service-role or anonymous-only variant.
- Build a page in the app at the route the platform redirects to (the consent page) that calls these two methods. Most apps need this page once, not per-feature.

## Contents
- [Concepts](#concepts)
- [Methods](#methods)
- [Example](#example)
- [Type Definitions](#type-definitions)

---

## Concepts

When an AI client connects to the app's MCP server, the platform sends the current user's browser to the app's own consent page with an opaque `ctx` handle in the URL's query string. The consent page:
1. Calls `getConsentInfo(ctx)` to find out which AI client is asking for access and which tools it would get.
2. Shows the user that information and asks them to approve or deny.
3. Calls `respondToConsent(ctx, action)` and redirects the browser to the URL it returns, which sends the user back to the AI client.

Both methods send the user's session cookie together with any client token, so they work whether the user is signed in via cookie or token. Call them only from the app's own domain.

## Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `getConsentInfo(ctx)` | `Promise<McpConsentInfo>` | Reads what the AI client is asking for |
| `respondToConsent(ctx, action)` | `Promise<McpConsentResponse>` | Sends the user's approve/deny decision |

### `getConsentInfo(ctx)`

**Parameters:**

| Parameter | Type | Description | Required |
|-----------|------|-------------|----------|
| `ctx` | `string` | The `ctx` handle from the consent page's URL query string | Yes |

**Returns:** `Promise<McpConsentInfo>` — `{ app_name, client_name, authenticated, tools, login_path }`. `tools` is empty when `authenticated` is `false`.

**Throws:** a `Base44Error` with `status: 404` when the handle is unknown or has expired.

### `respondToConsent(ctx, action)`

**Parameters:**

| Parameter | Type | Description | Required |
|-----------|------|-------------|----------|
| `ctx` | `string` | The same `ctx` handle | Yes |
| `action` | `"approve" \| "deny"` | The user's decision | Yes |

A handle can be used once.

**Returns:** `Promise<McpConsentResponse>` — `{ redirect_url }`, the URL that returns the user to the AI client.

**Throws:** a `Base44Error` whose `status` tells you what to do next:
- `401` — the user isn't signed in to this app yet. The handle is still valid, so send them to login and back to the consent page.
- `400`, `403`, `404`, `409` — the request can't be completed and the handle is now spent. Ask the user to reconnect from their AI client.

## Example

```javascript
// Consent page
const ctx = new URLSearchParams(window.location.search).get("ctx");
const info = await base44.mcp.getConsentInfo(ctx);

if (!info.authenticated) {
  const returnTo = encodeURIComponent(`${window.location.pathname}?ctx=${encodeURIComponent(ctx)}`);
  window.location.href = `${info.login_path}?returnTo=${returnTo}&from_url=${returnTo}`;
} else {
  // Show info.client_name and info.tools, then on the user's click:
  const { redirect_url } = await base44.mcp.respondToConsent(ctx, "approve"); // or "deny"
  window.location.href = redirect_url;
}
```

---

## Notes

- **User authentication mode only.** `base44.mcp` isn't available under `base44.asServiceRole`.
- Use `info.authenticated` to decide whether to send the user to login — not `auth.isAuthenticated()` — because a session held only in a cookie counts here but not necessarily there.
- A tool's `kind` is `"entity"`, `"agent"`, `"function"`, or another string; check `entity`/`operation` (for `entity` tools) or `agent` (for `agent` tools) if you want to show more detail than the name and description.

---

## Type Definitions

```typescript
/** A tool an AI client is asking to use, as shown on the consent page. */
interface McpConsentTool {
  name: string;
  title?: string | null;
  description?: string | null;
  /** Whether the tool only reads data. */
  read_only_hint?: boolean;
  /** What the tool exposes: an entity operation, an agent, or a backend function. */
  kind?: "entity" | "agent" | "function" | string;
  /** The entity an 'entity' tool operates on. */
  entity?: string | null;
  /** The operation an 'entity' tool performs. */
  operation?: "read" | "create" | "update" | "delete" | string | null;
  /** The agent an 'agent' tool talks to. */
  agent?: string | null;
}

/** Display details of a pending authorization request for the app's MCP server. */
interface McpConsentInfo {
  app_name: string;
  /** The name of the AI client requesting access. */
  client_name: string;
  /** Whether the request came from a signed-in user of this app (cookie or token). */
  authenticated: boolean;
  /** Empty when authenticated is false. */
  tools: McpConsentTool[];
  /** The app's login route, to send a signed-out user to. */
  login_path: string;
}

/** The user's decision on an authorization request. */
type McpConsentAction = "approve" | "deny";

/** The result of responding to an authorization request. */
interface McpConsentResponse {
  /** The URL to send the browser to, which returns the user to the AI client. */
  redirect_url: string;
}

/** MCP module for the consent step of connecting an AI client to the app's MCP server. User authentication mode only (base44.mcp). */
interface McpModule {
  getConsentInfo(ctx: string): Promise<McpConsentInfo>;
  respondToConsent(ctx: string, action: McpConsentAction): Promise<McpConsentResponse>;
}
```
