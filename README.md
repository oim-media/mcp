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

OIM is listed in Claude's connector directory. Search for **OIM** in **Settings -> Connectors** and add it, or open [OIM in Claude's directory](https://claude.ai/plugins/id/plugin_01Qvov2GZF96g3x62nn2eXxW) while signed in to Claude. Then sign in to OIM when prompted.

You can also add `https://mcp.oim.media/mcp` as a custom connector.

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

## Available Tools

| Group | Tools | Purpose |
| --- | --- | --- |
| Projects & Pages | `oim_create_project`, `oim_add_page`, `oim_add_pages`, `oim_list_pages`, `oim_select_page`, `oim_rename_page`, `oim_delete_page`, `oim_set_languages` | Create projects, manage pages, and declare multilingual locales |
| Canvas | `oim_set_canvas_size`, `oim_set_canvas_background`, `oim_set_canvas_texture`, `oim_apply_theme`, `oim_clear_canvas` | Configure canvas dimensions, background, texture, and color palettes |
| Layers | `oim_create_shape`, `oim_create_artistic_text`, `oim_create_card`, `oim_create_mask`, `oim_update_shape`, `oim_batch_design`, `oim_auto_layout`, `oim_ungroup_layers` | Add, group, mask, lay out, and batch-update layers and text |
| Components | `oim_list_components`, `oim_insert_component`, `oim_convert_group_to_component` | Reuse saved buttons, cards, and logo lockups from your library, or save a group as a new component |
| Images & Icons | `oim_upload_media`, `oim_request_upload`, `oim_search_elements`, `oim_search_icons`, `oim_crop_layer`, `oim_apply_filter` | Upload images by URL or file, search stock photos, stickers, and vector icons, crop, and filter |
| Fonts | `oim_create_font`, `oim_list_fonts`, `oim_create_vector_lettering` | Design an original font, list available fonts, and turn text into fixed outlines |
| Motion | `oim_set_animation`, `oim_configure_scene_loop`, `oim_set_states` | Configure animations, presets, looping parallax scenes, and page states (experimental) |
| Reading & Reference | `oim_get_canvas_summary`, `oim_inspect_layers`, `oim_design_guide` | Inspect canvas state and consult OIM design guidance |
| Output | `oim_preview`, `oim_export`, `oim_export_status`, `oim_release_canvas` | Render previews, export signed `.oim` files, and hand the canvas back to the editor |

## Recommended Workflow

1. **Read the guide first.** Call `oim_design_guide` (pass a `category` such as `editorial`, `clean-ad`, `bento-ui`, or `ecommerce`) before designing.
2. **One project per request.** Create it with `oim_create_project` or `oim_add_pages`; carousel slides and variations are pages of the same project, not new projects.
3. **Reuse before drawing.** Check `oim_list_components` for an existing button, card, or logo and place it with `oim_insert_component`.
4. **Build in one batch.** Compose the page with a single `oim_batch_design` call, then fix any warnings reported by `oim_get_canvas_summary`.
5. **Preview, then release.** Call `oim_preview` with `lang` set to the user's language, then `oim_release_canvas`. While an agent works, the open editor shows each change live and stays read-only; releasing hands it back to the user.

## Tips

- **Existing projects**: Agents cannot see the list of your projects. To work on one you already have, open it in the editor, copy its id from **Settings → Connections**, and give it to the agent.
- **Previews and exports**: `oim_preview` and `oim_export` run in your own editor. Keep [studio.oim.media](https://studio.oim.media) open and signed in.
- **Languages**: The first project language is the primary one. Put every translation in a text layer's `content`, e.g. `{ "en": "Hello", "es": "Hola" }`.
- **Units**: Opacities range from `0` to `100`, never `0` to `1`. On canvases of 1080 px or more, keep text at 24 px or larger.
- **Fonts**: Any Google Fonts family works by name. `oim_list_fonts` adds your own uploads and the OIM catalog.
- **Images**: Pass a public `https` URL straight to `imageUrl` or `fillImageUrl`. For a local or generated file, call `oim_request_upload` and run the `curl` (or PowerShell) command it returns; the link lasts 10 minutes and accepts PNG, JPEG, or WebP up to 25 MB.
- **Publishing**: Publishing to the OIM Library or Blog happens only in the editor panel, not through MCP.

## Prerequisites & Exporting Signed `.oim.png` Files

1. **OIM Account**: Sign up for a free account at [oim.media/apply](https://oim.media/apply).
2. **OAuth 2.1 Sign-In**: Authorize the connector in your browser when your MCP client connects for the first time.
3. **Keep the Editor Open**: `oim_preview` and `oim_export` run through your open [studio.oim.media](https://studio.oim.media) tab, so files are packaged and signed by OIM's signing service exactly as a manual export. Use `oim_export_status` to track long-running exports.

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
