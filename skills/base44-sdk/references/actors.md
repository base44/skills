# Actors Module

Connect to realtime server rooms via `base44.actors`.

An **actor** is a stateful server room over WebSockets. There is one live instance per room id, every client connected to that id shares it, and the actor is authoritative — clients send inputs, the actor validates and broadcasts the result.

## Contents
- [Methods](#methods)
- [Connecting](#connecting) (React, vanilla, reconnects)
- [Calling Methods](#calling-methods) (no connection needed, service role)
- [Instance Ids](#instance-ids)
- [Authentication](#authentication)
- [Writing an Actor](#writing-an-actor)
- [When to Use an Actor](#when-to-use-an-actor)
- [Type Definitions](#type-definitions)

## Methods

### `base44.actors.<ActorName>(instanceId)`

```javascript
base44.actors.ChatRoom(instanceId): ActorRef
```

- `<ActorName>`: the deployed actor's name — a property on `base44.actors`, **not** a string argument
- `instanceId`: the room id. Everyone who passes the same id shares one server instance
- Returns an `ActorRef` — a handle, not yet a connection. Besides `.connect()`, it exposes the actor's [callable methods](#calling-methods) by name

### `connect`

```javascript
actorRef.connect(options?): Connection
```

- `options.id` (optional): the connection id, which becomes the actor's `conn.id`. Supply a stable value so a reconnect reuses the same server-side identity; omit for an auto-generated one
- Returns a `Connection` synchronously — messages you send are buffered until the socket opens
- **Idempotent per ref**: calling `connect()` again on the *same* ref returns the same connection. But `base44.actors.ChatRoom(id)` mints a **new** ref on every call, so `base44.actors.ChatRoom(id).connect()` opens a **new** socket each time — hold the ref (or the connection) yourself, as the React example does

### `Connection.subscribe`

```javascript
connection.subscribe(callback): ActorSubscription
```

- `callback(data)`: called for every message the actor sends to this client
- Multiple listeners are allowed; returns `{ unsubscribe() }` which removes only that listener

### `Connection.send`

```javascript
connection.send(data): void
```

Sends a JSON message to the actor (arrives as `msg` in its `handleMessage`).

### `Connection.close`

```javascript
connection.close(): void
```

Tears down the socket, the heartbeat, and all listeners.

### `Connection.id`

The connection id the actor sees as `conn.id`.

## Connecting

### From React

```javascript
import { useEffect, useRef, useState } from "react";
import { base44 } from "@/api/base44Client";

function Board({ roomId }) {
  const [items, setItems] = useState([]);
  const roomRef = useRef(null);

  useEffect(() => {
    // Persist the conn id per tab so a page RELOAD reclaims the same seat.
    // A fresh id on every render would leak a seat per refresh.
    let connId = sessionStorage.getItem("connId");
    if (!connId) {
      connId = crypto.randomUUID();
      sessionStorage.setItem("connId", connId);
    }

    const room = base44.actors.BoardRoom(roomId).connect({ id: connId });
    roomRef.current = room;

    const sub = room.subscribe((msg) => {
      if (msg.type === "state") setItems(msg.items);
      else if (msg.type === "item") setItems((prev) => [...prev, msg.item]);
      // drop unknown types
    });

    return () => {
      sub.unsubscribe();
      room.close();
      roomRef.current = null;
    };
  }, [roomId]);

  const addItem = (text) =>
    roomRef.current?.send({ type: "upsert_item", id: crypto.randomUUID(), text });

  return <ItemList items={items} onAdd={addItem} />;
}
```

Send **operations, not outcomes**, and throttle high-frequency input (cursor moves ~20–30/s max) — never send once per render or animation frame.

**Always connect inside `useEffect` with a cleanup** — a bare `connect()` in the component body opens a socket per render.

### Vanilla

```javascript
const room = base44.actors.ChatRoom("lobby").connect();
const sub = room.subscribe((msg) => console.log(msg));

room.send({ type: "message", text: "hi" });

// later
sub.unsubscribe();
room.close();
```

### Reconnects

Reconnection, heartbeats, and half-open detection are handled by the SDK — you do not write retry logic. What you *do* control is identity: pass a stable `options.id` so the actor recognizes a returning client and can hand back its seat, role, or score. A reconnect replaces the stale socket holding that id without firing the actor's `handleClose`, which is what makes the seat reclaimable.

Persist that id in **`sessionStorage`** (per tab), not `localStorage` — two *live* connections cannot share an id, so a second tab reusing it is refused.

**React Native:** the same API applies, but there is no `sessionStorage` — keep the connection id in module scope or state. A fresh launch mints a new identity.

`base44.cleanup()` closes every live room, so a forgotten `close()` cannot leak a heartbeat timer.

## Calling Methods

Besides `connect()`, a ref also exposes the actor's **callable methods** by name — a request/response call that doesn't need a WebSocket connection:

```javascript
const { kicked } = await base44.actors.ChatRoom(roomId).kick({ userId });
```

- Only methods the actor lists in its `static callable` array are callable this way; anything else rejects with a 404
- Works even when no client is connected to that room — it's a plain HTTP request under the hood, not a message over the socket
- Resolves to whatever the actor's method returns; a method that throws an `ActorError(status, message)` rejects the call with that `status`
- `connect`, `then`, `toJSON`, and `Object.prototype` members (`hasOwnProperty`, `constructor`, …) are never treated as callable method names, so a ref is safe to `await`, log, or pass to `JSON.stringify`
- Rate-limited to 300 calls a minute per caller per app, multiplied by the workspace plan's rate-limit multiplier; over the limit the call rejects with a 429. Don't call a method in a tight loop or once per client per tick — batch the work into one call, or `broadcast()` from inside the actor

**From server code (service role):**

```javascript
// base44/functions/notifyVideoReady.ts
await base44.asServiceRole.actors.VideoRoom(userId).videoReady({ id: videoId });
```

Backend functions and server routes call methods this way, including the ones workflow steps run. `base44.asServiceRole.actors` mirrors `base44.actors` but only calls methods — server code can't hold a WebSocket connection, so there's no `.connect()` here. The actor sees this caller's identity as `{ type: "service" }` (see [Authentication](#authentication)).

**On the actor**, declare which methods are callable and read the caller's identity from the second argument:

```javascript
import { Actor, ActorError } from "base44:runtime/actors";

export default class ChatRoom extends Actor {
  static callable = ["kick"];

  async kick(args, { identity }) {
    if (identity.type !== "authenticated") throw new ActorError(403, "Forbidden");
    this.broadcast({ type: "left", userId: args.userId });
    return { kicked: true };
  }
  // handleConnect / handleMessage / handleClose as usual
}
```

- A method not named in `static callable`, or a hook-shaped name (`handle*`, `on*`, `_*`), is never callable — calling it from a client rejects with 404
- The method runs as `method(args, context)`, where `context.identity` is the caller's verified identity (`authenticated`, `anonymous`, or `service`) and `context.request` carries the caller's own credential — pass it to `createClientFromRequest(context.request)` to act as the caller, as in a backend function. Don't store `context.request`
- Throw `new ActorError(status, message)` to refuse the call with that HTTP status; any other thrown error surfaces as a generic failure
- A method can `this.broadcast(...)` to notify connected clients, same as from `handleMessage`

## Instance Ids

The instance id is what separates one room from another.

- Printable ASCII, 1–256 characters, **no `/`**
- Use a meaningful id when the room is public or discoverable (e.g. a `Room` entity's record id)
- **Private rooms:** there is no room-level auth — the id *is* the admission control. Mint it with `crypto.randomUUID()`, keep it out of any readable list, and share it only as an invite link or code

## Authentication

Actors use direct connections. The SDK authenticates a connection-token request using the user's existing session, then opens the WebSocket directly to Cloudflare with the returned credentials. You do not mint or pass tokens yourself. Anonymous (logged-out) connections are allowed when the app permits them, and a login or logout is picked up on the next reconnect.

On the actor, `conn.identity` is the platform-verified principal: `{ type: "authenticated", userId }` or `{ type: "anonymous", anonymousId }`. It survives hibernation. For user attribution and permissions, check for an authenticated identity and use `userId` — never a user id supplied in a message. An anonymous visitor is not a signed-in user.

`conn.id` is client-chosen reconnect bookkeeping. Keep it out of broadcasts, public records, and author fields; use a separate server-assigned participant id for presence. A returning connection id alone must not grant access to another user's state or permissions.

A [callable method](#calling-methods) sees the caller's identity the same way, via `context.identity` (the method's second argument) instead of `conn.identity` — with one addition: a call made through `base44.asServiceRole.actors` carries `{ type: "service" }`, since it's the app's own server code and not a connected client.

## Writing an Actor

Actors live in `base44/actors/<Name>/entry.ts` and default-export a class extending `Actor`:

```javascript
// base44/actors/ChatRoom/entry.ts
import { Actor } from "base44:runtime/actors";

export default class ChatRoom extends Actor {
  async handleStart() {
    this.history = (await this.storage.get("history")) ?? [];
  }

  handleConnect(conn) {
    conn.send({ type: "history", messages: this.history });   // just this client
    this.broadcast({ type: "joined" });                     // the whole room
  }

  async handleMessage(conn, msg) {
    if (msg?.type !== "message" || typeof msg.text !== "string") return;
    const authorUserId = conn.identity?.type === "authenticated" ? conn.identity.userId : null;
    const entry = { authorUserId, text: msg.text.slice(0, 2000) };
    this.history = [...this.history, entry].slice(-100);
    await this.storage.put("history", this.history);          // survives hibernation
    this.broadcast({ type: "message", ...entry });
  }

  handleClose(conn) {
    this.broadcast({ type: "left" });
  }
}
```

This example attributes signed-in authors with verified `userId`; guest messages have `authorUserId: null`. Connection IDs never enter the chat history or presence messages.

Instance fields are lost when the room hibernates: persist in `this.storage` and rehydrate in `handleStart`. `this.broadcast()` sends room-wide state; `conn.send()` sends to one client. `this.client` uses the **anonymous** role, while `this.client.asServiceRole` provides admin-level access for validated, room-owned work. Persist canonical room results from the actor through `asServiceRole`, using an explicit field from authenticated `conn.identity.userId` when attribution is needed. Keep frontend writes limited to user-owned records.

`this.client` always operates on production data: an actor runs server-side with no per-connection identity, so a Test DB preview selected in the app editor doesn't apply here.

To let callers run a request/response method on this actor without connecting — e.g. `kick({ userId })` from a client or from server code via `asServiceRole` — declare it in `static callable` and read the caller's identity from the second argument; see [Calling Methods](#calling-methods).

For the complete authoring contract — naming, lifecycle handlers, storage and hibernation, scheduled wakes, rooms and discovery, deployment — see [actors-create.md](../../base44-cli/references/actors-create.md) in base44-cli.

## When to Use an Actor

| Reach for `actors` | Reach for something else |
|--------------------|--------------------------|
| Multiplayer sessions, collaborative boards/docs | Live list of records → `base44.entities.Thing.subscribe()` |
| Presence, live cursors, typing indicators | Single-user state → `entities` |
| In-room chat, live auctions, shared timers | Request/response or background work → `functions.invoke()` |

## Type Definitions

**How to get typed actor names:** the Base44 CLI generates an augmentation of `ActorNameRegistry` from your project (`base44 types generate`). For how to run it, use the **base44-cli** skill.

**Message types** are hand-authored in `ActorRegistry`, so the actor and the client share one source of truth. Put this in a declaration file included by your TypeScript project (e.g. `base44/.types/actor-messages.d.ts`). Keep the top-level import: it makes this a module augmentation instead of shadowing the SDK's exports.

```typescript
import "@base44/sdk";

declare module "@base44/sdk" {
  interface ActorRegistry {
    ChatRoom: {
      toClient:
        | { type: "history"; messages: { authorUserId: string | null; text: string }[] }
        | { type: "message"; authorUserId: string | null; text: string }
        | { type: "joined" | "left" };
      toServer: { type: "message"; text: string };
      methods: { kick: (args: { userId: string }) => { kicked: boolean } };
    };
  }
}
```

With that in place, `subscribe` callbacks, `send` payloads, and method calls are typed:

```typescript
const room = base44.actors.ChatRoom("lobby");
const conn = room.connect();
conn.subscribe((msg) => { /* msg is the toClient union */ });
conn.send({ type: "message", text: "hi" });   // checked against toServer

const { kicked } = await room.kick({ userId });   // checked against methods.kick
```

Once `ChatRoom` declares a `methods` map, only the names listed there type-check as calls on `base44.actors.ChatRoom(...)` — add every `static callable` name to `methods` so a typo is caught at compile time instead of a 404 at runtime. An actor name with no `methods` field in `ActorRegistry` (or no registry entry at all) falls back to an untyped call signature, `(args?: unknown) => Promise<unknown>`, for any name.

Type the actor class off the same registry so the two cannot drift:

```typescript
import { Actor } from "base44:runtime/actors";
import type { ActorRegistry } from "@base44/sdk";

type Reg = ActorRegistry["ChatRoom"];

export default class ChatRoom extends Actor<Reg["toServer"], Reg["toClient"]> { /* … */ }
```

`base44:runtime/actors` is a virtual module resolved at deploy time, so add an ambient declaration for your editor (e.g. `base44/.types/runtime.d.ts`):

```typescript
declare module "base44:runtime/actors" {
  export {
    Actor,
    type Conn,
    ActorError,
    type ActorCallContext,
    type ActorCallIdentity,
    type ActorConnectionIdentity,
  } from "@base44/sdk";
}
```

### Interfaces

```typescript
/**
 * Registry of actor names.
 * Auto-populated by `base44 types generate`. Do not edit by hand.
 */
interface ActorNameRegistry {}

/**
 * Registry of actor message types.
 * Augment this interface to type subscribe callbacks and send payloads.
 */
interface ActorRegistry {}

/** Options for ActorRef.connect(). */
interface ActorConnectOptions {
  /** The connection id — becomes the actor's `conn.id`. Omit for an auto-generated one. */
  id?: string;
}

/** Handle for one listener registered via Connection.subscribe(). */
interface ActorSubscription {
  /** Remove this listener; other listeners and the socket stay live. */
  unsubscribe(): void;
}

/** Every actor name known to the registries, typed or just name-complete. */
type AllActorNames = keyof ActorRegistry | keyof ActorNameRegistry;

/** Resolve a name to its message types via ActorRegistry; `unknown` if untyped. */
type ToClientFor<N extends string> =
  N extends keyof ActorRegistry ? ActorRegistry[N]["toClient"] : unknown;
type ToServerFor<N extends string> =
  N extends keyof ActorRegistry ? ActorRegistry[N]["toServer"] : unknown;

/** A live connection to an actor instance. */
interface Connection<N extends string = string> {
  /** The connection id (the value the actor sees as `conn.id`). */
  readonly id: string;
  /** Register a message listener. Multiple are allowed. */
  subscribe(callback: (data: ToClientFor<N>) => void): ActorSubscription;
  /** Send a message. Buffered by the socket until it is open. */
  send(data: ToServerFor<N>): void;
  /** Tear down the socket, heartbeat, and all listeners. */
  close(): void;
}

/** A single method call: args is optional when the method's declared arg type allows undefined. */
type ActorMethodCall<F> = F extends (args: infer A, ...rest: never[]) => infer R
  ? undefined extends A
    ? (args?: A) => Promise<Awaited<R>>
    : (args: A) => Promise<Awaited<R>>
  : never;

/** Resolve a name to its typed callable methods via ActorRegistry; an untyped call signature otherwise. */
type ActorMethods<N extends string> = N extends keyof ActorRegistry
  ? ActorRegistry[N] extends { methods: infer M }
    ? { [K in keyof M]: ActorMethodCall<M[K]> }
    : Record<string, (args?: unknown) => Promise<unknown>>
  : Record<string, (args?: unknown) => Promise<unknown>>;

/** The connect-only half of ActorRef. */
interface ActorConnectable<N extends string = string> {
  /** Open the WebSocket and return the Connection. Idempotent. */
  connect(options?: ActorConnectOptions): Connection<N>;
}

/** A handle to one actor instance — `base44.actors.MyActor(id)`. Also exposes the actor's callable methods by name. */
type ActorRef<N extends string = string> = ActorConnectable<N> & ActorMethods<N>;

/** Client for a single named actor — call it with an instance id. */
interface ActorClient<N extends string = string> {
  (instanceId: string): ActorRef<N>;
}

/** A reference for server code (service role): only calls methods, no connection. */
type ServiceRoleActorRef<N extends string = string> = ActorMethods<N>;

/** `base44.asServiceRole.actors`: selects a session whose methods to call. Registered names (ActorRegistry/ActorNameRegistry) get typed methods; any other name falls back to untyped. */
type ServiceRoleActorsModule = {
  [K in AllActorNames]: (instanceId: string) => ServiceRoleActorRef<string & K>;
} & Record<string, (instanceId: string) => ServiceRoleActorRef>;
```

Server-side types (`Actor`, `Conn`, `Storage`) come from the actor base class:

```typescript
/** Who a client is, verified by the platform: a logged-in user or an anonymous visitor. */
type ActorConnectionIdentity =
  | Readonly<{ type: "authenticated"; userId: string }>
  | Readonly<{ type: "anonymous"; anonymousId: string }>;

/** Who called one of the actor's callable methods: a client, or the app's server code (service role). */
type ActorCallIdentity = ActorConnectionIdentity | Readonly<{ type: "service" }>;

/** What a callable method receives besides its args. */
interface ActorCallContext {
  identity: ActorCallIdentity;
  /** Carries the caller's own credential, so `createClientFromRequest(request)` acts
   *  as the caller, as in a backend function. Don't store it. */
  request: Request;
}

/** Throw from a callable method to refuse the call with a 4xx status. */
class ActorError extends Error {
  constructor(readonly status: number, message: string);
}

interface Conn<Send = unknown> {
  /** Unique per-connection id (one per socket/tab). */
  id: string;
  /** Platform-verified principal, preserved across hibernation. */
  identity?: ActorConnectionIdentity;
  send(data: Send): void;
  reject(code: number, reason: string): void;
}

interface Storage {
  get<T>(key: string): Promise<T | undefined>;
  put(key: string, value: unknown): Promise<void>;
  delete(key: string): Promise<boolean>;
  /** Wipe the room's entire persisted storage. */
  deleteAll(): Promise<void>;
}

abstract class Actor<Incoming = unknown, Outgoing = unknown> {
  abstract handleConnect(conn: Conn<Outgoing>): void | Promise<void>;
  abstract handleMessage(conn: Conn<Outgoing>, msg: Incoming): void | Promise<void>;
  abstract handleClose(conn: Conn<Outgoing>): void | Promise<void>;
  /** The managed ticker's callback. Runs only while `shouldTick()` returns true. */
  abstract handleTick(): void | Promise<void>;
  handleStart(): void | Promise<void>;
  /**
   * The methods a caller may run on a session, as `base44.actors.<Name>(id).<method>(args)`
   * from a client or `base44.asServiceRole.actors.<Name>(id).<method>(args)` from server code.
   * Nothing else is callable, and a hook-shaped name (`handle*`, `on*`, `_*`) never is.
   * Each runs as `this[method](args, context: ActorCallContext)`, even with no client connected.
   */
  static callable?: readonly string[];
  /** Declared `protected` in the base class — see note below. */
  protected handleWake(key: string): void | Promise<void>;
  protected schedule(key: string, at: number | Date): Promise<void>;
  protected cancelSchedule(key: string): Promise<void>;
  protected broadcast(data: Outgoing): void;
  protected getConnections(): Conn<Outgoing>[];
  protected get instanceId(): string;
  protected get storage(): Storage;
  /** Anonymous client with an asServiceRole client for validated, room-owned work. */
  protected get client(): Base44Client;
  /** Override to opt into the managed ticker; must be cheap and side-effect free. Declared `protected` in the base class — see note below. */
  protected shouldTick?(): boolean;
  /** Ticker period in ms. Default 100. Declared `protected` in the base class — see note below. */
  protected tickIntervalMs: number;
}
```

The members you **implement as the actor's public lifecycle** (`handleConnect`, `handleMessage`, `handleClose`, `handleTick`, `handleStart`) are abstract or public with no modifier — override them without one. `handleWake`, `shouldTick`, and `tickIntervalMs` are declared `protected` in the base class, but TypeScript allows a subclass to *widen* an inherited member's visibility, so a plain (unmarked, i.e. public) override of any of these three still compiles — only the opposite direction, narrowing a public base member to `protected` in your override, is the compile error (`TS2416`). The members you only **call** (`broadcast`, `getConnections`, `schedule`, `cancelSchedule`, `instanceId`, `storage`, `client`) are `protected`: reachable via `this` inside your actor, invisible from outside it.

`handleTick` is an abstract member, so a **TypeScript** actor has to declare it to compile — `handleTick() {}` is all it needs. Plain-JavaScript actors can omit it.

It only *runs* if you opt into the managed ticker by overriding `shouldTick()`: the platform then calls `handleTick()` every `tickIntervalMs` while that returns true, and stops (letting the room idle out) when it returns false. Reach for it when the room must advance on its own — a game loop, a visible countdown, a simulation step — and see the base44-cli skill's [actors-create.md](../../base44-cli/references/actors-create.md#the-managed-ticker-opt-in) for the full pattern.

## Notes

- `base44.actors.<Name>(id)` returns a handle; you must call `.connect()` to get a `Connection`
- `subscribe`, `send`, and `close` live on the **`Connection`**, not on the ref
- Messages are JSON in both directions; `type` values beginning with `__` are reserved by the platform
- Actors are frontend-facing: the client connects from the browser, and the actor itself *is* the backend half
- Actors do not run under `base44 dev` — verify against a deployed actor
- `base44.asServiceRole.actors` is the one way server code reaches an actor — it only calls `static callable` methods, since server code can't hold a connection
