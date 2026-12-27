# Live Sessions Module

Live voice and video sessions between your app's users and an AI agent, via `base44.asServiceRole.liveSessions`.

> **Backend only.** This module is only available on a client in service role authentication mode — `base44.asServiceRole.liveSessions`. It cannot be used from the frontend client.

This module **replaces the [voice module](voice.md)**, which keeps working. The two modules create the same kind of session over the same mechanics — see [voice.md](voice.md) for how a session works, how to manage audio from a frontend client, how to configure the agent, and the limits that apply. **This module adds one capability voice doesn't have: starting a session with video**, so the agent can see the user's camera or screen.

## Contents
- [Overview](#overview)
- [What's different from `voice`](#whats-different-from-voice)
- [Sending video](#sending-video)
- [Methods](#methods)
- [Notes](#notes)
- [Type Definitions](#type-definitions)

---

## Overview

A live session is a live conversation between a user and a voice agent. The agent hears the current user, speaks back, and — when the session carries video — can see their camera or screen. You can give the agent access to your app's tools and data with an [MCP profile](https://docs.base44.com/developers/app-code/overview/project-structure#mcp-config).

The module provides two backend operations:
- `create()` — create a live session and configure the agent, with or without video.
- `end()` — end a live session.

As with `voice`, your backend only brokers the WebRTC SDP offer/answer handshake — audio (and video, when enabled) flows directly between the frontend client and the model and never passes through your backend.

## What's different from `voice`

| | `voice` (`createSession`/`endSession`) | `liveSessions` (`create`/`end`) |
|---|---|---|
| Method names | `createSession(options)`, `endSession(sessionId)` | `create(options)`, `end(sessionId)` |
| Video | Not supported | Supported via `options.video` |
| Everything else (audio, MCP tools, instructions, models, limits, errors) | Same | Same |

Both call the same backend and create the same kind of session — pick one module per call site, don't mix them for the same session.

## Sending video

To let the agent see, the frontend client adds a video track to the SDP offer, and your backend function passes `video: true` to `create()`. Your backend function makes this decision, not the frontend, because a video session is billed at the video rate for its *whole* length (including time the camera is off), and anyone can change the offer their own frontend client sends.

The offer and `options.video` must agree: an offer with a video track is rejected unless `video` is `true`, and an offer without one is rejected when `video` is `true`.

Add the video track **before** you create the offer, matching [voice's audio example](voice.md#managing-audio-from-a-frontend-client). The agent accepts [H.264](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats/Video_codecs#avc_h.264) video. You can add the track without opening the camera, then start and stop the camera during the session with [`replaceTrack()`](https://developer.mozilla.org/en-US/docs/Web/API/RTCRtpSender/replaceTrack):

```javascript
const pc = new RTCPeerConnection();
// ... add microphone track and data channel as in voice.md ...

// Before createOffer(): add a video track that sends nothing yet.
const video = pc.addTransceiver("video", { direction: "sendonly" });
const h264 = (RTCRtpSender.getCapabilities("video")?.codecs ?? []).filter(
  (codec) => codec.mimeType === "video/H264"
);
if (h264.length) video.setCodecPreferences(h264);

// ... createOffer(), setLocalDescription(), wait for ICE gathering, send to backend ...

// During the session: turn the camera on.
const camera = await navigator.mediaDevices.getUserMedia({ video: true });
await video.sender.replaceTrack(camera.getVideoTracks()[0]);

// Turn the camera off again (session is still billed at the video rate).
await video.sender.replaceTrack(null);
camera.getTracks().forEach((track) => track.stop());
```

## Methods

| Method | Signature | Description |
|--------|-----------|--------------|
| `create(options)` | `Promise<VoiceSession>` | Creates a live session and returns the SDP answer for the frontend client |
| `end(sessionId)` | `Promise<void>` | Ends a live session created by your app |

### `create(options)`

**Parameters** (`LiveSessionOptions`, same as `voice`'s `VoiceSessionOptions` plus `video`):

| Parameter | Type | Description | Required |
|-----------|------|-------------|----------|
| `sdp` | `string` | The frontend client's WebRTC SDP offer. A new offer is needed for every session. Limited to 20,000 characters. | Yes |
| `mcpProfileId` | `string` | ID of the app's MCP profile whose tools the agent can use. | Yes |
| `voiceInstructions` | `string` | How the voice model speaks with the current user (persona, tone, turn-taking). Limited to 16,384 tokens. | Yes |
| `agentInstructions` | `string` | How the agent model uses the app's tools to answer and act. Limited to 20,000 characters. | Yes |
| `voiceModel` | `string` | AI Gateway model ID for the model that talks with the current user. Defaults to Base44's default voice model. | No |
| `agentModel` | `string` | AI Gateway model ID for the model that uses the app's tools. Defaults to Base44's default agent model. | No |
| `voice` | `string` | Built-in voice to speak with. Fixed for the whole session. Defaults to the provider's default voice. | No |
| `initialMessages` | `VoiceSessionMessage[]` | Text conversation placed before the session starts, oldest first. Limited to 128 messages and 8,192 tokens in total. | No |
| `video` | `boolean` | Whether the session carries the current user's video (camera or screen), so the agent can see it. Must agree with whether the SDP offer has a video track. A video session is billed at the video rate for its whole length, including time the camera is off. Defaults to `false`. | No |

**Returns:** `Promise<VoiceSession>` (see [Type Definitions](#type-definitions), shared with `voice`). Each call uses credits from the workspace that owns the app. The session ends on its own when idle or at the 30-minute limit; call `end()` to end it sooner.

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
// Create an audio-only session (same shape as voice.createSession)
import { createClientFromRequest } from "npm:@base44/sdk";

const LIVE_PROFILE_ID = "6a1f0c2b9d8e7f6a5b4c3d2e";

export default async function (req) {
  const base44 = createClientFromRequest(req);
  const user = await base44.auth.me().catch(() => null);
  if (!user) return Response.json({ error: "Sign in required" }, { status: 401 });

  const { sdp } = await req.json();

  const session = await base44.asServiceRole.liveSessions.create({
    sdp,
    mcpProfileId: LIVE_PROFILE_ID,
    voiceInstructions: "You are the shop assistant. Speak briefly and let the person interrupt.",
    agentInstructions: "Use the app tools to look up orders. Report only what the tools return.",
  });

  return Response.json({ sessionId: session.sessionId, sdp: session.sdp });
}
```

```javascript
// Create a session with video
// The frontend client's offer must already have a video track (see "Sending video" above).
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

---

## Notes

- **Service role only, backend only.** `liveSessions` exists solely on `base44.asServiceRole.liveSessions`; there is no frontend-accessible `base44.liveSessions`. Call it from a Base44-hosted backend function.
- **Not a rename — a superset.** `voice` keeps working side by side with `liveSessions`. Pick `liveSessions` for new code, especially anything that might need video later; both create the same kind of session otherwise.
- **Guard who can start a session.** Anyone who can call your backend function can start one, and every session uses credits from the workspace that owns your app. Check who's calling with `base44.auth.me()` before you start a session.
- Audio (and video) never passes through your backend — only the SDP offer/answer handshake does.
- `environment` on the returned session tells you whether the agent is using the published (`'live'`) or draft (`'draft'`) MCP profile; see [voice.md's note on this field](voice.md#notes) for the caveat about the `'deployed'` value.
- For everything not specific to video — how a session works end-to-end, managing audio from a frontend client, configuring the agent, and limits — see [voice.md](voice.md); it applies unchanged to `liveSessions`.

---

## Type Definitions

```typescript
/** Options for create(). Same as voice's VoiceSessionOptions, plus video. */
interface LiveSessionOptions {
  /** The frontend client's WebRTC SDP offer. A new offer is needed for every session. Limited to 20,000 characters. */
  sdp: string;
  /** ID of the app's MCP profile whose tools the agent can use. */
  mcpProfileId: string;
  /** Voice model that talks with the current user, as an AI Gateway model ID. Defaults to Base44's default voice model. */
  voiceModel?: string;
  /** Agent model that uses the app's tools, as an AI Gateway model ID. Defaults to Base44's default agent model. */
  agentModel?: string;
  /** How the voice model speaks with the current user: persona, tone, turn-taking. Limited to 16,384 tokens. */
  voiceInstructions: string;
  /** How the agent model uses the app's tools to answer and act. Limited to 20,000 characters. */
  agentInstructions: string;
  /** Built-in voice to speak with. Fixed for the whole session. Defaults to the provider's default voice. */
  voice?: string;
  /** Text conversation placed before the session starts, oldest first. Limited to 128 messages and 8,192 tokens in total. */
  initialMessages?: VoiceSessionMessage[];
  /**
   * Whether the session carries the current user's video (camera or screen), so the agent can see it.
   * Must agree with whether the SDP offer has a video track. Billed at the video rate for the whole
   * session length, including time the camera is off.
   * @default false
   */
  video?: boolean;
}

/** A live session returned by create(). Shared with the voice module. */
interface VoiceSession {
  /** Unique session identifier issued to your app. Pass unchanged to end(). */
  sessionId: string;
  /** The SDP answer. Return it to the frontend client and apply with RTCPeerConnection.setRemoteDescription(). */
  sdp: string;
  /** ISO 8601 timestamp when the session ends at the latest. */
  expiresAt: string;
  /** Where the agent's tools come from: 'live' (published MCP profile) or 'draft' (app editor preview). */
  environment: "live" | "draft";
}

/** Live sessions module for managing live voice and video sessions. Service role only. */
interface LiveSessionsModule {
  create(options: LiveSessionOptions): Promise<VoiceSession>;
  end(sessionId: string): Promise<void>;
}
```
