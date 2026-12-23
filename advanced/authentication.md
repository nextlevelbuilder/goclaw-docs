# Authentication

> Connect GoClaw to ChatGPT via OAuth — no API key needed, uses your existing OpenAI account.

## Overview

GoClaw supports OAuth 2.0 PKCE authentication for the OpenAI/Codex provider. This lets you use ChatGPT (the `chatgpt_oauth` provider type, named `openai-codex` by default) without a paid API key by authenticating through your OpenAI account via browser. Tokens are stored securely in the database and refreshed automatically before expiry.

This flow is distinct from standard API key providers — it is only needed if you want to use the `chatgpt_oauth` provider type.

---

## OAuth Provider Routing (v3)

The browser OAuth flow applies to one provider type, `chatgpt_oauth` (ChatGPT via the Responses API). You can connect several ChatGPT accounts, each stored as its own row in `llm_providers` under a different provider name (alias). `openai-codex` is the default alias.

| Account | Endpoints |
|---------|-----------|
| Default (`openai-codex`) | `/v1/auth/openai/...` or `/v1/auth/chatgpt/openai-codex/...` |
| Any other alias | `/v1/auth/chatgpt/{provider}/...` |

The gateway resolves the token source and refresh logic for each account by its provider name. If the name already belongs to a provider of another type, the OAuth endpoints return `409`.

---

## How It Works

```mermaid
flowchart TD
    UI["Web UI: click Connect ChatGPT"] --> START["POST /v1/auth/openai/start"]
    START --> PKCE["Gateway generates\nPKCE verifier + challenge"]
    PKCE --> SERVER["Callback server starts\non port 1455"]
    SERVER --> URL["Auth URL returned to UI"]
    URL --> BROWSER["User opens browser\n→ auth.openai.com"]
    BROWSER --> LOGIN["User logs in to OpenAI"]
    LOGIN --> CB["Browser redirects to\nlocalhost:1455/auth/callback"]
    CB --> EXCHANGE["Code exchanged for tokens\nat auth.openai.com/oauth/token"]
    EXCHANGE --> SAVE["Access token → llm_providers\nRefresh token → config_secrets"]
    SAVE --> READY["openai-codex provider\nregistered and ready"]
```

The gateway starts a temporary HTTP server on port **1455** to receive the OAuth callback. This port must be reachable from the browser (i.e. accessible on localhost when using the web UI locally, or via port forwarding for remote servers).

---

## Starting the OAuth Flow

### Via Web UI

1. Open the GoClaw web dashboard
2. Navigate to **Providers** → **ChatGPT OAuth**
3. Click **Connect** — the gateway calls `POST /v1/auth/openai/start` and returns an auth URL
4. Your browser opens `auth.openai.com` — log in and approve access
5. The callback lands on `localhost:1455/auth/callback` — tokens are saved automatically

### Remote / VPS Environments

If the browser callback can't reach port 1455 on the server, use the **manual redirect URL** fallback:

1. Start the flow via web UI — copy the auth URL
2. Open the auth URL in your local browser
3. After approving, your browser tries to redirect to `localhost:1455/auth/callback` and fails (since the server is remote)
4. Copy the full redirect URL from the browser address bar (it starts with `http://localhost:1455/auth/callback?code=...`)
5. Paste it into the web UI's manual callback field — the UI calls `POST /v1/auth/openai/callback` with the URL
6. The gateway extracts the code, completes the exchange, and saves the tokens

---

## CLI Commands

The `./goclaw auth` subcommand talks to the running gateway to check and manage OAuth state.

### Check Status

```bash
./goclaw auth status
```

Output when authenticated:

```
ChatGPT OAuth account: active (alias: openai-codex)
Use model prefix 'openai-codex/' in agent config (e.g. openai-codex/gpt-5.5).
```

Output when not authenticated:

```
No ChatGPT OAuth tokens found for alias 'openai-codex'.
Use the web UI to authenticate this ChatGPT OAuth account.
```

To check another account, pass its alias: `./goclaw auth status my-chatgpt`.

The command hits `GET /v1/auth/chatgpt/{provider}/status` on the running gateway. The gateway URL comes from the `--server` flag if set, then from environment variables, then from `gateway.host` and `gateway.port` in the config file:

| Variable | Default |
|----------|---------|
| `GOCLAW_SERVER` | — (overrides host+port) |
| `GOCLAW_GATEWAY_URL` | — (overrides host+port, used when `GOCLAW_SERVER` is not set) |
| `GOCLAW_HOST` | `127.0.0.1` |
| `GOCLAW_PORT` | `18790` |

