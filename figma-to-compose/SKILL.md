---
name: figma-to-compose
description: Generate Android Jetpack Compose UI from Figma via a structured pipeline
  (extract → AST → parse → layout optimize → tokens/components → Kotlin code). Uses
  Figma MCP tools (get_figma_node, get_figma_svg, generate_compose_code) when available,
  maps Auto Layout to Column/Row, Design Tokens to MaterialTheme, and assets to
  VectorDrawable/drawable resources. Use when the user shares a Figma link/node-id
  and asks to implement UI in Compose from Figma.
metadata:
  last-updated: '2026-07-22'
  keywords:
  - Jetpack Compose
  - Figma
  - Design Token
  - Auto Layout
  - UI generation
  - VectorDrawable
---

This skill guides generation of Jetpack Compose UI from a Figma design. It follows
a stable, layered pipeline (inspired by Locofy / Figma Dev Mode workflows) so
layout, tokens, components, and assets are handled explicitly—never a direct
Figma-JSON → Kotlin dump.

## Objective

Convert a single Figma frame/component into idiomatic Jetpack Compose source that
matches the design structure, reuses project theme/components when present, and
lands assets as Android resources.

## Architecture (do not skip layers)

```
Figma
  → Figma Data Extractor          (MCP / plugin JSON)
  → Figma JSON AST
  → UI Parser Engine              → Compose Intermediate Model
  → Layout Optimization Engine
  → Token + Component Resolver
  → Kotlin Compose Generator
  → Android project source
```

Never jump from raw Figma JSON straight to Kotlin without an intermediate model
(mental or written). Intermediate model enables multi-target (Mobile/TV),
optimization, and component substitution.

## Summary of the 10-step process

1. **Resolve the Figma target**
2. **Analyze the Android project**
3. **Create a plan**
4. **Extract Figma design data (JSON AST)**
5. **Parse to Compose Intermediate Model**
6. **Optimize layout**
7. **Map Design Tokens and components**
8. **Export and place assets**
9. **Generate Kotlin Compose code**
10. **Validate and integrate**

## Detailed steps

### Step 1: Resolve the Figma target

If the user provided a Figma URL or `file_key` + `node_id`, parse them and proceed.
Otherwise ask for the exact frame/component link (preferred) or node-id.

URL forms:
- `https://www.figma.com/design/<FILE_KEY>/...?node-id=<NODE_ID>`
- `node-id` in URLs often uses `-` (e.g. `12-34`); normalize to `12:34` for API/MCP.

Confirm the target is a **Frame**, **Component**, or **Instance** suitable for a
screen/component—not a whole page unless the user asked for that.

### Step 2: Analyze the Android project

Audit the destination project before generating code. Follow
[references/analyze-project-and-target.md](references/analyze-project-and-target.md).

Key checks:
- Compose dependencies / compiler present
- Existing theme (`MaterialTheme` / custom design system)
- Package & file layout conventions for UI
- Existing reusable composables to prefer over Material defaults
- Mobile vs Android TV / multi-pane needs

If Compose is missing, set up the minimum required dependencies before Step 9.
Reuse existing theme infrastructure—**do not** invent a parallel theme.

### Step 3: Create a plan

From Steps 1–2, produce a short plan covering:
- Target composable name(s) and output paths
- Layout strategy (Auto Layout → Column/Row vs absolute → Box)
- Token / theme reuse vs new token files
- Component mapping candidates
- Asset list (icons/images)
- Preview + validation approach

If user interaction is supported, present the plan and wait for approval.
Otherwise proceed with the plan.

### Step 4: Extract Figma design data (JSON AST)

Build a Figma JSON AST for the target node.
Follow [references/mcp-tools.md](references/mcp-tools.md) for tool args and fallbacks.

**Preferred MCP path** (`user-figma-to-compose-mcp`):
1. `get_figma_node(file_key, node_id)` → node tree JSON
2. Optionally `get_figma_svg(file_key, node_id)` for icon/vector nodes later

**Alternate / Desktop MCP path** (if available):
- `get_metadata` → confirm node tree
- `get_variable_defs` → tokens
- `get_design_context` → layout/component context
- `get_screenshot` → visual baseline
- `create_design_system_rules` → mapping hints

Persist or keep in context a normalized tree shaped like:

```json
{
  "type": "FRAME",
  "name": "Login",
  "layoutMode": "VERTICAL",
  "padding": { "top": 20, "right": 20, "bottom": 20, "left": 20 },
  "itemSpacing": 16,
  "children": []
}
```

Capture for each node: type, name, size, Auto Layout props, fills/strokes,
text (characters, fontSize, fontWeight, lineHeight), effects, component/instance
identity, and absolute bounds when needed.

### Step 5: Parse to Compose Intermediate Model

Convert Figma AST → sealed Compose intermediate nodes. Do **not** emit Kotlin yet.

