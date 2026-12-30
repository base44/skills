# Live Sessions Module

Live voice and video sessions between your app's users and an AI agent, via `base44.asServiceRole.liveSessions`.

> **Backend only, beta.** This module is only available on a client in service role authentication mode — `base44.asServiceRole.liveSessions`. It cannot be used from the frontend client. The module is in beta and may change.

> **Replaces `asServiceRole.voice`.** The voice module is deprecated and keeps working. Both create the same sessions; only `liveSessions` can start a session with video. Use `liveSessions` in new code. `voice.createSession()` becomes `liveSessions.create()` with the same options, and `voice.endSession()` becomes `liveSessions.end()`. See [voice.md](voice.md).

## Contents
- [Overview](#overview)
- [How a live session works](#how-a-live-session-works)
- [Managing audio from a frontend client](#managing-audio-from-a-frontend-client)
- [Sending video](#sending-video)
- [Configure a voice agent](#configure-a-voice-agent)
- [Limits](#limits)
- [Methods](#methods)
- [Notes](#notes)
- [Type Definitions](#type-definitions)

---

## Overview

A live session is a live conversation between a user and a voice agent. The agent hears the current user, speaks back, and can see their camera or screen when the session carries video. You can give a voice agent access to your app's tools and data with an [MCP profile](https://docs.base44.com/developers/app-code/overview/project-structure#mcp-config), a named list of the tools the voice agent can use.

The live sessions module provides two backend operations:
- `create()` — create a live session and configure a voice agent, with or without video.
- `end()` — end a live session.

The frontend client and the voice agent connect using the Session Description Protocol (SDP), text that describes the media connection. You manage the audio and video streams between them with [WebRTC](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API), a browser API used to stream and capture realtime media. Your backend only brokers the SDP offer/answer handshake — audio and video flow directly between the frontend client and the voice model and never pass through your backend.

If the current request has no authenticated user, the app's tools run as a guest, which only works in apps that allow anonymous access.

## How a live session works

```mermaid
sequenceDiagram
    participant B as Frontend client
    participant F as Your backend function
    participant V as Base44

    B->>F: 1. Create and send the offer
    F->>V: 2. Create a session
    V-->>F: 3. Session ID and answer
    F-->>B: 4. Return the answer
    B->>B: 5. Save the answer
    B->>F: 6. Leave the session
    F->>V: 7. End the session
```

1. In the frontend client, [set up a connection](#managing-audio-from-a-frontend-client). Call `createOffer()` to generate an offer, `setLocalDescription()` to save the offer on the connection, and `base44.functions.invoke()` to send the offer to your backend function.
2. In your backend function, call `create()` with the SDP offer, the voice agent configuration, and the MCP profile ID.
3. Base44 returns the session ID, an SDP answer, and the time the session expires.
4. Your backend function returns the SDP answer and the session ID to the frontend client, which reads them from the `data` property of the `invoke()` response.
5. In the frontend client, call `setRemoteDescription()` to save the SDP answer on the connection. Media then flows directly between the frontend client and the voice model.
6. When the current user leaves the session, the frontend client calls `base44.functions.invoke()` to send the session ID to a second backend function.
7. That backend function calls `end()` to end the session.

## Managing audio from a frontend client

Use the [WebRTC API](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API) to establish and maintain the connection with the voice agent. Over this connection, the frontend client streams audio in both directions and receives events such as captions and errors. Handle the following:

- **Capturing audio:** accessing the microphone requires the current user's permission. Ask for it with `getUserMedia()`, handle a declined request, and add the recorded audio track to the connection with `addTrack()` **before** you create the offer, or the offer has no audio.
- **Receiving events:** captions and errors arrive on a data channel, a connection for text messages that runs next to the audio. Open one with `createDataChannel()` before you create the offer, and listen for its `message` events.
- **Finding network routes:** after you save the offer with `setLocalDescription()`, the browser finds the network paths it can be reached on — Interactive Connectivity Establishment (ICE) gathering. Wait until `iceGatheringState` is `complete`, then send `localDescription.sdp` (the offer with those routes added). Base44 exchanges exactly one offer and one answer, so the offer must already include the routes.
- **Playing audio:** listen for the connection's `track` event before you save the answer, and set an audio element's `srcObject` to the stream.
- **Monitoring the connection:** listen for `connectionstatechange` to detect a failed connection, so you can tell the current user and end the session.
- **Closing a session:** stop the microphone's tracks with `stop()` and close the connection with `close()`.

```javascript
const pc = new RTCPeerConnection();

// Add the microphone and a data channel before you create the offer.
const mic = await navigator.mediaDevices.getUserMedia({ audio: true });
pc.addTrack(mic.getAudioTracks()[0], mic);
const events = pc.createDataChannel("oai-events");
events.onmessage = (event) => console.log(event.data);

// Create the offer, save it, and wait for the network routes.
await pc.setLocalDescription(await pc.createOffer());
await new Promise((resolve) => {
  if (pc.iceGatheringState === "complete") return resolve();
  pc.onicegatheringstatechange = () => {
    if (pc.iceGatheringState === "complete") resolve();
  };
});

// Play the voice agent's audio when it arrives.
const audio = new Audio();
audio.autoplay = true;
pc.ontrack = (event) => {
  audio.srcObject = event.streams[0];
};

// Send the offer to your backend function, then save the answer it returns.
const { data } = await base44.functions.invoke("startLiveSession", {
  sdp: pc.localDescription.sdp,
});
try {
  await pc.setRemoteDescription({ type: "answer", sdp: data.sdp });
} catch (error) {
  await leave();
  throw error;
}

// When the current user leaves, release the microphone and end the session.
async function leave() {
  mic.getTracks().forEach((track) => track.stop());
  pc.close();
  await base44.functions.invoke("endLiveSession", { sessionId: data.sessionId });
}
```

## Sending video

To let the voice agent see, the frontend client adds a video track to the SDP offer, and your backend function passes `video: true` to `create()`. Your backend function makes the decision, because a video session costs more than an audio session and anyone can change the offer their own frontend client sends. The offer and `video` must agree, or `create()` rejects with `video_offer_mismatch`.

In the frontend client, add the video track **before** you create the offer. The voice agent accepts H.264 video. You can add the track without opening the camera, then start and stop the camera during the session with `replaceTrack()`.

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

A video session is billed at the video rate for its whole length, including the time the camera is off.

## Configure a voice agent

Configure the voice agent in your backend function, in the options passed to `create()`:

- **Instructions:** `voiceInstructions` sets how the voice model speaks with the current user (persona, tone). `agentInstructions` sets how the agent model uses your app's tools to answer and act.
- **Models and voice:** `voiceModel`, `agentModel`, and `voice` choose the models and the built-in voice. They default to Base44's defaults.
- **Starting context:** `initialMessages` adds a text conversation before the session starts.
- **Tools:** `mcpProfileId` sets which tools the voice agent can use.
- **Video:** `video: true` lets the voice agent see the current user's camera or screen. See [Sending video](#sending-video).

To expose tools to a voice agent, add an [MCP profile](https://docs.base44.com/developers/app-code/overview/project-structure#mcp-config) to your app's `base44/mcp/config.json`. List the entities, agents, and custom tools the voice agent can use, then pass the profile's `id` as `mcpProfileId`. If no profile has that ID, the session starts without tools — Base44 doesn't return an error, so check the ID carefully.

## Limits

| Limit | Description |
|-------|-------------|
| Session length | A session can last up to 30 minutes. |
| Idle time | A session ends after 2 minutes if nobody speaks. |
| New sessions | You can create up to 60 sessions per minute. |
| Credits | A session ends if the workspace runs out of credits. |
| `sdp` | Limited to 20,000 characters. |
| `voiceInstructions` | Limited to 16,384 tokens. |
| `agentInstructions` | Limited to 20,000 characters. |
| `initialMessages` | Limited to 128 messages and 8,192 tokens in total. |

## Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `create(options)` | `Promise<VoiceSession>` | Creates a live session and returns the SDP answer for the frontend client |
| `end(sessionId)` | `Promise<void>` | Ends a live session created by your app |

### `create(options)`

**Parameters** (`LiveSessionOptions`, which extends `VoiceSessionOptions`):

| Parameter | Type | Description | Required |
|-----------|------|-------------|----------|
| `sdp` | `string` | The frontend client's WebRTC SDP offer. A new offer is needed for every session. Limited to 20,000 characters. | Yes |
| `mcpProfileId` | `string` | ID of the app's MCP profile whose tools the voice agent can use. | Yes |
| `voiceInstructions` | `string` | How the voice model speaks with the current user (persona, tone, turn-taking). Limited to 16,384 tokens. | Yes |
| `agentInstructions` | `string` | How the agent model uses the app's tools to answer and act. Limited to 20,000 characters. | Yes |
| `voiceModel` | `string` | AI Gateway model ID for the model that talks with the current user. Defaults to Base44's default voice model. | No |
| `agentModel` | `string` | AI Gateway model ID for the model that uses the app's tools (e.g. `'gpt_6_luna'`). Defaults to Base44's default agent model. | No |
| `voice` | `string` | Built-in voice to speak with (e.g. `'cedar'`). Fixed for the whole session. Defaults to the provider's default voice. | No |
| `initialMessages` | `VoiceSessionMessage[]` | Text conversation placed before the session starts, oldest first — gives the voice agent context, or continues a conversation started in text. Each message has `role` (`'developer'` \| `'user'` \| `'assistant'`) and `text`. Limited to 128 messages and 8,192 tokens in total. | No |
| `video` | `boolean` | Whether the session carries the current user's video (camera or screen). Set `true` only when the SDP offer has a video track. Billed at the video rate for the whole session. Defaults to `false`. | No |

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
// Choose models, voice, and context
// Uses base44, sdp, and LIVE_PROFILE_ID from the previous example.
const session = await base44.asServiceRole.liveSessions.create({
  sdp,
  mcpProfileId: LIVE_PROFILE_ID,
  voiceModel: "gpt_live_1",
  agentModel: "gpt_6_luna",
  voiceInstructions: "You are the shop assistant.",
  agentInstructions: "Use the app tools to look up orders.",
  voice: "cedar",
  initialMessages: [
    { role: "developer", text: "The person is viewing order 1042 on the checkout page." },
  ],
});
```

```javascript
// Create a session with video
// The frontend client's offer must have a video track.
const session = await base44.asServiceRole.liveSessions.create({
  sdp,
  mcpProfileId: LIVE_PROFILE_ID,
  voiceInstructions:
    "You are the shop assistant. You can see the camera when the person turns it on. Say what you see before you act on it.",
  agentInstructions: "Use the app tools to open a return case. Record what was seen on camera.",
  video: true,
});

// Later, from a request that has the session ID:
await base44.asServiceRole.liveSessions.end(sessionId);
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
- **Beta.** The shape of this module may change.
- **Guard who can start a session.** Anyone who can call your backend function can start one, and every session uses credits from the workspace that owns your app. Check who's calling with `base44.auth.me()` before you start a session, and return a 401 error if there's no current user, unless your app allows anonymous sessions.
- Audio and video never pass through your backend — only the SDP offer/answer handshake does. The frontend client and the voice model exchange media directly over WebRTC after your backend returns the SDP answer.
- `environment` on the returned session tells you where the voice agent's tools come from: the published MCP profile (`'live'`), the current draft (`'draft'`), or a non-production environment's profile (`'deployed'`). `'draft'` is served when the app's owner or an editor starts the session from the app editor preview, so sessions work before the app is published. `'deployed'` is served when the backend function that starts the session runs in a non-production environment.
- This module intentionally documents no fixed list of voice/model names or prices — Base44 validates those server-side so a backend rule change doesn't require an SDK release. Session length, idle timeout, and rate limit values are stated above because the SDK's JSDoc now mirrors the backend's rules; re-check [the live sessions reference](https://docs.base44.com/developers/references/sdk/docs/interfaces/live-sessions) if a call rejects with a limit-related error.

---

## Type Definitions

```typescript
/** A text message placed in the conversation before the session starts. */
interface VoiceSessionMessage {
  /**
   * Who wrote the message:
   * - 'developer': Context for the voice agent, such as what the current user is looking at.
   * - 'user': An earlier turn by the current user.
   * - 'assistant': An earlier turn by the voice agent.
   */
  role: string;
  /** The message text. */
  text: string;
}

/** Options shared with the deprecated voice module's createSession(). */
interface VoiceSessionOptions {
  /** The frontend client's WebRTC SDP offer. A new offer is needed for every session. Limited to 20,000 characters. */
  sdp: string;
  /** ID of the app's MCP profile whose tools the voice agent can use. */
  mcpProfileId: string;
  /** Voice model that talks with the current user, as an AI Gateway model ID. Defaults to Base44's default voice model. */
  voiceModel?: string;
  /** Agent model that uses the app's tools, as an AI Gateway model ID, e.g. 'gpt_6_luna'. Defaults to Base44's default agent model. */
  agentModel?: string;
  /** How the voice model speaks with the current user: persona, tone, turn-taking. Limited to 16,384 tokens. */
  voiceInstructions: string;
  /** How the agent model uses the app's tools to answer and act. Limited to 20,000 characters. */
  agentInstructions: string;
  /** Built-in voice to speak with, e.g. 'cedar'. Fixed for the whole session. Defaults to the provider's default voice. */
  voice?: string;
  /** Text conversation placed before the session starts, oldest first. Limited to 128 messages and 8,192 tokens in total. */
  initialMessages?: VoiceSessionMessage[];
}

/** A live session returned by create(). */
interface VoiceSession {
  /** Unique session identifier issued to your app. Pass unchanged to end(). */
  sessionId: string;
  /** The SDP answer. Return it to the frontend client and apply with RTCPeerConnection.setRemoteDescription(). */
  sdp: string;
  /** ISO 8601 timestamp when the session ends at the latest. */
  expiresAt: string;
  /**
   * Where the voice agent's tools come from:
   * - 'live': the published MCP profile.
   * - 'draft': the current draft of the MCP profile (app editor preview).
   * - 'deployed': the MCP profile of a non-production environment.
   */
  environment: "live" | "draft" | "deployed";
}

/** Options for create(). */
interface LiveSessionOptions extends VoiceSessionOptions {
  /** Whether the session carries the current user's video. Set true only when the SDP offer has a video track. Defaults to false. */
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
