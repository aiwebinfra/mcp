# Installing the AiWebInfra MCP server (for AI agents such as Cline)

AiWebInfra's MCP server is **hosted**: there is nothing to clone, build, install or run, no Docker image, no API key
and no environment variable.

1. Add one remote server to the client's MCP settings. Name it `aiwebinfra` (AiWebInfra's own answers refer to the
   server by this name; an app that asks for a display name can show "AiWebInfra"). For Cline:

   ```json
   { "mcpServers": { "aiwebinfra": { "type": "streamableHttp", "url": "https://mcp.aiwebinfra.com/mcp" } } }
   ```

   Other clients: the same address, transport Streamable HTTP (`"http"`, `"streamable-http"` or
   `"streamableHttp"`, as the client names it). Leave headers and client ids empty.
2. On first use the server answers `401` with OAuth discovery (protected-resource metadata, dynamic client
   registration, PKCE S256). The client opens AiWebInfra's sign-in page in the person's browser; the person signs in
   with Google or an email and password, or creates an account there (the Free plan needs no card), and chooses
   whether to agree to the Terms. That choice is theirs. Never ask the person for a password or token in the chat.
3. Check the connection with `list_sites`: a list of sites, or an empty list, means the account is connected.
   `Sign-in required` means the client has no token: reconnect so the sign-in page opens. Any other answer about
   sign-in or the account: pass the server's words on to the person and stop.

`/mcp` lists the everyday tools; `aiwebgen_load_tools {all: true}` lists every tool and which call runs it. Other
addresses on the same server, one sign-in for all: `/mcp/{area}` (one area's tools by name, for example
`/mcp/store`), `/mcp/readonly` (nothing can be changed), `/mcp/lite` (no plans, billing, domain purchase or checkout
links; the address ChatGPT uses).

Step-by-step help for each client: https://www.aiwebinfra.com/connect/ · Support: support@aiwebinfra.com ·
Privacy: https://www.aiwebinfra.com/privacy/
