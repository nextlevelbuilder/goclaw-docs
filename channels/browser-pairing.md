# Browser Pairing

Secure authentication flow for custom WebSocket clients using 8-character pairing codes. Ideal for private web apps and desktop clients that need to verify device identity.

> **Browser pairing vs. cookie sync.** Browser **pairing** authenticates a *client* (a browser or desktop app) so it can talk to the gateway. **Selected cookie sync** copies *site login cookies* into an agent's server-side browser so the agent can act as a signed-in session. Use pairing to let a device connect; use cookie sync to give an agent access to a site you are logged into. See [Browser Automation → Selected Cookie Sync](/browser-automation#selected-cookie-sync).

## Pairing Flow

```mermaid
sequenceDiagram
    participant C as Client (Browser)
    participant G as Gateway
    participant O as Owner (CLI/Dashboard)

    C->>G: connect (no token)
    G->>C: pending_pairing: code ABCD1234<br/>and sender_id (valid 60 min)
    G->>O: Request appears in the<br/>pending pairing list

    Note over C: User shows code to owner

    O->>G: Approve code: device.pair.approve<br/>code=ABCD1234
    G->>G: Add to paired_devices<br/>Mark request resolved

    C->>G: Poll browser.pairing.status
    G->>C: approved
    C->>G: connect with sender_id
    G->>G: Verify against paired_devices
    G->>C: OK, authenticated!

    C->>G: WebSocket: chat.send
    G->>C: Response + events
```

## Code Format

**Generation:**

- Length: 8 characters
- Alphabet: `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (excludes ambiguous: 0, O, 1, I, L)
- TTL: 60 minutes
- Max pending per account: 3

**Example codes:**
- `ABCD1234`
- `XY8PQRST`
- `2M5H9JKL`

## Implementation

### Step 1: Request Code (Client)

Open a WebSocket to `ws://localhost:18790/ws` and send `connect` without a `token`:

```json
{
  "type": "req",
  "id": "1",
  "method": "connect",
  "params": {
    "user_id": "web_user_1"
  }
}
```

**Response:**

```json
{
  "type": "res",
  "id": "1",
  "ok": true,
  "payload": {
    "protocol": 3,
    "status": "pending_pairing",
    "pairing_code": "ABCD1234",
    "sender_id": "YOUR_SENDER_ID",
    "server": { "name": "goclaw", "version": "..." }
  }
}
```

Store `sender_id` and keep it private: after approval, the client uses it to authenticate.

Display code to user:

```
Please share this code with your gateway owner:

  ABCD1234

It expires in 60 minutes.
```

### Step 2: Approve Code (Owner)

Owner runs CLI command or uses dashboard to approve:

```bash
goclaw pairing approve ABCD1234
```

Or via WebSocket (admin only):

```json
{
  "type": "req",
  "id": "100",
  "method": "device.pair.approve",
  "params": {
    "code": "ABCD1234"
  }
}
```

**Response:**

```json
{
  "type": "res",
  "id": "100",
  "ok": true,
  "payload": {
    "paired": {
      "sender_id": "YOUR_SENDER_ID",
      "channel": "browser",
      "chat_id": "",
      "paired_at": 1709864400000,
      "paired_by": "operator"
    }
  }
}
```

### Step 3: Connect (Client)

While it waits, the client polls the approval status on the same connection:

```json
{
  "type": "req",
  "id": "2",
  "method": "browser.pairing.status",
  "params": {
    "sender_id": "YOUR_SENDER_ID"
  }
}
```

The payload `status` is `pending`, `approved`, or `expired`. Once it is `approved`, the client connects with its `sender_id`:

```json
{
  "type": "req",
  "id": "3",
  "method": "connect",
  "params": {
    "sender_id": "YOUR_SENDER_ID",
    "user_id": "web_user_1"
  }
}
```

**Response:**

```json
{
  "type": "res",
  "id": "3",
  "ok": true,
  "payload": {
    "protocol": 3,
    "role": "operator",
    "user_id": "web_user_1"
  }
}
```