Follow [references/figma-node-to-compose-ast.md](references/figma-node-to-compose-ast.md).

Core mapping:
| Figma | Intermediate |
|-------|----------------|
| FRAME / Auto Layout VERTICAL | `ComposeColumn` |
| FRAME / Auto Layout HORIZONTAL | `ComposeRow` |
| FRAME / no Auto Layout or overlap | `ComposeBox` |
| TEXT | `ComposeText` |
| RECTANGLE / ELLIPSE (decorative) | `ComposeBox` / shape surface |
| IMAGE / filled image | `ComposeImage` |
| VECTOR / icon | `ComposeIcon` (asset ref) |
| INSTANCE / COMPONENT (mapped) | `ComposeComponentRef` |

Attach a `ModifierSpec` (size, padding, fill, weight, offset, clip, border,
background, shadow) and style specs (text/color) on each node.

### Step 6: Optimize layout

Run layout intelligence before codegen. Follow
[references/layout-inference.md](references/layout-inference.md).

Required optimizations:
- Prefer Auto Layout → `Column` / `Row` + `Arrangement.spacedBy` over `Box` + `offset`
- Use `Box` + `offset` only for true absolute / overlapping layers
- Merge redundant single-child wrappers
- Drop empty decorative containers that do not affect visuals
- Collapse identical spacing into parent `spacedBy` / padding
- Detect repeated subtrees → extract reusable composables

### Step 7: Map Design Tokens and components

**Tokens** — avoid hard-coded `Color(0xFF...)` / magic `sp` when a theme token exists.
Follow [references/design-token-mapping.md](references/design-token-mapping.md).

```
Figma variable / style  →  TokenMapper  →  MaterialTheme / project tokens
```

**Components** — map design-system instances to project composables when known.
Follow [references/component-mapping.md](references/component-mapping.md).

Example config:

```json
{
  "Button.Primary": "PrimaryButton",
  "TextField.Search": "SearchField"
}
```

If no mapping exists, generate a local composable that matches the visual, and
note it under **Mapping Notes** for later promotion into the design system.

### Step 8: Export and place assets

Follow [references/asset-pipeline.md](references/asset-pipeline.md).

Icons / vectors:
1. Detect candidates (VECTOR, BOOLEAN_OPERATION, `icon*` / `ic_*` names, ~12–48dp)
2. `get_figma_svg(file_key, node_id)` when MCP is available
3. Convert to `res/drawable/ic_<name>.xml` (VectorDrawable)
4. If SVG unavailable, list **Assets Needed** once (batch) and continue with placeholders

Raster images:
- Export / download → `res/drawable` or `res/drawable-xxhdpi` as appropriate
- Reference via `painterResource(R.drawable.*)`

### Step 9: Generate Kotlin Compose code

Emit Compose source from the optimized intermediate model.
Follow [references/code-generation.md](references/code-generation.md).

**Fast path:** If the tree is simple and MCP `generate_compose_code` is available,
you may call it for a draft—then **reconcile** the draft with Steps 5–8
(tokens, project components, assets, naming). Never ship MCP output untouched
when it conflicts with project conventions or token rules.

Default deliverables (adjust to project layout):
- `ui/screen/<ScreenName>Screen.kt` — screen + `@Preview`
- `ui/screen/<ScreenName>Components.kt` — extracted pieces (if needed)
- Theme contributions only as required: `Color.kt` / `Type.kt` / `Dimens.kt`
- `res/drawable/ic_*.xml` for converted icons

Always include:
- Necessary imports
- At least one `@Preview`
- **Mapping Notes**: tokens, components, approximations (shadow blur, fonts), assets

### Step 10: Validate and integrate

1. Compare structure against Figma AST (layout direction, spacing, typography hierarchy)
2. If a screenshot baseline exists (`get_screenshot` or user upload), check visual parity
3. Wire the composable into navigation / host Activity only if the user asked
4. Fix compile issues; keep changes UI-scoped unless setup (Step 2) required deps

Ignore exact string copy differences if the user will localize later; focus on
layout, spacing, color, and type scale.

---

## Inputs (ask only if missing)

- Figma link **or** `file_key` + `node_id`
- Which frame/component if multiple candidates
- Output package / module (default: existing app UI package)
- Defaults unless overridden:
  - Jetpack Compose + Material 3 (or project theme)
  - Screen + components + token reuse
  - ≥1 `@Preview`

## Constraints

- Prefer Auto Layout semantics over absolute positioning
- Prefer existing project tokens/components over new Material defaults
- Do not hard-code colors/spacing when theme tokens exist
- Do not generate ViewModel / UI tests / navigation unless the user asks
- Keep generated code idiomatic Compose (state hoisting at screen boundary only if needed)

## Examples that should trigger this skill

- "根据这个 Figma 实现 Compose 页面: \<figma link\>"
- "Figma → Compose for node 12:34"
- "Generate Jetpack Compose from this frame and export icons as VectorDrawable"
