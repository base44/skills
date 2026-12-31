# App Connections Module

Server-side access to resources that **another app in the same workspace has shared** with this app, via `base44.asServiceRole.appConnections`.

**Backend/service role only.** The connection acts as your app, not as the current user — the provider's record access rules don't filter results, so check the current user's permissions in your backend function before making a call or returning data.

## Contents
- [Methods](#methods)
- [Examples](#examples)
- [Type Definitions](#type-definitions)

## Concepts

- **Provider app**: The other app in the workspace that shared a resource (entity table or function) with this app.
- **`forApp(providerId)`**: Gets a client scoped to one provider app, identified by its app ID (renaming the app doesn't change the ID). Creating the client doesn't grant access — each call checks the current sharing grant.

## Methods

Returned by `base44.asServiceRole.appConnections.forApp(providerId)`:

| Method | Signature | Description |
|--------|-----------|-------------|
| `list(entity, options?)` | `Promise<{items, next_cursor}>` | Read a page of records with optional equality filters |
| `create(entity, data)` | `Promise<{id}>` | Create one record in the provider app |
| `update(entity, id, data)` | `Promise<{id}>` | Update one record |
| `delete(entity, id)` | `Promise<{success}>` | Delete one record |
| `invoke(name, data)` | `Promise<unknown>` | Call a shared function, without a current user, in the provider app |

## Examples

### Read records

```javascript
// Backend function only
export default async function (req) {
  const base44 = createClientFromRequest(req);

  const user = await base44.auth.me();
  if (!user?.id) throw new Error("Sign in first");

  const crm = base44.asServiceRole.appConnections.forApp("6820f3a4e7b91d003c45a1f9");
  const page = await crm.list("Deal", { filter: { customer_id: user.id } });

  return Response.json(page.items);
}
```

### Create, update, delete

```javascript
const crm = base44.asServiceRole.appConnections.forApp("6820f3a4e7b91d003c45a1f9");

const lead = await crm.create("Lead", { name: "Alice" });
await crm.update("Lead", lead.id, { status: "new" });
await crm.delete("Lead", lead.id);
```

### Call a shared function

```javascript
const crm = base44.asServiceRole.appConnections.forApp("6820f3a4e7b91d003c45a1f9");
const quote = await crm.invoke("calculateQuote", { productId: "123" });
```

## Important Notes

- Requires the resource (entity or function) to be shared with this app by the provider app's workspace.
- `list()` pages size 1–100, defaults to 50; equality filters only.
- `invoke()` runs the shared function with no current user — a function that requires one will reject.
- Rejects with a `Base44Error` when the app lacks the needed access (read/create/update/delete/invoke) for that resource.

## Type Definitions

```typescript
/** Gets a client for another app's shared resources. Backend/service role only. */
interface AppConnectionsModule {
  /**
   * Gets a client for another app. Creating the client doesn't grant access.
   * Each call checks the current grant.
   * @param providerId - The other app's ID. Renaming the app doesn't change its ID.
   * @throws {Error} If the app ID is invalid.
   */
  forApp(providerId: string): AppConnection;
}

/** Calls the selected provider as the current app. */
interface AppConnection {
  /** Reads a page of records with optional equality filters. Page size 1-100, defaults to 50. */
  list(entity: string, options?: {
    filter?: Record<string, string | number | boolean | null>;
    cursor?: string;
    limit?: number;
  }): Promise<{ items: Record<string, unknown>[]; next_cursor: string | null }>;

  /** Creates one record in the other app. Returns only the new record ID. */
  create(entity: string, data: Record<string, unknown>): Promise<{ id: string }>;

  /** Updates one record after your backend verifies the caller can edit it. */
  update(entity: string, id: string, data: Record<string, unknown>): Promise<{ id: string }>;

  /** Deletes one record after your backend verifies the caller can delete it. */
  delete(entity: string, id: string): Promise<{ success: boolean }>;

  /** Calls a shared function without a current user in the provider app. */
  invoke(name: string, data: Record<string, unknown>): Promise<unknown>;
}
```

Also available only as `base44.asServiceRole.appConnections` — there is no frontend/user-mode equivalent.
