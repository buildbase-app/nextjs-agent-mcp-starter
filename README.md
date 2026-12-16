# BuildBase Agent MCP Starter (`nextjs-agent-mcp-starter`)

![Node.js](https://img.shields.io/badge/node-22+-brightgreen) ![Next.js](https://img.shields.io/badge/Next.js-16-black) ![TypeScript](https://img.shields.io/badge/TypeScript-5-blue) ![MCP](https://img.shields.io/badge/MCP-2026--07--28-purple) ![License](https://img.shields.io/badge/license-PolyForm%20Noncommercial-orange)

Next.js 16 (App Router) + [`@buildbase/sdk`](https://www.npmjs.com/package/@buildbase/sdk) 1.9.0 (`^1.9.0`) starter for an **agent-first app**: a live MCP server with BuildBase-powered agent OAuth and the full agent-discovery surface, all from one `createAgentStack()` config.

> **Important:** This starter requires a [BuildBase](https://buildbase.app) account with an OAuth2 agent client and Agent Readiness enabled. Without it, agents cannot authenticate.

**Agent auth only.** There is no app-side login UI — users authenticate on BuildBase's hosted login + consent screen during the agent's OAuth flow. (For human sign-in wiring, see the `nextjs-starter` reference app.)

Verified end-to-end with Claude Code as the MCP client on SDK 0.0.54: discovery → dynamic client registration → consent → token mint → 31 tools, including writes. The move to SDK 1.9.0 was checked with lint, typecheck, build and local requests to the built app (discovery documents, the 401 challenge, `tools/list` and `app_health` with a locally minted token), not yet with a live agent sign-in.

## Setup

1. Copy `.env.example` → `.env.local` and fill it in (see [Environment](#environment)).
2. In [console.buildbase.app](https://console.buildbase.app):
   - Create an **OAuth2 agent client** (Type `oauth2`, Client kind `Agent (third-party)`, PKCE on) with:
     - Application Token URL → `https://<your-public-origin>/api/agent/token`
     - Application Revoke URL → `https://<your-public-origin>/api/agent/token/revoke`
     - Application Profile URL → `https://<your-public-origin>/api/profile`
     - Redirect URLs: leave empty — agents register their own via DCR.
   - Admin → Auth → **Agent access**: enable **Agent readiness** and **Let agents register themselves**, picking the client above as the **base client**.
3. `npm install && npm run build && npm start`, then connect an agent:
   ```bash
   claude mcp add --transport http my-app https://<your-public-origin>/mcp
   ```

> **`localhost` will not work for the agent flow** — the BuildBase platform calls your token endpoints server-to-server and blocks loopback addresses. For local dev, tunnel (`ngrok http 3000`) and use the tunnel origin in the console URLs and `NEXT_PUBLIC_SITE_URL`.

## Environment

| Var | Purpose |
|---|---|
| `NEXT_PUBLIC_BUILDBASE_SERVER_URL` / `NEXT_PUBLIC_BUILDBASE_ORG_ID` | Your BuildBase org |
| `NEXT_PUBLIC_SITE_URL` | This app's public origin — appears in every discovery document and token audience |
| `BUILDBASE_AGENT_CLIENT_SECRET` | Secret of the **agent base** client — the platform signs `applicationTokenUrl`/`RevokeUrl` calls with it |
| `SYSTEM_SECRET` | App-owned token signing + session encryption (`openssl rand -hex 32`). Never leaves the app. |
| `SECURITY_CONTACT_EMAIL` | Shown in `/security.txt` |

`NEXT_PUBLIC_*` values are inlined at **build time** — rebuild after changing them.

## What's wired

| File | Purpose |
|---|---|
| `src/lib/agent.ts` | `createAgentStack()` — one config for MCP + discovery + custom tools |
| `src/lib/buildbase.ts` | Minimal `BuildBase()` factory (`withSession` for per-request sessions) |
| `src/app/mcp/[[...card]]/route.ts` | Live MCP server (streamable HTTP, MCP 2026-07-28 and 2025-11-25, older clients negotiated down) and its SEP-2127 server card at `/mcp/server-card`, the one the AI Catalog and API catalog point at. Served at `/mcp` so the endpoint equals the canonical RFC 9728 resource (MCP clients reject a mismatch), so don't move it to `/api/mcp`. The optional catch-all is what lets the same route answer the card. |
| `src/app/.well-known/[...path]/route.ts` | All `.well-known/*` discovery docs |
| `src/app/{llms.txt,auth.md,robots.txt,security.txt,sitemap.xml}/route.ts` | Root discovery docs |
| `src/app/api/agent/token/route.ts` | Platform-called token mint (`handleAppTokenRequest` + `mintAgentToken`) |
| `src/app/api/agent/token/revoke/route.ts` | Platform-called revocation webhook |
| `src/app/api/profile/route.ts` | Verifies a minted agent token, returns the user profile |

## Tools exposed (48)

- **42 BuildBase built-in tools** (of the SDK's 82 in 1.9.0), listed explicitly in `BUILTIN_TOOLS` (grouped by category in `src/lib/agent.ts`): the reads (workspaces, users, subscription, plans, invoices, quota, usage logs, credits, feature flags, permissions, settings) **and the writes** for the same areas, including destructive operations (`delete_workspace`, `cancel_subscription`, `remove_workspace_user`, …). The built-ins left out are the person's own plan, add-ons, credit holds and commerce; `node_modules/@buildbase/sdk/agents/mcp.md` lists them. Narrowing the surface is just deleting lines.
- **`app_health`** — minimal custom-tool example.
- **5 project CRUD tools** (`create/list/get/update/delete_project`) — a complete custom-tool example with zod schemas, annotations, and per-user ownership scoping via `ctx.auth.userId`.

This starter deliberately exposes a wide surface to demonstrate capability. **For production, narrow it**: `builtinTools: 'readonly'` (least privilege) or `{ include: [...] }` / `{ exclude: [...] }` with exactly the operations you want agents to perform. Whatever you expose, every call runs under the granting user's session: an agent can never exceed its user's permissions.

**Write scopes.** Since SDK 1.2.0 each built-in write needs its area's write scope on the agent's token (`workspaces:write`, `profile:write`, `usage:write`, `credits:write`, `billing:write`, `notifications:write`, `features:write`). `src/lib/agent.ts` derives the scope catalog from `BUILTIN_TOOLS`, so the protected-resource metadata lists exactly the scopes the exposed writes need, an agent asks for them when it connects, and the user sees each one on the consent screen. A token granted without one keeps working for 30 days from the first call this server sees without it (each result carries a deprecation notice), then that write is refused; reconnecting the agent grants the scopes. The window is kept in process memory, so pass the SDK's `builtinScopeGraceStore` a shared store when you run more than one instance.

> ⚠️ The project tools use an **in-memory demo store**: it resets on every server restart and is not shared across serverless instances. Swap `projectStore` in `src/lib/agent.ts` for your real database; the tool logic stays the same.

Every tool runs under the granting user's BuildBase session — an agent can never exceed its user's permissions.

**After adding/changing tools:** rebuild + restart, then reconnect in the client (`/mcp` → Reconnect in Claude Code) — MCP clients cache `tools/list` per connection.

## Production hardening (already wired)

- **Env fail-fast** — missing required env fails the build with a clear message instead of a silently broken discovery surface.
- **Rate limiting** — 120 req/min per user (sliding window, in-memory; back with Redis/KV or an edge limiter when scaling out).
- **Error redaction** — tools throw `ToolError` for agent-facing messages; anything else returns a generic message in production while the full error goes to `onError` logging.
- **Request-size cap** — SDK default 1 MiB (413 above it).
- **CI** — lint + build + typecheck on every push/PR (`.github/workflows/ci.yml`).

## Before going live

- Deploy behind a real domain; update `NEXT_PUBLIC_SITE_URL` + the console client URLs (Token/Revoke/Profile).
- Replace the demo project store with a database.
- Prune the `BUILTIN_TOOLS` list in `src/lib/agent.ts`: start by removing the "Destructive" group.
- If browser-based MCP clients must be restricted, set `allowedOrigins` in `mcp.handler`.
- Point `onError` at your real telemetry instead of `console.error`.

## License

Source-available, not open source. Copyright (c) 2026 Jagodana LLC. This repository is under the [PolyForm Noncommercial License 1.0.0](LICENSE.md).

- **Free:** reading and learning from the code, and running or changing it for personal use, hobby projects, study, research or testing. Charities, schools, public research bodies and government institutions can use it free too.
- **Needs a commercial license:** any use by or for a business, including use inside a company, client work, and anything that earns money, such as selling it or running it as a paid service.
- **Not licensed:** the BuildBase name and logo, which are trademarks of Jagodana LLC. The BuildBase service itself is governed by its own terms.

Copies and forks must keep [LICENSE.md](LICENSE.md) and the `Required Notice:` lines in [NOTICE](NOTICE). For a commercial license, contact Jagodana LLC through [jagodana.com](https://jagodana.com).
