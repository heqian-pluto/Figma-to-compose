# Figma to Compose

A [Cursor Agent Skill](https://cursor.com/docs) that turns Figma frames into idiomatic **Jetpack Compose** UI through a structured pipeline—not a raw Figma-JSON → Kotlin dump.

Inspired by Locofy / Figma Dev Mode workflows and aligned with the step-by-step style of Google’s [`migrate-xml-views-to-jetpack-compose`](https://github.com/android/android-skills) skill.

## Why this skill?

LLMs often jump straight from Figma JSON to Compose and produce:

- `Box` + `offset` everywhere instead of Auto Layout → `Column` / `Row`
- Hard-coded `Color(0xFF...)` instead of theme tokens
- Duplicated Material widgets instead of your design-system components
- Missing or broken drawable assets

This skill forces an explicit layered pipeline so layout, tokens, components, and assets are handled deliberately.

## Architecture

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

Never skip the intermediate model. It enables layout optimization, Design Token mapping, component substitution, and Mobile / TV variants.

## Features

- **Auto Layout → Compose** — `VERTICAL` / `HORIZONTAL` → `Column` / `Row` + `Arrangement.spacedBy`
- **Layout intelligence** — prefer Auto Layout over absolute `Box` + `offset`; merge redundant wrappers
- **Design Tokens** — map Figma variables/styles to `MaterialTheme` / project theme
- **Component mapping** — map Figma instances (e.g. `Button.Primary`) to your composables
- **Asset pipeline** — SVG → VectorDrawable (`res/drawable/ic_*.xml`) + raster drawables
- **MCP integration** — works with `get_figma_node`, `get_figma_svg`, `generate_compose_code`
- **Project-aware** — reuses existing theme, packages, and UI conventions

## Requirements

- [Cursor](https://cursor.com) (or another agent that supports [Agent Skills](https://agentskills.io/home))
- An Android project with (or ready for) Jetpack Compose
- Optional but recommended: Figma MCP server exposing:
  - `get_figma_node`
  - `get_figma_svg`
  - `generate_compose_code`

Without MCP, you can still run the pipeline if you provide exported node JSON and assets.

## Install

### Option A — Cursor personal skill

```bash
git clone git@github.com:heqian-pluto/Figma-to-compose.git
cp -R Figma-to-compose/figma-to-compose ~/.cursor/skills/figma-to-compose
```

### Option B — Project skill (share with the repo)

```bash
mkdir -p .cursor/skills
cp -R /path/to/Figma-to-compose/figma-to-compose .cursor/skills/
```

### Option C — From zip

```bash
unzip figma-to-compose.zip -d ~/.cursor/skills/
```

Restart Cursor or start a new agent chat so the skill is picked up.

## Usage

In Cursor chat, share a Figma frame link and ask to implement Compose UI, for example:

```text
根据这个 Figma 实现 Compose 页面:
https://www.figma.com/design/<FILE_KEY>/...?node-id=12-34
```

```text
Generate Jetpack Compose from this frame and export icons as VectorDrawable
```

```text
Figma → Compose for node 12:34
```

The agent should load `figma-to-compose` and follow the 10-step process.

### URL tips

| URL piece | MCP / API form |
|-----------|----------------|
| `node-id=12-34` | normalize to `12:34` |
| `/design/<FILE_KEY>/...` | use as `file_key` |

Prefer a **Frame**, **Component**, or **Instance**—not an entire page—unless you explicitly want a full page.

## Pipeline (10 steps)

1. **Resolve the Figma target** — parse `file_key` + `node_id`
2. **Analyze the Android project** — Compose deps, theme, packages, existing composables
3. **Create a plan** — output paths, layout strategy, tokens, assets
4. **Extract Figma design data** — JSON AST via MCP or export
5. **Parse to Compose Intermediate Model** — sealed node tree (no Kotlin yet)
6. **Optimize layout** — Auto Layout first; absolute only when needed
7. **Map Design Tokens and components** — theme + design-system reuse
8. **Export and place assets** — VectorDrawable / drawable resources
9. **Generate Kotlin Compose code** — screen + `@Preview` + Mapping Notes
10. **Validate and integrate** — structure / visual parity; wire navigation only if asked

## Repository layout

```
Figma-to-compose/
├── README.md
├── figma-to-compose/
│   ├── SKILL.md                 # Main skill entry (agent reads this first)
│   └── references/
│       ├── analyze-project-and-target.md
│       ├── mcp-tools.md
│       ├── figma-node-to-compose-ast.md
│       ├── layout-inference.md
│       ├── design-token-mapping.md
│       ├── component-mapping.md
│       ├── asset-pipeline.md
│       └── code-generation.md
└── figma-to-compose.zip         # Optional packaged skill
```

Progressive disclosure: keep `SKILL.md` concise; detailed rules live under `references/` and are read only when needed.

## Component mapping (optional)

Create a mapping file in your Android project (e.g. `figma-compose-mapping.json`):

```json
{
  "Button.Primary": "PrimaryButton",
  "Button.Secondary": "SecondaryButton",
  "TextField.Search": "SearchField"
}
```

Unmapped instances are inlined visually and listed under **Mapping Notes** for later promotion into your design system.

## What it generates

Typical deliverables (adjusted to your project layout):

- `ui/screen/<ScreenName>Screen.kt` — screen + `@Preview`
- `ui/screen/<ScreenName>Components.kt` — extracted pieces (if needed)
- Theme contributions only when required (`Color` / `Type` / `Dimens`)
- `res/drawable/ic_*.xml` for icons

**Not** generated unless you ask: ViewModel, navigation graph, UI tests.

## Constraints

- Prefer Auto Layout semantics over absolute positioning
- Prefer existing project tokens/components over new Material defaults
- Do not hard-code colors/spacing when theme tokens exist
- Keep changes UI-scoped unless Compose setup is missing

## Roadmap

Aligned with the architecture design doc:

| Phase | Scope |
|-------|--------|
| MVP | Frame / Text / Rectangle / Image → Column / Row / Box |
| + | Auto Layout, Modifier, font, color, assets |
| + | Component mapping, Design Tokens, theme |
| Later | Smarter layout inference, optional ViewModel / Preview / UI test generation |

## Contributing

Issues and PRs are welcome.

1. Keep `SKILL.md` under ~500 lines; put detail in `references/`
2. Link references only one level deep from `SKILL.md`
3. Prefer concrete agent instructions over long theory
4. Test with a real Figma frame + Compose project when changing layout or token rules

## Disclaimer

AI-generated UI can be wrong. Always review layout, tokens, and assets before shipping.

## License

Licensed under the terms of the repository [`LICENSE`](LICENSE) file (if present). Recommended: **Apache-2.0** or **MIT**.

## Related

- [Agent Skills specification](https://agentskills.io/home)
- [Android skills](https://developer.android.com/tools/agents/android-skills)
- [Jetpack Compose](https://developer.android.com/compose)
