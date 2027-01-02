# AiWebInfra MCP server

[![AiWebInfra MCP connector](https://glama.ai/mcp/connectors/com.aiwebinfra/aiwebinfra/badges/score.svg)](https://glama.ai/mcp/connectors/com.aiwebinfra/aiwebinfra)

AiWebInfra builds and hosts websites. Its **hosted** MCP server lets an AI agent start a site from a finished
template, edit pages, design, blog posts, a small shop and members-only pages, and publish changes when the person
says so. A new site goes online when it is made, unless the person asks to keep it unpublished. Price and stock
changes in the shop take effect at once.

This repository holds the server's public metadata only (the listing, the logo and client manifests).
The server itself is hosted; there is nothing to install or run.

## Connect

| | |
|---|---|
| Server URL | `https://mcp.aiwebinfra.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 in the browser (dynamic client registration, PKCE). Sign in with Google or an email and password; a new account can be made on the same page. The Free plan needs no card. |
| Setup for each client | https://www.aiwebinfra.com/connect/ |

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=aiwebinfra&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.aiwebinfra.com%2Fmcp%22%7D)

In Kiro: choose Install, then Enable, then Authenticate, and finish the sign-in within a minute. If it says "Connection Failed", choose
Retry, then Authenticate again.

`/mcp` lists the everyday tools; `aiwebgen_load_tools {all: true}` lists every tool and which call runs it.
Other addresses on the same server: `/mcp/{area}` (one area's tools by name, for example `/mcp/store`),
`/mcp/readonly` (nothing can be changed), `/mcp/lite` (no plans, billing, domain purchase or checkout links).

## What it does

- Create a site from a finished template and the person's own words and pictures.
- Edit pages, menus, colours and fonts; preview privately; publish on request; undo through versions.
- Write and schedule blog posts; set search and social sharing settings.
- Run a small shop (products, stock, delivery, orders) paid into the owner's own Stripe account.
- Members-only pages, member groups and sign-ups.

Every change is checked by the same rules as AiWebInfra's visual editor and saved as a new version.
Tools carry `readOnlyHint`, `destructiveHint` and `openWorldHint`, so a client can ask before anything
that deletes, publishes, sends mail or moves money.

## Files

- `server.json`: the official MCP Registry entry (`com.aiwebinfra/aiwebinfra`, remote-only).
- `assets/`: the icon (SVG; PNG 512, 400, 48) and the wordmark (light and dark).
- `.cursor-plugin/plugin.json`, `.mcp.json`: Cursor.
- `gemini-extension.json`: Gemini CLI.
- `docker/`: the Docker MCP Catalog entry.
- `llms-install.md`: set-up steps for AI agents that install servers themselves (Cline).

## Support

- Website: https://www.aiwebinfra.com
- Help: https://www.aiwebinfra.com/help/
- Support: support@aiwebinfra.com
- Privacy: https://www.aiwebinfra.com/privacy/ · Terms: https://www.aiwebinfra.com/terms/
- Security: https://www.aiwebinfra.com/.well-known/security.txt

AiWebInfra is a service of AiWebInfra, LLC. The metadata in this repository is MIT licensed (LICENSE);
the AiWebInfra service is not open source.
