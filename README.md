# OIM MCP Server

Official Model Context Protocol (MCP) Registry manifest, documentation, and issue tracker for the hosted [OIM](https://oim.media) remote MCP server (`https://mcp.oim.media/mcp`).

OIM lets AI agents create projects, compose multilingual layers, animate scenes, render previews, and export signed Format 2.0 interactive `.oim.png` images.

## Connection Details

| Property | Value |
| --- | --- |
| Endpoint | `https://mcp.oim.media/mcp` |
| Transport | Streamable HTTP (stateless JSON) |
| Authentication | OAuth 2.1 with PKCE (`S256`) & Dynamic Client Registration |
| Discovery | `https://mcp.oim.media/.well-known/oauth-protected-resource` |

No API keys or static secrets need to be copied. On the first unauthenticated request, the server responds with `401` and a `WWW-Authenticate` header pointing to the OAuth protected-resource metadata so compatible MCP clients open the OIM sign-in flow automatically.

## Setup

### VS Code / GitHub Copilot

Add `.vscode/mcp.json` in your workspace (or open the Command Palette -> `MCP: Add Server...` -> HTTP):

```json
{
  "servers": {
    "oim": {
      "type": "http",
      "url": "https://mcp.oim.media/mcp"
    }
  }
}
```

### Claude.ai / Claude Desktop

Add `https://mcp.oim.media/mcp` as a custom remote MCP connector in **Settings -> Connectors**.

### Cursor

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "oim": {
      "url": "https://mcp.oim.media/mcp"
    }
  }
}
```

### Google Antigravity

Install the official Antigravity plugin (bundles the remote MCP connector and the `oim-design` skill):

```bash
agy plugin install https://github.com/oim-media/antigravity-plugin
```

## Available Tool Groups

| Group | Tools | Purpose |
| --- | --- | --- |
| Projects & Pages | `oim_create_project`, `oim_add_page`, `oim_add_pages`, `oim_list_pages`, `oim_select_page`, `oim_rename_page`, `oim_set_languages` | Create projects, manage pages, and declare multilingual locales |
| Canvas | `oim_set_canvas_size`, `oim_set_canvas_background`, `oim_set_canvas_texture`, `oim_apply_theme`, `oim_clear_canvas` | Configure canvas dimensions, background, texture, and color theme |
| Layers | `oim_create_shape`, `oim_create_artistic_text`, `oim_create_card`, `oim_create_mask`, `oim_update_shape`, `oim_batch_design`, `oim_auto_layout`, `oim_ungroup_layers`, `oim_convert_group_to_component` | Add, group, mask, lay out, and batch-update layers and text |
| Images | `oim_upload_media`, `oim_crop_layer`, `oim_apply_filter` | Upload media, crop layers, and apply image filters |
| Motion | `oim_set_animation`, `oim_configure_scene_loop` | Configure animations, presets, and looping parallax scenes |
| Reading | `oim_get_canvas_summary`, `oim_inspect_layers`, `oim_search_elements`, `oim_design_guide` | Inspect canvas state and consult OIM design guidance |
| Output | `oim_preview`, `oim_export`, `oim_export_status`, `oim_export_to_blog` | Render previews, export signed `.oim` files, and publish |

## Prerequisites & Exporting Signed `.oim.png` Files

1. **OIM Account**: Sign up for a free account at [oim.media/apply](https://oim.media/apply).
2. **OAuth 2.1 Sign-In**: Authorize the connector in your browser when your MCP client connects for the first time.
3. **Exporting Signed Files**: `oim_export` coordinates with your active [studio.oim.media](https://studio.oim.media) session so files are packaged and signed through OIM's signing service. Keep `studio.oim.media` open while exporting, and use `oim_export_status` to track long-running exports.

## Security & Limits

- **User-scoped access**: OAuth tokens bind exclusively to your OIM session; row-level security applies to every operation.
- **Revocable sessions**: Revoking access from your OIM account immediately invalidates tokens (`401`).
- **No signing keys in the agent**: The MCP connector holds no signing keys or service credentials.
- **Rate limit**: 60 requests per minute per account (`429 rate_limited`).
- **Inline export limit**: Files up to 5 MB return inline; larger exports remain stored in your OIM-Studio media library.

See [SECURITY.md](./SECURITY.md) for security architecture details and vulnerability reporting.

## Links

- Documentation: [oim.media/docs/api/mcp](https://oim.media/docs/api/mcp)
- Privacy Policy: [oim.media/privacy.html](https://oim.media/privacy.html)
- Terms of Service: [oim.media/terms.html](https://oim.media/terms.html)
- Support: [support@oim.media](mailto:support@oim.media) or [GitHub Issues](https://github.com/oim-media/mcp/issues)
- License: [Apache-2.0](./LICENSE)
