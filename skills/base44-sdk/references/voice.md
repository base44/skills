# Voice Module (deprecated)

Live voice sessions via `base44.asServiceRole.voice`.

> **Deprecated.** Use the live sessions module, `base44.asServiceRole.liveSessions`, in new code. See [live-sessions.md](live-sessions.md). It creates the same sessions under a name that isn't limited to voice, and it can also start a session with video. The voice module keeps working.

## Migrating to `liveSessions`

The two modules take the same options and return the same session, so the move is a rename:

| Voice module (deprecated) | Live sessions module |
|---------------------------|----------------------|
| `base44.asServiceRole.voice.createSession(options)` | `base44.asServiceRole.liveSessions.create(options)` |
| `base44.asServiceRole.voice.endSession(sessionId)` | `base44.asServiceRole.liveSessions.end(sessionId)` |

```javascript
// Before
const session = await base44.asServiceRole.voice.createSession({ sdp, mcpProfileId, voiceInstructions, agentInstructions });
await base44.asServiceRole.voice.endSession(session.sessionId);

// After
const session = await base44.asServiceRole.liveSessions.create({ sdp, mcpProfileId, voiceInstructions, agentInstructions });
await base44.asServiceRole.liveSessions.end(session.sessionId);
```

The frontend client doesn't change. To add video, add a video track to the SDP offer and pass `video: true` to `create()`. See [Sending video](live-sessions.md#sending-video).

## Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `createSession(options)` | `Promise<VoiceSession>` | Deprecated. Same as `liveSessions.create()` without the `video` option |
| `endSession(sessionId)` | `Promise<void>` | Deprecated. Same as `liveSessions.end()` |

Options, return values, errors, limits, and the frontend setup are the same as in [live-sessions.md](live-sessions.md).

## Type Definitions

```typescript
/** Deprecated: use LiveSessionsModule (base44.asServiceRole.liveSessions). */
interface VoiceModule {
  /** @deprecated Use liveSessions.create(). */
  createSession(options: VoiceSessionOptions): Promise<VoiceSession>;

  /** @deprecated Use liveSessions.end(). */
  endSession(sessionId: string): Promise<void>;
}
```

`VoiceSessionOptions` and `VoiceSession` are defined in [live-sessions.md](live-sessions.md#type-definitions).
