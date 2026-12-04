# Security Policy

## Architecture & Authentication

The hosted OIM MCP server (`https://mcp.oim.media/mcp`) implements:

- **OAuth 2.1 with PKCE (`S256`)** and RFC 9728 Protected Resource Metadata discovery (`https://mcp.oim.media/.well-known/oauth-protected-resource`).
- **Session-scoped authorization**: Every MCP call runs under the authenticated user's session with strict row-level security (RLS); the server never elevates privileges or exposes cross-tenant data.
- **Revocable access**: Revoking OAuth authorization from your OIM account immediately rejects subsequent requests with `401 Unauthorized`.
- **Key isolation**: Signing keys never leave OIM's signing service and are not accessible to MCP clients or AI agents.
- **Transport security**: All MCP and OAuth endpoints require HTTPS (`TLS`).

## Reporting a Vulnerability

Please report security issues privately rather than opening a public issue:

- **Email**: [support@oim.media](mailto:support@oim.media)
- **GitHub**: Use **Security Advisories** in `oim-media/mcp` to submit a private report.

Include a clear description of the issue, reproduction steps, and potential impact. We will acknowledge receipt and follow up as quickly as possible.