The response has more fields than shown here.

### Step 4: Use Session (Client)

On reconnect, send the stored `sender_id` again:

```json
{
  "type": "req",
  "id": "1",
  "method": "connect",
  "params": {
    "sender_id": "YOUR_SENDER_ID",
    "user_id": "web_user_1"
  }
}
```

## Security Properties

- **One-time use**: Each pairing code is used once and invalidated
- **Expiring**: Codes expire after 60 minutes (TTL enforced server-side)
- **Limited pending**: Max 3 pending requests per account (prevents spam)
- **Owner approval**: Only gateway owner can approve codes (admin role required)
- **Device identity**: After approval, the client authenticates with its `sender_id`
- **Debouncing**: Pairing approval notifications debounced per sender (60 seconds)
- **Fail-closed auth**: Authentication failures default to deny — no partial or ambiguous approval states
- **Rate limiting**: Pairing code requests are rate-limited per sender to prevent brute-force enumeration
- **Transient DB error handling**: `IsPaired` checks handle transient database errors gracefully — a DB error returns denied rather than accidentally allowing access

## Channel-Specific Pairing Behaviour

How channels trigger the pairing flow varies by channel type.

**Discord groups:** When `group_policy: "pairing"` is active and `require_mention: true` (the Discord default), a pairing invite is only sent to an unpaired user if they explicitly @mentioned the bot or replied to one of the bot's messages. Messages sent to the group that do not address the bot are silently buffered and do not produce a pairing reply. This prevents pairing spam in public servers where many users can see the bot's messages.

For DMs, the pairing invite fires unconditionally whenever an unpaired user sends a message (same as other channels).

## JavaScript Example

```javascript
class PairingClient {
  constructor(gatewayUrl) {
    this.url = gatewayUrl;
    this.ws = null;
    this.senderId = localStorage.getItem('goclaw_sender_id') || '';
    this.userId = 'web_user_1';
  }

  connect() {
    this.ws = new WebSocket(this.url.replace('http', 'ws') + '/ws');
    this.ws.onopen = () => this.authenticate();
    this.ws.onmessage = (e) => this.handleMessage(JSON.parse(e.data));
  }

  authenticate() {
    // An empty sender_id requests a new pairing code
    this.send('connect', { sender_id: this.senderId, user_id: this.userId });
  }

  send(method, params) {
    this.ws.send(JSON.stringify({
      type: 'req',
      id: Date.now().toString(),
      method,
      params
    }));
  }

  handleMessage(frame) {
    if (frame.type !== 'res' || !frame.ok) return;
    const { status, pairing_code, sender_id } = frame.payload ?? {};

    if (status === 'pending_pairing') {
      this.senderId = sender_id;
      localStorage.setItem('goclaw_sender_id', sender_id);
      console.log(`Ask the owner to approve code ${pairing_code}`);
      this.pollStatus();
    } else if (status === 'pending') {
      this.pollStatus();
    } else if (status === 'approved') {
      this.authenticate();
    }
    // Handle other responses...
  }

  pollStatus() {
    setTimeout(() => this.send('browser.pairing.status', { sender_id: this.senderId }), 5000);
  }
}
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Code expired" | Code is valid only 60 minutes. Request new code. |
| "Code not found" | Code never existed or already used. Request new code. |
| "Max pending exceeded" | Too many pending requests. Wait or have owner revoke old codes. |
| "Unauthorized" | Owner has not approved the code yet. Check with owner. |
| Stored `sender_id` no longer accepted | The pairing may have expired or been revoked. `connect` returns a new pairing code; have the owner approve it. |

## What's Next

- [Overview](/channels-overview) — Channel concepts and policies
- [WebSocket](/channel-websocket) — Direct RPC communication
- [Telegram](/channel-telegram) — Telegram setup
- [WebSocket Protocol](/websocket-protocol) — Full protocol reference

<!-- goclaw-source: d85bf171 | updated: 2026-06-07 -->
