# App Connections Module

Server-side access to resources that another app in the same workspace has shared with this app, via `base44.asServiceRole.appConnections`.

- **Backend/service role only.** Available at `base44.asServiceRole.appConnections`. There is no frontend-accessible `base44.appConnections`.
- The connection acts as your app, not as the current user — your backend function must check the current user's own permissions itself before making a call or returning data. The provider app's record access rules don't filter results for your current user.

## Contents
- [Concepts](#concepts)
- [Methods](#methods)
- [Examples](#examples)
- [Type Definitions](#type-definitions)

---

## Concepts

- **Provider app**: The other app in the same workspace that shared a table or function with this app.
- **Shared table / function**: A resource the provider app's owner explicitly exposed to this app. Exposing resources is configured in the provider app, not in the SDK.
- **`forApp(providerId)`**: Gets a client scoped to one provider app. Creating this client doesn't grant access by itself — every call checks the current grant, so access can be revoked on the provider's side at any time.

## Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `appConnections.forApp(providerId)` | `AppConnection` | Gets a client scoped to another app in the workspace |
| `AppConnection.list(entity, options?)` | `Promise<{items, next_cursor}>` | Reads a page of shared records with optional equality filters |
| `AppConnection.create(entity, data)` | `Promise<{id}>` | Creates one record in the other app |
| `AppConnection.update(entity, id, data)` | `Promise<{id}>` | Updates one record in the other app |
| `AppConnection.delete(entity, id)` | `Promise<{success}>` | Deletes one record in the other app |
| `AppConnection.invoke(name, data)` | `Promise<unknown>` | Calls a shared function, without a current user in the provider app |

`providerId` is the other app's ID (its Mongo-style ObjectId, unaffected by renaming the app). `forApp()` throws a plain `Error` immediately if either the current app's ID or `providerId` isn't a valid ID — it doesn't wait for a network round trip to fail.

## Examples

### Get a client for another app

```javascript
// Backend function
import { createClientFromRequest } from "npm:@base44/sdk";

export default async function (req) {
  const base44 = createClientFromRequest(req);
  const crm = base44.asServiceRole.appConnections.forApp("6820f3a4e7b91d003c45a1f9");
  // crm is now scoped to that one provider app
}
```

### Read records (with a filter, cursor, and page size)

```javascript
const user = await base44.auth.me();
if (!user?.id) throw new Error("Sign in first");

const crm = base44.asServiceRole.appConnections.forApp("6820f3a4e7b91d003c45a1f9");
const page = await crm.list("Deal", {
  filter: { customer_id: user.id },
  limit: 25,
});
console.log(page.items, page.next_cursor);
```

`list()` defaults to a page size of 50 (max 100). `filter` only supports equality on each field (`Record<string, string | number | boolean | null>`) — no operators like `$gt`/`$in`. Pass `next_cursor` from one page as the next call's `cursor` to continue.

### Create, update, delete

```javascript
const crm = base44.asServiceRole.appConnections.forApp("6820f3a4e7b91d003c45a1f9");

const lead = await crm.create("Lead", { name: "Alice" });
await crm.update("Lead", lead.id, { status: "new" });
await crm.delete("Lead", lead.id);
```

`update()` and `delete()` only check that the *app connection* has access — your backend function is responsible for verifying the current user is allowed to edit or delete that specific record before calling these.

### Call a shared function

```javascript
const crm = base44.asServiceRole.appConnections.forApp("6820f3a4e7b91d003c45a1f9");
const quote = await crm.invoke("calculateQuote", { productId: "123" });
```

`invoke()` calls the shared function with no current user in the provider app — a function that requires a user rejects the call.

---

## Notes

- **Backend only, service role only.** There's no user-authentication or frontend variant.
- **The connection acts as your app.** Access is governed by what the provider app shared with this app, not by the current user's permissions in either app — always check the current user's own permissions in your backend function first.
- **Revocable per call.** The provider can revoke access at any time; `forApp()` succeeding doesn't guarantee a later call succeeds.
- Each method rejects with a `Base44Error` when the app lacks the corresponding access (read/create/update/delete/invoke), or when `invoke()` is denied or the function requires a user.

---

## Type Definitions

```typescript
/** Uses resources that another app in the same workspace has shared with this app. Service role only (base44.asServiceRole.appConnections). */
interface AppConnectionsModule {
  /** Gets a client for another app. Creating the client doesn't grant access — each call checks the current grant. */
  forApp(providerId: string): AppConnection;
}

/** Calls the selected provider app as the current app. */
interface AppConnection {
  /** Reads a page of records with optional equality filters. Page size defaults to 50, max 100. */
  list(entity: string, options?: {
    filter?: Record<string, string | number | boolean | null>;
    cursor?: string;
    limit?: number;
  }): Promise<{ items: Record<string, unknown>[]; next_cursor: string | null }>;

  /** Creates one record in the other app. Returns only the new record ID. */
  create(entity: string, data: Record<string, unknown>): Promise<{ id: string }>;

  /** Updates one record. Your backend must verify the current user can edit it first. */
  update(entity: string, id: string, data: Record<string, unknown>): Promise<{ id: string }>;

  /** Deletes one record. Your backend must verify the current user can delete it first. */
  delete(entity: string, id: string): Promise<{ success: boolean }>;

  /** Calls a shared function without a current user in the provider app. */
  invoke(name: string, data: Record<string, unknown>): Promise<unknown>;
}
```
