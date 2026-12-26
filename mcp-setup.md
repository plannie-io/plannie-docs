# Connect an agent (MCP) & API reference

[← plannie.io](https://plannie.io)  ·  [Developer quick start](https://plannie.io/developers/)  ·  [Log in to Plannie](https://app.plannie.io/login)

Public API for agents and integrations. Base URL: `https://api.plannie.io` (every path below starts with `/v1`). Machine-readable spec: [`/openapi.json`](https://api.plannie.io/openapi.json). Hosted MCP server: `https://api.plannie.io/mcp`.

Two ways to authenticate:

* **OAuth 2.1** (MCP clients and assistants): add `https://api.plannie.io/mcp` as a remote MCP server or custom connector and sign in. See "Connect with OAuth" below.
* **API key**: send a `fam_live_…` key as a Bearer token (`Authorization: Bearer fam_live_…`). A household member creates keys in the app under Settings → Integrations.

API and MCP access needs the **Premium + MCP** plan.

## Keys

Keys are created in the app (Settings → Integrations) with a name, one or more scopes, and an optional expiry. A key with no expiry never expires on its own; it can still be revoked at any time. The key list in the app shows each key's derived status (`active` / `expired` / `revoked` / `subscription_lapsed` / `api_plan_required`).

## Errors

Every error is `{ "error": string, "statusCode": number }`, sometimes with a human-readable `message`. Codes an agent should handle specifically:

| Code | Status | Meaning |
| --- | --- | --- |
| `API key expired` | 401 | The key's `expiresAt` has passed. Create a new key. |
| (invalid/revoked key) | 401 | The key is unknown or was revoked. Create a new key. |
| `subscription_required` | 403 | The household's Plannie subscription isn't active. All of its keys pause until it is active again — no action needed on the key itself, access resumes automatically. The account owner can manage the subscription at plannie.io. |
| `api_plan_required` | 403 | The household's current plan doesn't include connected assistants (API/MCP access). The account owner can manage the plan at plannie.io. |
| `upgrade_required` | 403 | Returned when *creating* a key (`POST /v1/api-keys`) for a household without an active Plannie plan. |

## Connect with OAuth

No key needed: add `https://api.plannie.io/mcp` as a remote MCP server (or custom connector) in your assistant. ChatGPT, Claude (claude.ai, Claude Desktop and Claude Code), Muse and any spec-compliant MCP client discover OAuth automatically — protected-resource metadata, then authorization-server metadata, then dynamic client registration or a client ID metadata document, then authorization code + PKCE (S256).

Sign in on the Plannie consent page and pick the household and the permissions to grant. Only adult members can connect an assistant, and the household needs the Premium + MCP plan. Manage or disconnect assistants under Settings → Integrations → Connected assistants.

* **Claude (claude.ai, Claude Desktop, mobile):** Customize → Connectors (`https://claude.ai/customize/connectors`) → Add custom connector → paste `https://api.plannie.io/mcp` → Connect, then sign in to Plannie. A connector added on the web or in Claude Desktop also shows up in the Claude mobile app.
* **Claude Code:** `claude mcp add --transport http plannie https://api.plannie.io/mcp`, then run `/mcp` inside a session to log in.
* **Codex:** `codex mcp add plannie --url https://api.plannie.io/mcp` (sign-in starts automatically, or run `codex mcp login plannie`).

## Connect an agent (MCP)

Any [MCP](https://modelcontextprotocol.io)-compatible client can drive Plannie through the hosted server, no install needed: point the client at `https://api.plannie.io/mcp` (streamable HTTP, stateless) and sign in with OAuth, or send your `fam_live_…` key as a Bearer token.

It exposes 41 tools (events, tasks, lists, members, activity, meals & recipes, files, documents, notes) and call straight through this REST API, so scopes, key expiry, rate limits, subscription/plan enforcement, and sparkle attribution all apply exactly as documented above — an agent that gets `api_plan_required` from a REST call will see the same message as an MCP tool error.

**Acting for the signed-in person.** `get_members` / `GET /v1/households/me/members` marks the caller's member with `isMe: true`. Every member field (`memberId`, `memberIds`, `assigneeIds`) accepts `me` for that person. With an OAuth connection that is the adult who signed in; a family-wide `fam_live_` key has no "me" and gets 400 with a message to pass a member id.

The key-based snippets below use `fam_live_…`; replace it with your real key.

### Claude Code

```bash
claude mcp add --transport http plannie https://api.plannie.io/mcp \
  --header "Authorization: Bearer fam_live_…"
```

Leave out `--header` to sign in with OAuth instead. Run inside a project to register it there, or add `--scope user` to make Plannie available in every project. Verify with `/mcp` inside a session, remove with `claude mcp remove plannie`.

### Claude Desktop & claude.ai

Add a **custom connector** with the URL `https://api.plannie.io/mcp` and sign in when prompted (see "Connect with OAuth"). Nothing to install, and the connector follows you to claude.ai and the Claude mobile app. Turn Plannie on per chat from the composer's connectors menu.

### Cursor

Add to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` in a repo (that project only):

```json
{
  "mcpServers": {
    "plannie": {
      "url": "https://api.plannie.io/mcp",
      "headers": { "Authorization": "Bearer fam_live_…" }
    }
  }
}
```

Or use the one-click **Add to Cursor** button on [plannie.io/developers](https://plannie.io/developers/). Enable the server in Cursor Settings → MCP if it doesn't turn on by itself.

### VS Code

Needs VS Code 1.101+ with MCP support enabled. One-liner:

```bash
code --add-mcp '{"name":"plannie","type":"http","url":"https://api.plannie.io/mcp","headers":{"Authorization":"Bearer fam_live_…"}}'
```

Or add to `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "plannie": {
      "type": "http",
      "url": "https://api.plannie.io/mcp",
      "headers": { "Authorization": "Bearer fam_live_…" }
    }
  }
}
```

### Codex CLI

Codex connects to the hosted server directly. With OAuth:

```bash
codex mcp add plannie --url https://api.plannie.io/mcp
```

With a key, put it in an environment variable and point Codex at the variable's name:

```bash
export PLANNIE_API_KEY=fam_live_…
codex mcp add plannie --url https://api.plannie.io/mcp --bearer-token-env-var PLANNIE_API_KEY
```

which is equivalent to this in `~/.codex/config.toml`:

```toml
[mcp_servers.plannie]
url = "https://api.plannie.io/mcp"
bearer_token_env_var = "PLANNIE_API_KEY"
```

### Any other client

* Speaks **streamable HTTP with OAuth** → add the hosted URL and sign in.
* Speaks **streamable HTTP with custom headers** → use the hosted URL + Bearer header (the Cursor-style config above).
* **stdio only** → bridge to the hosted server with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote): `npx -y mcp-remote https://api.plannie.io/mcp --header "Authorization: Bearer fam_live_…"`.

### Troubleshooting

* **401 from `/mcp`** — missing/malformed `Authorization: Bearer fam_live_…` header, or the key was revoked or expired (see the error table above).
* **403 `api_plan_required` / `subscription_required`** — plan issue, not a config issue; see the error table above.
* **Tools connect but calls fail with 403** — the key is missing the scope for that tool (e.g. `create_event` needs `calendar.write`, any Files tool needs `files`). Check the key's scopes in Settings → Integrations.
* **401 from `/mcp` on an OAuth connection** — the response carries a `WWW-Authenticate` header; the token expired or the assistant was disconnected in Settings. The client re-runs sign-in (reconnect it if it doesn't).
* **Client can't send headers or do OAuth** — use the `mcp-remote` bridge (see "Any other client").
