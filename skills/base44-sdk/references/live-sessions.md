# Live sessions Module

Live voice and video sessions between your app's users and an AI agent, via `base44.asServiceRole.liveSessions`.

> **Backend only.** This module is only available on a client in service role authentication mode — `base44.asServiceRole.liveSessions`. It cannot be used from the frontend client.

This module replaces the [voice module](voice.md), which keeps working. The two modules create the same sessions, so this page covers only what's different — how a session works, how to manage audio from a frontend client, how to configure the agent, and the limits that apply are all the same and documented in [voice.md](voice.md). Only this module can start a session with video.

## Contents
- [Overview](#overview)
- [Sending video](#sending-video)
- [Authentication modes](#authentication-modes)
- [Methods](#methods)
- [Notes](#notes)
- [Type Definitions](#type-definitions)

---

## Overview

A live session is a live conversation between a user and a voice agent. The agent hears the current user, speaks back, and — when the session carries video — can see their camera or screen. You can give the agent access to your app's tools and data with an [MCP profile](https://docs.base44.com/developers/app-code/overview/project-structure#mcp-config).

The live sessions module provides two backend operations:
- `create()` — create a live session and configure a voice agent, with or without video.
- `end()` — end a live session.

For session mechanics (the SDP offer/answer handshake, managing audio from a frontend client, configuring the voice agent, and limits), see [voice.md](voice.md) — they're identical for this module.

## Sending video

To let the voice agent see, the frontend client adds a video track to the SDP offer, and your backend function passes `video: true` to `create()`. Your backend function makes the decision, because a video session costs more than an audio session and anyone can change the offer their own frontend client sends.

In the frontend client, add the video track before you create the offer. The voice agent accepts [H.264](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats/Video_codecs#avc_h.264) video. You can add the track without opening the camera, then start and stop the camera during the session with [`replaceTrack()`](https://developer.mozilla.org/en-US/docs/Web/API/RTCRtpSender/replaceTrack).

The offer and the `video` option must agree: an offer with a video track is rejected unless `video` is `true`, and an offer without one is rejected when `video` is `true` (`video_offer_mismatch`). A video session is billed at the video rate for its whole length, including the time the camera is off.

```javascript
// Before createOffer(): add a video track that sends nothing yet.
const video = pc.addTransceiver("video", { direction: "sendonly" });
const h264 = (RTCRtpSender.getCapabilities("video")?.codecs ?? []).filter(
  (codec) => codec.mimeType === "video/H264"
);
if (h264.length) video.setCodecPreferences(h264);

// During the session: turn the camera on.
const camera = await navigator.mediaDevices.getUserMedia({ video: true });
await video.sender.replaceTrack(camera.getVideoTracks()[0]);

// Turn the camera off again.
await video.sender.replaceTrack(null);
camera.getTracks().forEach((track) => track.stop());
```

## Authentication modes

This module is only available on a client in service role authentication mode (`base44.asServiceRole.liveSessions`).

Anyone who can call your backend function can start a session, and every session uses credits from the workspace that owns your app. Check who's calling with [`base44.auth.me()`](auth.md#me) before you create a session.

## Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `create(options)` | `Promise<VoiceSession>` | Creates a live session and returns the SDP answer for the frontend client |
| `end(sessionId)` | `Promise<void>` | Ends a live session created by your app |

### `create(options)`

**Parameters** (`LiveSessionOptions`, which extends `VoiceSessionOptions` — see [voice.md](voice.md#createsessionoptions) for the shared fields):

| Parameter | Type | Description | Required |
|-----------|------|-------------|----------|
| `sdp` | `string` | The frontend client's WebRTC SDP offer. A new offer is needed for every session. Limited to 20,000 characters. | Yes |
| `mcpProfileId` | `string` | ID of the app's MCP profile whose tools the voice agent can use. | Yes |
| `voiceInstructions` | `string` | How the voice model speaks with the current user (persona, tone, turn-taking). Limited to 16,384 tokens. | Yes |
| `agentInstructions` | `string` | How the agent model uses the app's tools to answer and act. Limited to 20,000 characters. | Yes |
| `voiceModel` | `string` | AI Gateway model ID for the model that talks with the current user. Defaults to Base44's default voice model. | No |
| `agentModel` | `string` | AI Gateway model ID for the model that uses the app's tools (e.g. `'gpt_6_luna'`). Defaults to Base44's default agent model. | No |
| `voice` | `string` | Built-in voice to speak with (e.g. `'cedar'`). Fixed for the whole session. Defaults to the provider's default voice. | No |
| `initialMessages` | `VoiceSessionMessage[]` | Text conversation placed before the session starts, oldest first. Limited to 128 messages and 8,192 tokens in total. | No |
| `video` | `boolean` | Whether the session carries the current user's video (camera or screen) so the agent can see it. Must agree with whether the SDP offer has a video track. Billed at the video rate for the whole session. Defaults to `false`. | No |

There's no app ID parameter — the service-role client already identifies the app, so the route isn't app-scoped.

**Returns:** `Promise<VoiceSession>` (see [Type Definitions](#type-definitions)). Each call uses credits from the workspace that owns the app. The session ends on its own when idle or at the 30-minute limit; call `end()` to end it sooner.

**Throws:** a `Base44Error` with one of these `code` values:
- `insufficient_credits` — the workspace is out of credits.
- `authentication_required` — the app requires a current user, and the request had none.
- `test_data_requires_user` — the session uses test data, which requires a current user, and the request had none.
- `billing_user_unavailable` — Base44 couldn't find the account to bill for the session.
- `unsupported_voice_model` — the voice model isn't supported.
- `unsupported_agent_model` — the agent model isn't supported.
- `model_disabled_by_workspace` — a workspace admin disabled the model you requested.
- `model_policy_unavailable` — Base44 couldn't check the workspace's model policy; try again.
- `video_offer_mismatch` — the SDP offer has a video track and `video` isn't `true`, or `video` is `true` and the offer has no video track.
- `voice_settings_rejected` — the voice provider rejected the configuration (e.g. instructions too long).
- `invalid_request` — a value in `options` is invalid.
- `rate_limited` — more than 60 sessions were created in the last minute.
- `voice_capacity_exceeded` — voice capacity is temporarily unavailable.
- `voice_connection_failed` — Base44 couldn't reach the voice provider, or the provider rejected the request.

**Example:**

```javascript
// Create a session
import { createClientFromRequest } from "npm:@base44/sdk";

const LIVE_PROFILE_ID = "6a1f0c2b9d8e7f6a5b4c3d2e";

export default async function (req) {
  const base44 = createClientFromRequest(req);
  // Check who's calling, because every session uses your workspace's credits.
  const user = await base44.auth.me().catch(() => null);
  if (!user) return Response.json({ error: "Sign in required" }, { status: 401 });

  // Only the SDP offer comes from the frontend client.
  const { sdp } = await req.json();

  const session = await base44.asServiceRole.liveSessions.create({
    sdp,
    mcpProfileId: LIVE_PROFILE_ID,
    voiceInstructions: "You are the shop assistant. Speak briefly and let the person interrupt.",
    agentInstructions: "Use the app tools to look up orders. Report only what the tools return.",
  });

  // The frontend client sends sessionId to a second function, which calls end().
  return Response.json({ sessionId: session.sessionId, sdp: session.sdp });
}
```

```javascript
// Create a session with video
// Uses base44, sdp, and LIVE_PROFILE_ID from the previous example.
// The frontend client's offer must have a video track (see "Sending video" above).
const session = await base44.asServiceRole.liveSessions.create({
  sdp,
  mcpProfileId: LIVE_PROFILE_ID,
  voiceInstructions:
    "You are the shop assistant. You can see the camera when the person turns it on. Say what you see before you act on it.",
  agentInstructions: "Use the app tools to open a return case. Record what was seen on camera.",
  video: true,
});

// Later, from a request that has the session ID:
await base44.asServiceRole.liveSessions.end(session.sessionId);
```

### `end(sessionId)`

**Parameters:**

| Parameter | Type | Description | Required |
|-----------|------|-------------|----------|
| `sessionId` | `string` | The `sessionId` returned by `create()`. | Yes |

**Returns:** `Promise<void>` that resolves when Base44 accepts the request; the session closes in the background. Ending a session that already ended succeeds, so it's safe to call more than once.

**Throws:** a `Base44Error` with one of these `code` values:
- `voice_session_not_found` — the session ID wasn't issued to your app.
- `voice_connection_failed` — Base44 couldn't reach the service that closes sessions. Retrying is safe, and the session also ends on its own at the idle or 30-minute limit.

The SDK also validates `sessionId` locally before making the request: a missing or non-string value throws a plain `Error("Session ID is required and must be a string")`, not a `Base44Error`.

**Example:**

```javascript
// End a session
import { createClientFromRequest } from "npm:@base44/sdk";

export default async function (req) {
  const base44 = createClientFromRequest(req);
  const user = await base44.auth.me().catch(() => null);
  if (!user) return Response.json({ error: "Sign in required" }, { status: 401 });

  const { sessionId } = await req.json();
  await base44.asServiceRole.liveSessions.end(sessionId);

  return new Response(null, { status: 204 });
}
```

---

## Notes

- **Service role only, backend only.** `liveSessions` exists solely on `base44.asServiceRole.liveSessions`; there is no frontend-accessible `base44.liveSessions`. Call it from a Base44-hosted backend function.
- **Supersedes `voice`.** `voice.createSession()`/`voice.endSession()` keep working and create the same sessions, but `voice` can't start a session with video — use `liveSessions.create({ ..., video: true })` for that. New code should prefer `liveSessions`.
- **Guard who can start a session.** Anyone who can call your backend function can start one, and every session uses credits from the workspace that owns your app. Check who's calling with `base44.auth.me()` before you start a session, and return a 401 error if there's no current user, unless your app allows anonymous access.
- Audio (and video, when enabled) never passes through your backend — only the SDP offer/answer handshake does. The frontend client and the voice model exchange media directly over WebRTC after your backend returns the SDP answer.
- `environment` on the returned session tells you whether the voice agent is using the published (`'live'`) or draft (`'draft'`) MCP profile. See [voice.md](voice.md#notes) for the full explanation.
- This module intentionally documents no fixed list of voice/model names or prices — Base44 validates those server-side so a backend rule change doesn't require an SDK release.

---

## Type Definitions

```typescript
/** Options for create(), extends VoiceSessionOptions (see voice.md). */
interface LiveSessionOptions extends VoiceSessionOptions {
  /**
   * Whether the session carries the current user's video (camera or screen) so the voice agent can see it.
   * Must agree with whether the frontend client's SDP offer has a video track.
   * A video session is billed at the video rate for its whole length, including the time the camera is off.
   * @default false
   */
  video?: boolean;
}

/** Live sessions module for managing live voice and video sessions (service role only). */
interface LiveSessionsModule {
  /** Creates a live session and returns the SDP answer for the frontend client. */
  create(options: LiveSessionOptions): Promise<VoiceSession>;

  /** Ends a live session created by your app. Safe to call more than once. */
  end(sessionId: string): Promise<void>;
}
```

See [voice.md](voice.md#type-definitions) for `VoiceSessionOptions`, `VoiceSessionMessage`, and `VoiceSession`.