The CLI authenticates with the `--token` flag, then `GOCLAW_GATEWAY_TOKEN`, then `gateway.token` from the config file.

### Logout

```bash
./goclaw auth logout
# or explicitly:
./goclaw auth logout openai
# another account, by alias:
./goclaw auth logout my-chatgpt
```

With no argument, or with `openai`, the alias is `openai-codex`. This calls `POST /v1/auth/chatgpt/{provider}/logout`, which:

1. Deletes that account's provider row from `llm_providers`
2. Deletes its refresh token from `config_secrets`
3. Unregisters the provider from the in-memory registry

---

## Gateway OAuth Endpoints

All endpoints require the admin role: send `Authorization: Bearer <token>` with the gateway token or an API key that has `operator.admin`. The paths below act on the default `openai-codex` account; for another account, replace `/v1/auth/openai/` with `/v1/auth/chatgpt/{provider}/`.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/auth/openai/status` | Check if OAuth is active and token is valid — returns `{ authenticated, provider_name? }` |
| `POST` | `/v1/auth/openai/start` | Start OAuth flow — returns `{ auth_url }` or `{ status: "already_authenticated" }` |
| `POST` | `/v1/auth/openai/callback` | Submit redirect URL for manual exchange — body: `{ redirect_url }` — returns `{ authenticated, provider_name, provider_id }` |
| `POST` | `/v1/auth/openai/logout` | Remove stored tokens and unregister provider — returns `{ status: "logged out" }` |

---

## Token Storage and Refresh

GoClaw stores OAuth tokens across two tables:

| Storage | What is stored |
|---------|---------------|
| `llm_providers` | Access token (as `api_key`), expiry timestamp in `settings` JSONB |
| `config_secrets` | Refresh token under key `oauth.openai-codex.refresh_token` (other accounts: `oauth.<name>.refresh_token`) |

The `DBTokenSource` handles the full lifecycle:

- **Cache**: the access token is cached in memory and reused until within 5 minutes of expiry
- **Auto-refresh**: when the token is about to expire, the refresh token is retrieved from `config_secrets` and a new token is fetched from `auth.openai.com/oauth/token`
- **Persistence**: both the new access token (in `llm_providers`) and new refresh token (in `config_secrets`) are written back to the database after refresh
- **Graceful degradation**: if refresh fails but a token still exists, the existing token is returned and a warning is logged — the provider stays usable until the token actually expires

The OAuth scopes requested during login are:

```
openid profile email offline_access api.connectors.read api.connectors.invoke
```

`offline_access` is what grants the refresh token for long-lived sessions.

---

## Using the Provider in Agent Config

Once authenticated, set the provider name and the model on the agent, for example in the body of `POST /v1/agents`:

```json
{
  "agent_key": "my-agent",
  "provider": "openai-codex",
  "model": "gpt-5.5"
}
```

`openai-codex` is the default alias. If you connected an account under another name, use that name as `provider` instead. Keep the two fields separate: do not put the provider name in front of the model, even though `auth status` prints a hint to do so.

---

## Examples

**Check status after onboarding:**

```bash
source .env.local
./goclaw auth status
```

**Force re-authentication (logout then reconnect via UI):**

```bash
./goclaw auth logout
# then open web UI → Providers → Connect ChatGPT
```

---

## Common Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| `cannot reach gateway at http://127.0.0.1:18790` | Gateway not running | Start gateway first: `./goclaw` |
| `failed to start OAuth flow (is port 1455 available?)` | Port 1455 in use | Stop whatever is using port 1455 |
| Callback fails on remote server | Browser can't reach server port 1455 | Use the manual redirect URL flow (paste URL into web UI) |
| `token invalid or expired` from status endpoint | Refresh failed | Run `./goclaw auth logout` then re-authenticate |
| `provider "xyz" already exists as type "..."` | The name belongs to a provider that is not a ChatGPT OAuth account | Use the alias of a ChatGPT OAuth account, e.g. `./goclaw auth logout openai` |
| Agent gets 401 from ChatGPT | Token expired and refresh failed | Re-authenticate via web UI |

---

## What's Next

- [Providers Overview](/providers-overview) — all supported LLM providers and how to configure them
- [Hooks & Quality Gates](/hooks-quality-gates) — add validation to agent outputs

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
