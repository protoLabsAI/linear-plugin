# linear-plugin

Full **Linear** integration for a [protoAgent](https://github.com/protoLabsAI/protoAgent) agent — tools **and** "agent" behaviour in one plugin: the agent reads/files/comments on Linear, posts **as itself** (OAuth actor=app), and responds to Linear **agent sessions**.

## What's inside
- **6 tools** (`client.py` / `tools.py`): `linear_list_teams`, `linear_list_issues`, `linear_search_issues`, `linear_get_issue`, `linear_create_issue` (deduped), `linear_add_comment`.
- **OAuth agent identity** (`identity.py`): comments + session activities post **as the agent**, not the API-key owner.
- **Session poller** (`poller.py`): the primary inbound path — polls Linear for agent sessions awaiting a reply and handles each. **No public URL required** (works behind a LAN/tailnet).
- **Webhook + OAuth routes** (`webhook.py`): an optional HMAC-verified fast-path, plus `/plugins/linear/oauth/start` to authorize the identity.
- **Bridge** (`bridge.py`): drives one agent turn on an inbound event and posts the reply back (with a thought-ack so sessions don't time out).

## Before you turn on agent sessions
**Anyone who can open an agent session in your Linear workspace can drive your agent.** Once the identity is authorized, the plugin takes the issue's title and description, runs a full agent turn with all its tools, and posts the reply back to Linear. Nobody approves it first. If that is too much, leave the OAuth settings empty and use only the 6 tools.

Replies to @mentions also ask the agent to sign with a fixed protoLabs agent name. It is set in the code, so check what gets posted in your workspace.

## Config
- `linear.api_key` (`LINEAR_API_KEY`) — gates the 6 tools.
- For the agent identity: `ava_client_id` / `ava_client_secret` / `ava_redirect_uri` (`LINEAR_AVA_CLIENT_ID` / `…_SECRET` / `…_REDIRECT_URI`). The `ava_` prefix is just the setting's name.
- `webhook_secret` (`LINEAR_WEBHOOK_SECRET`) — only for the optional webhook fast-path.

### Set up the agent identity
1. In Linear, open **Settings → API** and create an OAuth application.
2. Give it the callback URL `http://your-host:7870/plugins/linear/oauth/callback` (use the address you reach protoAgent on).
3. Put its client ID, client secret and that same URL in `ava_client_id`, `ava_client_secret` and `ava_redirect_uri`.
4. Open `http://your-host:7870/plugins/linear/oauth/start` and approve.
5. **Restart protoAgent.** The session poller checks for authorization only when it starts.

### How the agent turn is called
An inbound session calls protoAgent's own `/v1/chat/completions`. These environment variables control that call:

| Variable | Default | Set it when |
|---|---|---|
| `LINEAR_AGENT_BASE_URL` | `http://127.0.0.1:7870` | protoAgent listens on another port or address |
| `LINEAR_AGENT_MODEL` | `protolabs/reasoning` | you want another model name sent |
| `A2A_AUTH_TOKEN` | empty | your server requires a bearer token. The plugin reads it only from this variable |

> Inbound webhooks require a public, auth-exempt ingress. Behind a LAN, use the **poller** instead — it needs no public URL.

## Install
```bash
python -m server plugin install https://github.com/protoLabsAI/linear-plugin
# then add `linear` to plugins.enabled, set credentials, restart
```

## Test
```bash
cd /path/to/protoAgent && uv run --frozen python -m pytest /path/to/linear-plugin/tests -q
```
