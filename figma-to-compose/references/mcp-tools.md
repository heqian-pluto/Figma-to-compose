## Preferred MCP server

`user-figma-to-compose-mcp`

Discover schemas with GetMcpTools before calling. Authenticate via `mcp_auth` if the server reports `needsAuth`.

## Tools

### `get_figma_node`

Fetches Figma node JSON for the target.

| Arg | Notes |
|-----|--------|
| `file_key` | From `/design/<FILE_KEY>/` in the URL |
| `node_id` | Normalize `12-34` → `12:34` |

Use for Step 4 (JSON AST).

### `get_figma_svg`

Fetches SVG for a node (icons / vectors).

| Arg | Notes |
|-----|--------|
| `file_key` | Same as above |
| `node_id` | Icon / vector node id |

Use for Step 8 (VectorDrawable conversion).

### `generate_compose_code`

Draft Jetpack Compose from a Figma node.

| Arg | Notes |
|-----|--------|
| `file_key` | Required |
| `node_id` | Required |

**Draft only.** Always reconcile with parse → optimize → token/component/asset steps before shipping.

## Alternate Desktop / Figma MCP tools (if available)

| Tool | Use |
|------|-----|
| `get_metadata` | Confirm node tree |
| `get_variable_defs` | Design tokens |
| `get_design_context` | Layout / component context |
| `get_screenshot` | Visual baseline for validation |
| `create_design_system_rules` | Mapping hints |

## Fallback without MCP

If MCP is unavailable:
1. Ask the user for exported `design.json` (plugin / REST export) or paste node JSON
2. Ask for SVG/PNG exports for icons and images
3. Continue the pipeline from Step 5 using the provided AST
