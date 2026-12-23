# WebSocket Channel

Direct RPC communication with the GoClaw gateway over WebSocket. No intermediate messaging platform needed—perfect for custom clients, web apps, and testing.

## Connection

**Endpoint:**

```
ws://your-gateway.com:18790/ws
wss://your-gateway.com:18790/ws  (TLS)
```

**WebSocket Upgrade:**

```
GET /ws HTTP/1.1
Host: your-gateway.com:18790
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: ...
Sec-WebSocket-Version: 13
```

Server responds with `101 Switching Protocols`.

## Authentication

First message must be a `connect` frame:

```json
{
  "type": "req",
  "id": "1",
  "method": "connect",
  "params": {
    "token": "YOUR_GATEWAY_TOKEN",
    "user_id": "user_123"
  }
}
```

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `token` | string | No | Gateway token or API key. Without it, the connection starts [browser pairing](/channel-browser-pairing) or is rejected |
| `user_id` | string | Yes | Client/user identifier (opaque, max 255 chars) |

**Response:**

```json
{
  "type": "res",
  "id": "1",
  "ok": true,
  "payload": {
    "protocol": 3,
    "role": "admin",
    "user_id": "user_123"
  }
}
```

### Roles

- **viewer**: Read-only access (API key with `operator.read`)
- **operator**: Read + write + chat (paired browser, or API key with write scope)
- **admin**: Management access (gateway token, or API key with `operator.admin`)
- **owner**: Everything, including `config.*` (gateway token plus a `user_id` listed in `gateway.owner_ids`; only `system` when that list is empty)

There is no default role. A wrong token returns `UNAUTHORIZED`. An empty token returns `ok: true` with `"status": "pending_pairing"` and a pairing code; the connection stays unauthenticated until an admin approves it. Only a gateway running in local no-auth mode (no token configured) accepts a connection without credentials, as `operator`.

## Sending Messages

After authentication, send `chat.send` request:

```json
{
  "type": "req",
  "id": "2",
  "method": "chat.send",
  "params": {
    "agentId": "main",
    "message": "What is 2+2?",
    "sessionKey": "agent:main:ws:direct:my-chat",
    "stream": true
  }
}
```

**Parameters:**

| Field | Type | Description |
|-------|------|-------------|
| `agentId` | string | Agent to query (default: the agent in `sessionKey`, otherwise `default`) |
| `message` | string | User message |
| `sessionKey` | string | Optional: session to create or resume. When omitted, every call starts a new session |
| `stream` | boolean | Optional: `true` sends the answer as it is generated. Default `false`: each model reply arrives as one `chunk` event, so a run that uses tools can send several |
| `media` | array | Optional: attached files as `{path, filename}` objects |

**Response:**

```json
{
  "type": "res",
  "id": "2",
  "ok": true,
  "payload": {
    "runId": "5f0c2b9e-7f0d-4c55-9d5e-0a3a8a8f6c11",
    "content": "2+2 equals 4.",
    "usage": {
      "prompt_tokens": 42,
      "completion_tokens": 8,
      "total_tokens": 50
    }
  }
}
```

## Streaming Events

During agent processing, server pushes events:

```json
{
  "type": "event",
  "event": "agent",
  "payload": {
    "type": "chunk",
    "agentId": "main",
    "runId": "5f0c2b9e-7f0d-4c55-9d5e-0a3a8a8f6c11",
    "sessionKey": "agent:main:ws:direct:my-chat",
    "payload": { "content": "2+2 equals" }
  }
}
```

**Event Types:**

All run events use the event name `agent`. Check `payload.type`; the data is in the nested `payload.payload`.

| `payload.type` | `payload.payload` | Description |
|-------|---------|-------------|
| `chunk` | `{content}` | Answer text |
| `thinking` | `{content}` | Reasoning text |
| `run.started` | `{message}` | Run started |
| `run.completed` | `{content, usage, ...}` | Run finished |
| `run.failed` | `{error}` | Run failed |
| `tool.call` | `{name, id, arguments}` | Tool invocation |
| `tool.result` | `{name, id, is_error, ...}` | Tool result |

## Minimal JavaScript Client

```javascript
const ws = new WebSocket('ws://localhost:18790/ws');

ws.onopen = () => {
  // Authenticate
  ws.send(JSON.stringify({
    type: 'req',
    id: '1',
    method: 'connect',
    params: {
      token: 'YOUR_GATEWAY_TOKEN',
      user_id: 'web_client_1'
    }
  }));
};

ws.onmessage = (event) => {
  const frame = JSON.parse(event.data);

  if (frame.type === 'res' && !frame.ok) {
    console.error('Request failed:', frame.error.message);
    return;
  }

  if (frame.type === 'res' && frame.id === '1') {
    // Connected! Now send a message
    ws.send(JSON.stringify({
      type: 'req',
      id: '2',
      method: 'chat.send',
      params: {
        agentId: 'main',
        message: 'Hello!',
        sessionKey: 'agent:main:ws:direct:my-chat',
        stream: true
      }
    }));
  }

  if (frame.type === 'res' && frame.id === '2') {
    console.log('Response:', frame.payload.content);
  }

  if (frame.type === 'event' && frame.event === 'agent' && frame.payload.type === 'chunk') {
    console.log('Chunk:', frame.payload.payload.content);
  }
};

ws.onerror = (error) => {
  console.error('WebSocket error:', error);
};

ws.onclose = () => {
  console.log('Disconnected');
};
```

## Session Management

Reuse a session key to continue conversations:

```json
{
  "type": "req",
  "id": "3",
  "method": "chat.send",
  "params": {
    "agentId": "main",
    "message": "Add 5 to the result.",
    "sessionKey": "agent:main:ws:direct:my-chat"
  }
}
```

Choose the key yourself, in the form `agent:<agentId>:ws:direct:<conversation-id>`, and pass the same key on every call. The `chat.send` response does not include the session key; if you omit it, each call starts a new session with no history. `agent` events carry the key in `payload.sessionKey`.

## Keepalive

Server sends ping frames every 30 seconds. Client should respond with pong. Most WebSocket libraries do this automatically.

## Frame Limits

| Limit | Value |
|-------|-------|
| Read message size | 512 KB |
| Read deadline | 60 seconds |
| Write deadline | 10 seconds |
| Send buffer | 256 messages |

A message over the read limit closes the connection. When the send buffer is full, further outgoing messages are dropped and logged.

## Error Handling

Failed requests include error details:

```json
{
  "type": "res",
  "id": "2",
  "ok": false,
  "error": {
    "code": "INVALID_REQUEST",
    "message": "unknown method",
    "retryable": false
  }
}
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Connection refused" | Check gateway is running on correct host/port. |
| "Unauthorized" | Verify token is correct. Check user_id is provided. |
| "Message too large" | Reduce message size (512 KB limit). |
| No streaming events | Set `stream: true` in `chat.send`. Ensure provider supports streaming. Check model config. |
| Connection drops | Server may have hit message buffer limit. Reconnect and resume session. |

## What's Next

- [Overview](/channels-overview) — Channel concepts and policies
- [WebSocket Protocol](/websocket-protocol) — Full protocol documentation
- [Browser Pairing](/channel-browser-pairing) — Pairing flow for custom clients

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
