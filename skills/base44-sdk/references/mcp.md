# MCP Module

The consent step of connecting an AI client (e.g. Claude, ChatGPT) to your app's MCP server, via `base44.mcp`.

- **`base44.mcp`** — Read a pending authorization request and send the user's approve/deny decision (user authentication mode only).

## Contents
- [Overview](#overview)
- [Methods](#methods)
- [Notes](#notes)
- [Type Definitions](#type-definitions)

---

## Overview

When an AI client connects to your app's MCP server, the platform sends the user to your app's consent page with an opaque `ctx` handle in the URL (e.g. `https://yourapp.com/consent?ctx=...`). Build that page with this module to:

1. Read what the AI client is asking for — its name and the tools it wants (`getConsentInfo()`).
2. Send the user's decision — approve or deny (`respondToConsent()`).

Both methods send the user's session cookie along with the client's token, so they work for a user signed in either way. Call them from the app's own domain, on a page that's part of your app.

## Methods

| Method | Signature | Description |
|--------|-----------|--------------|
| `getConsentInfo(ctx)` | `Promise<McpConsentInfo>` | Retrieves the display details of a pending authorization request |
| `respondToConsent(ctx, action)` | `Promise<McpConsentResponse>` | Sends the user's decision on an authorization request |

### `getConsentInfo(ctx)`

**Parameters:**

| Parameter | Type | Description | Required |
|-----------|------|-------------|----------|
| `ctx` | `string` | The `ctx` handle from the consent page URL. | Yes |

**Returns:** `Promise<McpConsentInfo>` — see [Type Definitions](#type-definitions). `tools` is empty when `authenticated` is `false` — load it again after the user signs in.

**Throws:** a `Base44Error` with `status: 404` when the handle is unknown or has expired.

**Example:**

```javascript
// Load the request, sending a signed-out user to login first
const ctx = new URLSearchParams(window.location.search).get("ctx");
const info = await base44.mcp.getConsentInfo(ctx);

if (!info.authenticated) {
  const returnTo = encodeURIComponent(`${window.location.pathname}?ctx=${encodeURIComponent(ctx)}`);
  window.location.href = `${info.login_path}?returnTo=${returnTo}&from_url=${returnTo}`;
  // After login, the user lands back on this page with the same ctx.
}
```

### `respondToConsent(ctx, action)`

**Parameters:**

| Parameter | Type | Description | Required |
|-----------|------|-------------|----------|
| `ctx` | `string` | The `ctx` handle from the consent page URL. | Yes |
| `action` | `'approve' \| 'deny'` | The user's decision. | Yes |

**Returns:** `Promise<McpConsentResponse>` — `{ redirect_url }`, the URL that returns the user to the AI client.

A handle can be used once.

**Throws:** a `Base44Error` whose `status` tells you what to do next:
- `401` — the user isn't signed in to this app. The handle is still valid — send them to login and back, then call `respondToConsent()` again.
- `400`, `403`, `404`, `409` — the request can't be completed and the handle is spent. Ask the user to reconnect from their AI client.

**Example:**

```javascript
// Approve the request and return to the AI client
const { redirect_url } = await base44.mcp.respondToConsent(ctx, "approve");
window.location.href = redirect_url;
```

```javascript
// Deny the request
const { redirect_url } = await base44.mcp.respondToConsent(ctx, "deny");
window.location.href = redirect_url;
```

---

## Notes

- **User authentication mode only.** `mcp` exists only as `base44.mcp`, built from a client created with `createClient()` (or an unauthenticated/anonymous client). There's no `base44.asServiceRole.mcp`.
- **Build a real page, not a backend function.** The consent page is a frontend route in your app (e.g. `/mcp/consent`) that reads `ctx` from `window.location`, not something a backend function handles.
- **A handle is single-use.** Once `respondToConsent()` succeeds or fails with `400`/`403`/`404`/`409`, that `ctx` is spent — don't retry it; send the user back to their AI client to reconnect.
- This is unrelated to the `mcpProfileId` used by [`live-sessions`](live-sessions.md#methods) and the (now-legacy) [`voice`](voice.md#methods) module, which selects which of your app's tools a voice agent can use. This module instead handles a *human* approving an *AI client's* access to those tools over MCP.

---

## Type Definitions

```typescript
/** A tool an AI client is asking to use, as shown on the consent page. */
interface McpConsentTool {
  /** The tool's name. */
  name: string;
  /** The tool's display title. */
  title?: string | null;
  /** What the tool does. */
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
  /** The app's name. */
  app_name: string;
  /** The name of the AI client requesting access. */
  client_name: string;
  /**
   * Whether the request came from a signed-in user of this app.
   * Use this to decide whether to send the user to login, not auth.isAuthenticated():
   * a session held only in a cookie counts here.
   */
  authenticated: boolean;
  /** The tools the AI client would get access to. Empty when authenticated is false. */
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

/** MCP module for the consent step of connecting an AI client to the app's MCP server. User authentication mode only. */
interface McpModule {
  getConsentInfo(ctx: string): Promise<McpConsentInfo>;
  respondToConsent(ctx: string, action: McpConsentAction): Promise<McpConsentResponse>;
}
```
