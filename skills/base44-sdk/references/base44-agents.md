# Agents Module

AI agent conversations and messages via `base44.agents`.

> **Note:** `base44.agents` methods work in the context of the authenticated user (or anonymously, where the app allows it). For backend code that needs elevated permissions, use `base44.asServiceRole.agents` — same methods, invoked with the service role.

> **This module is for in-app agents** — **managed and conversational**: app users talk to the agent and the platform runs the loop. For **non-conversational task work where your code owns the loop** (triggered by an entity event, schedule, or webhook — not a chat), build a **code agent** on the AI gateway instead. See [ai-gateway.md](ai-gateway.md).

> **`sendAgentMessage()` and `sendSystemMessage()` are a developer preview (alpha)** and may change. Both require service role authentication (`base44.asServiceRole.agents`) — call them from a backend function. They only work with agents that accept messages from the app.

## Contents
- [Concepts](#concepts)
- [Methods](#methods)
- [Examples](#examples) (Create, Get Conversations, List, Subscribe, Send Message, WhatsApp, Telegram, Send Agent Message, Send System Message)
- [Message Structure](#message-structure)
- [Conversation Structure](#conversation-structure)
- [Common Patterns](#common-patterns)

## Concepts

- **Conversation**: A dialogue between user and an AI agent. Has unique ID, agent name, user reference, and metadata.
- **Message**: Single message in a conversation. Has role (`user`, `assistant`, `system`), content, timestamps, and optional metadata.

## Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `createConversation(params)` | `Promise<Conversation>` | Create a new conversation with an agent |
| `getConversations()` | `Promise<Conversation[]>` | Get all user's conversations |
| `getConversation(id)` | `Promise<Conversation \| undefined>` | Get conversation with its most recent messages (includes full tool call results) |
| `listConversations(filterParams)` | `Promise<Conversation[]>` | Filter/sort/paginate conversations |
| `subscribeToConversation(id, onUpdate?)` | `() => void` | Realtime updates via WebSocket; tool call data truncated (returns unsubscribe function) |
| `addMessage(conversation, message)` | `Promise<Message>` | Send a message |
| `getWhatsAppConnectURL(agentName)` | `string` | Get WhatsApp connection URL for agent |
| `getTelegramConnectURL(agentName)` | `string` | Get Telegram connection URL for agent |
| `sendAgentMessage(to, params)` | `Promise<AgentAppMessageResult>` | Write a message as the agent, with no AI model run (service role only, alpha) |
| `sendSystemMessage(to, params)` | `Promise<AgentAppMessageResult>` | Give the agent an instruction and send its reply to the user (service role only, alpha) |

## Examples

### Create Conversation

```javascript
const conversation = await base44.agents.createConversation({
  agent_name: "support-agent",
  metadata: {
    order_id: "ORD-123",
    category: "billing"
  }
});

console.log(conversation.id);
```

### Get All Conversations

```javascript
const conversations = await base44.agents.getConversations();

conversations.forEach(conv => {
  console.log(conv.id, conv.agent_name, conv.created_date);
});
```

### Get Single Conversation (with messages)

Returns the conversation with its messages, including full tool call results (unlike the realtime subscription, which truncates tool call data). For a long conversation, `messages` holds only the most recent messages, up to a size limit, plus the first user message. Older messages stay stored but aren't returned. The response's `summary.message_count` still counts every stored message, so don't use `messages.length` as the conversation's length.

```javascript
const conversation = await base44.agents.getConversation("conv-id-123");

console.log(conversation.messages);
```

### List with Filters

```javascript
// Using filterParams object with q, sort, limit, skip, fields
const recent = await base44.agents.listConversations({
  q: { agent_name: "support-agent" },
  sort: "-created_date",
  limit: 10,
  skip: 0
});

// Filter by metadata
const highPriority = await base44.agents.listConversations({
  q: {
    agent_name: "support-agent",
    "metadata.priority": "high"
  },
  sort: "-updated_date",
  limit: 20
});
```

### Subscribe to Updates (Realtime)

When receiving messages through this subscription, tool call data is truncated for efficiency (`arguments_string` limited to 500 characters, `results` to 50). Use `getConversation()` after the message completes to retrieve full tool call data. In a long conversation, `getConversation()` returns only the most recent messages, so older messages and their tool call data aren't returned.

```javascript
const unsubscribe = base44.agents.subscribeToConversation(
  "conv-id-123",
  (updatedConversation) => {
    // Called when new messages arrive
    console.log("New messages:", updatedConversation.messages);
  }
);

// Later: unsubscribe
unsubscribe();
```

### Send a Message

```javascript
const conversation = await base44.agents.getConversation("conv-id-123");

await base44.agents.addMessage(conversation, {
  role: "user",
  content: "What's the weather like today?"
});
```

### Get WhatsApp Connection URL

```javascript
const whatsappUrl = base44.agents.getWhatsAppConnectURL("support-agent");
// Returns URL for users to connect with agent via WhatsApp
console.log(whatsappUrl);
```

### Get Telegram Connection URL

```javascript
const telegramUrl = base44.agents.getTelegramConnectURL("support-agent");
// When the user opens this URL, Telegram redirects them to the agent's bot
// with an activation code that securely links their account
console.log(telegramUrl);
```

### Send Agent Message (backend, alpha)

Writes the text as the agent's next message, exactly as given — no AI model runs and no credits are spent. Requires service role authentication; call it from a backend function. Pass the agent and user to write in the conversation they used most recently with that agent in the app (a user with none gets a new one), or pass a conversation ID to write in a specific one. The message also goes to the WhatsApp or Telegram chat the user linked to the agent, unless you set `channel` to restrict delivery to one place.

```javascript
// Tell a user their order shipped
const { message, deliveries } = await base44.asServiceRole.agents.sendAgentMessage(
  { agentName: "support-agent", userId: order.created_by_id },
  {
    content: "Your order shipped today. It should arrive by Thursday.",
    idempotencyKey: `order-shipped-${order.id}`
  }
);
console.log(message.id, deliveries);

// Send only to the user's WhatsApp chat — falls back to the app's chat if WhatsApp can't take it
await base44.asServiceRole.agents.sendAgentMessage(
  { agentName: "support-agent", userId: order.created_by_id, channel: "whatsapp" },
  { content: "Your courier arrives in 10 minutes." }
);

// Write in a specific conversation instead of resolving it from a user
await base44.asServiceRole.agents.sendAgentMessage(conversationId, {
  content: "A teammate is looking into this and will reply here."
});
```

`idempotencyKey` (1-128 characters) makes a repeat call with the same key and content return the first result within 24 hours, instead of sending the message again.

### Send System Message (backend, alpha)

Gives the agent an instruction and runs one turn in the user's conversation; the agent's reply becomes the next message and the user never sees the instruction. Pass the agent and user to run it in the WhatsApp or Telegram chat they linked (falling back to their most recent in-app conversation, or a new one, if they linked neither), or pass a conversation ID directly. Unlike a normal turn, the agent can only read data during this call — it can't write data or call the app's backend functions. Spends the workspace's credits like any agent turn.

```javascript
// Have the agent tell a user about a sale in its own words
const { message } = await base44.asServiceRole.agents.sendSystemMessage(
  { agentName: "support-agent", userId: user.id },
  {
    content: "Our winter sale starts today with 20% off boots. Tell the user, and mention anything from their past orders that is on sale.",
    idempotencyKey: `winter-sale-${user.id}`
  }
);
console.log(message.content);
```

## Message Structure

```javascript
{
  role: "user" | "assistant" | "system",
  content: "Message text or structured object",
  created_date: "2024-01-15T10:30:00Z",
  updated_date: "2024-01-15T10:30:00Z",
  
  // Optional fields
  reasoning: {
    start_date: "2024-01-15T10:29:58Z",
    end_date: "2024-01-15T10:30:00Z",
    content: "Agent's reasoning process"
  },
  tool_calls: [{
    id: "call_abc123",
    name: "search",
    arguments_string: '{"query":"weather"}',  // JSON string, not an object
    results: "...",                            // string, singular field name is plural
    status: "success"                          // or: running | error | stopped | waiting_for_user_input
  }],
  file_urls: ["https://..."],
  usage: {
    prompt_tokens: 150,
    completion_tokens: 50
  },
  metadata: { ... },
  custom_context: [{ message: "...", data: { ... }, type: "..." }],  // array, not a bare object
  additional_message_params: { ... }
}
```

## Conversation Structure

```javascript
{
  id: "conv-id-123",
  app_id: "app-id",
  agent_name: "support-agent",
  created_by_id: "user-id",
  created_date: "2024-01-15T10:00:00Z",
  updated_date: "2024-01-15T10:30:00Z",
  messages: [ ... ],
  metadata: { ... }
}
```

## Common Patterns

### Chat Interface

```javascript
// Load conversation
const conv = await base44.agents.getConversation(conversationId);
setMessages(conv.messages);

// Subscribe to updates
const unsubscribe = base44.agents.subscribeToConversation(conversationId, (updated) => {
  setMessages(updated.messages);
});

// Send message
async function sendMessage(text) {
  await base44.agents.addMessage(conv, { role: "user", content: text });
}

// Cleanup on unmount
return () => unsubscribe();
```

## Type Definitions

### AgentNameRegistry and AgentName

**How to get typed agent names:** The Base44 CLI can generate an augmentation of `AgentNameRegistry` from your project. For how to run it, use the **base44-cli** skill.

```typescript
/**
 * Registry of agent names.
 * Augment this interface to enable autocomplete for agent names.
 * Typically populated by the Base44 CLI type generator.
 */
interface AgentNameRegistry {}

/**
 * Agent name type - uses registry keys if augmented, otherwise string.
 */
type AgentName = keyof AgentNameRegistry extends never ? string : keyof AgentNameRegistry;
```

### AgentConversation

```typescript
/** An agent conversation containing messages exchanged with an AI agent. */
interface AgentConversation {
  /** Unique identifier for the conversation. */
  id: string;
  /** Application ID. */
  app_id: string;
  /** Name of the agent in this conversation. */
  agent_name: string;
  /** ID of the user who created the conversation. */
  created_by_id: string;
  /** When the conversation was created. */
  created_date: string;
  /** When the conversation was last updated. */
  updated_date: string;
  /** Array of messages in the conversation. */
  messages: AgentMessage[];
  /** Optional metadata associated with the conversation. */
  metadata?: Record<string, any>;
}
```

### AgentMessage

```typescript
/** A message in an agent conversation. */
interface AgentMessage {
  /** Unique identifier for the message. */
  id: string;
  /** Role of the message sender. */
  role: "user" | "assistant" | "system";
  /** When the message was created. */
  created_date: string;
  /** When the message was last updated. */
  updated_date: string;
  /** Message content. */
  content?: string | Record<string, any>;
  /** Optional reasoning information for the message. */
  reasoning?: AgentMessageReasoning | null;
  /** URLs to files attached to the message. */
  file_urls?: string[];
  /** Tool calls made by the agent. */
  tool_calls?: AgentMessageToolCall[];
  /** Token usage statistics. */
  usage?: AgentMessageUsage;
  /** Whether the message is hidden from the user. */
  hidden?: boolean;
  /** Custom context provided with the message. */
  custom_context?: AgentMessageCustomContext[];
  /** Model used to generate the message. */
  model?: string;
  /** Checkpoint ID for the message. */
  checkpoint_id?: string;
  /** Metadata about when and by whom the message was created. */
  metadata?: AgentMessageMetadata;
  /** Additional custom parameters for the message. */
  additional_message_params?: Record<string, any>;
}
```

### Supporting Types

```typescript
/** Reasoning information for an agent message. */
interface AgentMessageReasoning {
  /** When reasoning started. */
  start_date: string;
  /** When reasoning ended. */
  end_date?: string;
  /** Reasoning content. */
  content: string;
}

/** A tool call made by the agent. */
interface AgentMessageToolCall {
  /** Tool call ID. */
  id: string;
  /** Name of the tool called. */
  name: string;
  /** Arguments passed to the tool as JSON string. */
  arguments_string: string;
  /** Status of the tool call. */
  status: "running" | "success" | "error" | "stopped" | "waiting_for_user_input";
  /** Results from the tool call. */
  results?: string;
}

/** Token usage statistics for an agent message. */
interface AgentMessageUsage {
  /** Number of tokens in the prompt. */
  prompt_tokens?: number;
  /** Number of tokens in the completion. */
  completion_tokens?: number;
}

/** Custom context provided with an agent message. */
interface AgentMessageCustomContext {
  /** Context message. */
  message: string;
  /** Associated data for the context. */
  data: Record<string, any>;
  /** Type of context. */
  type: string;
}

/** Metadata about when and by whom a message was created. */
interface AgentMessageMetadata {
  /** When the message was created. */
  created_date: string;
  /** Email of the user who created the message. */
  created_by_email: string;
  /** Full name of the user who created the message. */
  created_by_full_name: string;
}
```

### CreateConversationParams

```typescript
/** Parameters for creating a new conversation. */
interface CreateConversationParams {
  /** The name of the agent to create a conversation with. */
  agent_name: AgentName;
  /** Optional metadata to attach to the conversation. */
  metadata?: Record<string, any>;
}
```

### ModelFilterParams

```typescript
/** Parameters for filtering, sorting, and paginating conversations. */
interface ModelFilterParams {
  /** Query object with field-value pairs for filtering. */
  q?: Record<string, any>;
  /** Sort parameter (e.g., "-created_date" for descending). */
  sort?: string | null;
  /** Alternate sort-by field. */
  sort_by?: string | null;
  /** Maximum number of results to return. */
  limit?: number | null;
  /** Number of results to skip for pagination. */
  skip?: number | null;
  /** Array of field names to include in the response. */
  fields?: string[] | null;
}
```

### AgentsModule

```typescript
/** Agents module for managing AI agent conversations. */
interface AgentsModule {
  /** Gets all conversations from all agents in the app. */
  getConversations(): Promise<AgentConversation[]>;

  /** Gets a specific conversation by ID, with its most recent messages (up to a size limit) plus the first user message, including full tool call results. */
  getConversation(conversationId: string): Promise<AgentConversation | undefined>;

  /** Lists conversations with filtering, sorting, and pagination. */
  listConversations(filterParams: ModelFilterParams): Promise<AgentConversation[]>;

  /** Creates a new conversation with an agent. */
  createConversation(conversation: CreateConversationParams): Promise<AgentConversation>;

  /** Adds a message to a conversation. */
  addMessage(conversation: AgentConversation, message: Partial<AgentMessage>): Promise<AgentMessage>;

  /** Subscribes to realtime updates for a conversation. Returns unsubscribe function. */
  subscribeToConversation(conversationId: string, onUpdate?: (conversation: AgentConversation) => void): () => void;

  /** Gets WhatsApp connection URL for an agent. */
  getWhatsAppConnectURL(agentName: AgentName): string;

  /** Gets Telegram connection URL for an agent. */
  getTelegramConnectURL(agentName: AgentName): string;

  /** Writes a message as the agent, with no AI model run. Service role only (alpha). */
  sendAgentMessage(to: string | AgentAppMessageRecipient, params: AgentAppMessageParams): Promise<AgentAppMessageResult>;

  /** Gives the agent an instruction and sends its reply to the user. Service role only (alpha). */
  sendSystemMessage(to: string | AgentAppMessageRecipient, params: AgentAppMessageParams): Promise<AgentAppMessageResult>;
}
```

Also available as `base44.asServiceRole.agents` (same interface, invoked with the service role). `sendAgentMessage()` and `sendSystemMessage()` require the service role client — call them as `base44.asServiceRole.agents.sendAgentMessage(...)` from a backend function.

### AgentAppMessageParams, AgentAppMessageChannel, AgentAppMessageRecipient, AgentAppMessageDelivery, AgentAppMessageResult

Types for `sendAgentMessage()` and `sendSystemMessage()`.

```typescript
/** Parameters for sendAgentMessage() and sendSystemMessage(). */
interface AgentAppMessageParams {
  /** The text, up to 4,000 characters. With sendAgentMessage() it's the message the user sees. With sendSystemMessage() it's the instruction for the agent, which the user never sees. */
  content: string;
  /** A key for retrying the call safely, 1 to 128 characters. For 24 hours, a repeat with the same key and content returns the first result without sending again or running the agent again. */
  idempotencyKey?: string;
}

/** A place where a message that the app sent as the agent can go: the app's own chat, or the user's linked WhatsApp or Telegram chat. */
type AgentAppMessageChannel = "app_chat" | "whatsapp" | "telegram";

/** The user that sendAgentMessage() and sendSystemMessage() reach, and the agent that messages them. */
interface AgentAppMessageRecipient {
  /** The name of the agent. */
  agentName: AgentName;
  /** ID of the app user, such as the created_by_id of a record they created or the user_id that a sign-up workflow gets. */
  userId: string;
  /** The only place to send the message. If the user didn't link that channel or turned its messages off, or the send fails, the message goes to the app's chat instead. Defaults to the app's chat and the messaging channel the user linked to the agent. If they linked more than one, it's the one they use most. */
  channel?: AgentAppMessageChannel;
}

/** Where a message that the app sent as the agent was delivered. */
interface AgentAppMessageDelivery {
  /** Where the message went. 'app_chat' for a conversation in the app, or 'whatsapp' / 'telegram' for the user's linked chat there. */
  channel: AgentAppMessageChannel;
  /** 'delivered' when the message is in the app's conversation, 'sent' when WhatsApp or Telegram accepted it. WhatsApp can hold a message until the user writes back if they haven't written for 24 hours, or fail to deliver it later — a message that fails later goes to the app's chat if it isn't there already. */
  status: "delivered" | "sent";
}

/** Result of sendAgentMessage() and sendSystemMessage(). */
interface AgentAppMessageResult {
  /** The agent's new message in the conversation. */
  message: {
    id: string;
    /** The message as the user sees it. */
    content: string;
    /** ISO 8601 timestamp of when the message was written. */
    created_date: string;
  };
  /** ID of the conversation the message is in — the one in the app, or the channel's own conversation when the message went only there. Returned when you pass a user instead of a conversation ID. */
  conversation_id?: string;
  /** Every place the message went. A messaging channel is listed only if it took the message. */
  deliveries: AgentAppMessageDelivery[];
}
```

**Errors:** both methods reject with a `Base44Error` whose `code` is one of: `service_role_required`, `unauthenticated`, `conversation_not_found`, `agent_not_found`, `app_user_not_found`, `conversation_busy`, `agent_not_supported`, `user_not_served`, `rate_limited` (base limit 30 requests/minute, or more than 24 app messages to a conversation in 24 hours). `sendSystemMessage()` can also throw `agent_budget_spent`, `insufficient_credits`, `agent_turn_unfinished`, `hook_rejected`, and `hook_unavailable`.
