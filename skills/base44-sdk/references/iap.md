# In-App Purchases (iOS) Module

Server-side verification and delivery of Apple StoreKit purchases for a branded iOS app, via `withIap()` and `base44.payments.iap`.

- **Backend only, service role required.** Import from `@base44/sdk/iap`. Wraps an existing service-role client (from `createClientFromRequest()`) to add `base44.payments.iap`; the original client is unchanged.
- For web/standard checkouts (Stripe, PayPal, Base44 Payments/Wix), see [payments.md](payments.md). This module is only for a branded iOS app that sells through Apple's in-app purchase system.

## Contents
- [Concepts](#concepts)
- [Setup](#setup)
- [Methods](#methods)
- [Examples](#examples)
- [Type Definitions](#type-definitions)

---

## Concepts

- **`withIap(base44, config)`**: Takes a service-role client and returns a new client whose `payments.iap` can verify and record Apple purchases. Call it once per request, after `createClientFromRequest()`.
- **Products**: Configured server-side, not fetched from the SDK — `Consumable` (grants credits), `Non-Consumable` (permanent unlock), and `Auto-Renewable Subscription` (a plan).
- **Ledger entities**: Purchases and subscription periods are recorded in two of your app's own entities, `ApplePurchaseGrant` and `ApplePurchaseEvent`. Create both from `APPLE_PURCHASE_SCHEMAS` before accepting payments — only the service role can read or write them.
- **Sandbox vs Production**: Both environments are tracked independently; `fulfillPurchase()` and `handleNotification()` infer the environment from the signed transaction/payload, while `getEntitlements()` takes it as a parameter (defaults to `'Production'`).
- **Account token**: `getAccountToken()` derives a stable UUID for the current user to pass to StoreKit at checkout, so a later purchase can be matched back to them.

## Setup

1. Create the `ApplePurchaseGrant` and `ApplePurchaseEvent` entities in your app from `APPLE_PURCHASE_SCHEMAS` (exported alongside `withIap`).
2. In a backend function, wrap the service-role client:

```typescript
import { createClientFromRequest } from "@base44/sdk";
import { withIap } from "@base44/sdk/iap";

export default async function (req: Request) {
  const base44 = withIap(createClientFromRequest(req), {
    bundleId: "com.example.shop",
    appAppleId: 123456789,
    products: {
      "shop.credits_10": { type: "Consumable", credits: 10 },
      "shop.pro_unlock": { type: "Non-Consumable" },
      "shop.pro_monthly": { type: "Auto-Renewable Subscription" },
    },
    // Optional: enables live subscription status checks with Apple
    subscriptionKey: {
      issuerId: Deno.env.get("APPLE_ISSUER_ID")!,
      keyId: Deno.env.get("APPLE_KEY_ID")!,
      signingKey: Deno.env.get("APPLE_SIGNING_KEY")!,
    },
  });
  // Use base44.payments.iap.*
}
```

Keep `bundleId`, `appAppleId`, product config, and `subscriptionKey` in backend secrets — never in the frontend or the branded iOS shell.

## Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `payments.iap.getAccountToken()` | `Promise<string>` | Gets the current user's stable account token for checkout |
| `payments.iap.fulfillPurchase({signedTransaction})` | `Promise<ApplePurchaseAcknowledgment>` | Verifies and records a signed purchase, restore, or renewal |
| `payments.iap.getEntitlements({environment?})` | `Promise<AppleEntitlements>` | Reads the current user's credits, unlocks, and subscription access |
| `payments.iap.handleNotification({signedPayload})` | `Promise<void>` | Verifies and records an App Store Server Notification (webhook) |

### `getAccountToken()`

Derives the current user's stable account token (a UUID) to pass to StoreKit when presenting the purchase sheet, so Apple's signed transaction can be matched back to this user later. **Throws** when there's no authenticated current user.

### `fulfillPurchase({ signedTransaction })`

Verifies the signed StoreKit transaction JWS from the branded iOS shell against the current user and the configured product catalog, then records delivery: a consumable's credits are added, a non-consumable is unlocked, and a subscription is enrolled. Repeating the call with the same transaction returns the same acknowledgment instead of delivering twice — finish the StoreKit transaction only after you get one back. **Throws** when authentication, verification, or recording fails; leave the StoreKit transaction unfinished so it can be retried.

### `getEntitlements({ environment? })`

Reads the current user's credits (purchased minus refunded, not minus app-managed spending), permanent unlocks, and subscription access, for one environment (`'Production'` or `'Sandbox'`, defaults to `'Production'`). Without a configured `subscriptionKey`, subscription access reflects the latest signed period on file; with one, it's refreshed live from Apple.

### `handleNotification({ signedPayload })`

Verifies an [App Store Server Notification V2](https://developer.apple.com/documentation/appstoreservernotifications) payload and records renewals, refunds, reversals, and revocations for enrolled buyers. Call this from the webhook route your backend exposes to Apple. **Throws** when signature verification or storage fails — return a failure response to Apple so it retries.

## Examples

```typescript
// Deliver an authenticated purchase
import { createClientFromRequest } from "@base44/sdk";
import { withIap } from "@base44/sdk/iap";

export default async function (req: Request) {
  const base44 = withIap(createClientFromRequest(req), {
    bundleId: "com.example.shop",
    appAppleId: 123456789,
    products: { "shop.credits_10": { type: "Consumable", credits: 10 } },
  });

  const { signedTransaction } = await req.json();
  const acknowledgment = await base44.payments.iap.fulfillPurchase({ signedTransaction });
  return Response.json(acknowledgment);
}
```

```typescript
// Check access before returning protected content
const access = await base44.payments.iap.getEntitlements();
const pro = access.subscriptions.some((plan) => plan.active && plan.productId === "shop.pro_monthly");
if (!pro) return Response.json({ error: "Subscription required" }, { status: 403 });
```

```typescript
// Apple's webhook route
export default async function (req: Request) {
  const { signedPayload } = await req.json();
  await base44.payments.iap.handleNotification({ signedPayload });
  return new Response(null, { status: 200 });
}
```

---

## Notes

- **Backend only.** `withIap()` requires a service-role client; it throws when the client lacks service role access.
- **Two protected entities required.** Define `ApplePurchaseGrant` and `ApplePurchaseEvent` from `APPLE_PURCHASE_SCHEMAS` before accepting any payment — both are service-role read/write only.
- **Idempotent delivery.** Calling `fulfillPurchase()` again for an already-recorded transaction returns the original acknowledgment rather than granting twice.
- **Sandbox and Production are independent.** Credits, unlocks, and subscriptions in one environment never affect the other.

---

## Type Definitions

```typescript
/** StoreKit product types that can be delivered as a one-time purchase. */
type AppleOneTimeProductType = "Consumable" | "Non-Consumable";

/** A server-defined product. Each unit of a consumable adds the specified number of credits. */
type AppleProduct =
  | { type: "Consumable"; credits: number }
  | { type: "Non-Consumable" }
  | { type: "Auto-Renewable Subscription" };

/** Server configuration for one branded app. Keep all credentials in backend secrets. */
interface IapConfig {
  /** The app's iOS bundle identifier. */
  bundleId: string;
  /** The app's numeric Apple ID. */
  appAppleId: number;
  /** Product IDs and grants, including products still owned by existing customers. */
  products: Readonly<Record<string, AppleProduct>>;
  /** Optional In-App Purchase key for live status and billing grace. Keep the signing key PEM on the server. */
  subscriptionKey?: { issuerId: string; keyId: string; signingKey: string };
}

/** An acknowledgment that the server recorded a purchase or a subscription enrollment. */
interface ApplePurchaseAcknowledgment {
  fulfilled: true;
  /** Finish this exact StoreKit transaction after delivery. */
  transactionId: string;
  environment: "Production" | "Sandbox";
}

/** A server-side entitlement decision. Active access ends at an Apple-signed timestamp in epoch milliseconds. */
type AppleSubscriptionAccess =
  | { active: true; status: "active" | "gracePeriod"; productId: string; accessUntil: number }
  | { active: false; status: "expired" | "revoked" | "billingRetry" | "inactive"; productId: string | null; accessUntil: null };

/** Current access for one app user in one Apple environment. */
interface AppleEntitlements {
  environment: "Production" | "Sandbox";
  /** Total purchased credits less refunded packs. Subtract app-managed spending separately. */
  credits: number;
  /** Product IDs of permanent unlocks the current user owns. */
  unlocks: string[];
  /** Access from signed periods or configured live lookups. Check both active and productId. */
  subscriptions: AppleSubscriptionAccess[];
}

/** Verifies StoreKit purchases and records delivery. Server only (base44.payments.iap). */
interface IapModule {
  getAccountToken(): Promise<string>;
  fulfillPurchase(input: { signedTransaction: string }): Promise<ApplePurchaseAcknowledgment>;
  getEntitlements(options?: { environment: "Production" | "Sandbox" }): Promise<AppleEntitlements>;
  handleNotification(input: { signedPayload: string }): Promise<void>;
}

/** Payments module with iOS in-app purchases enabled for the current request. */
type PaymentsWithIap = PaymentsModule & { iap: IapModule };

/**
 * Adds iOS in-app purchases to the request's payments module.
 * @throws {Error} When the client lacks service role access.
 * @throws {TypeError} When the app or products are invalid, or supplied credentials are incomplete.
 */
function withIap(base44: Base44Client, config: IapConfig): Base44Client & { payments: PaymentsWithIap };
```
