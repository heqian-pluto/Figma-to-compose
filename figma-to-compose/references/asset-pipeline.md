## Purpose

Export Figma imagery into Android resources and reference them from Compose via
`painterResource` / `ImageVector` as appropriate.

## Pipeline

```
Figma Image / Vector
        ↓
Download / get_figma_svg
        ↓
res/drawable (VectorDrawable or raster)
        ↓
Image(painterResource(R.drawable.*)) / Icon(...)
```

## Icon & vector detection

Treat as icon candidates when any apply:
- Node type: `VECTOR`, `BOOLEAN_OPERATION`, `STAR`, `POLYGON`, small `GROUP` of vectors
- Name: `icon*`, `ic_*`, `*_icon`, material-style icon names
- Size: roughly 12–48 dp on the design frame

**MCP:** `get_figma_svg(file_key, node_id)` → convert to VectorDrawable XML.

Naming: `ic_<snake_case_descriptive>.xml` under `res/drawable/`.

Compose:

```kotlin
Icon(
    painter = painterResource(R.drawable.ic_settings),
    contentDescription = null, // or meaningful description when UI-critical
    modifier = Modifier.size(24.dp),
    tint = MaterialTheme.colorScheme.onSurface, // if monochrome
)
```

Tint: use theme color for monochrome icons; `Color.Unspecified` when the vector has multi-color fills.

## Raster images

- Photos / illustrations / complex bitmaps → PNG/WebP in `drawable` or density buckets
- Compose: `Image(painterResource(R.drawable.hero), contentDescription = ..., contentScale = ...)`
- Prefer existing Coil/Glide async image composables if the project already uses them for remote assets; local Figma exports stay as resources unless user specifies URL loading

## SVG → VectorDrawable guidelines

- Keep viewport from SVG; use `dp` sizes at call site
- Flatten unsupported features (masks, filters) approximately; note in Mapping Notes
- If conversion fails: placeholder `Box(Modifier.size(...).background(...))` and list under **Assets Needed**

## Batching & placeholders

- Collect all missing assets and report **once** (do not stop the pipeline per icon)
- Placeholders must preserve layout size so Column/Row spacing stays correct
- Never leave broken `R.drawable` references that do not exist

## Output checklist

- [ ] Icons as VectorDrawable when SVG available
- [ ] Rasters placed with stable resource names
- [ ] Compose uses `painterResource` / project image helper
- [ ] Assets Needed listed for anything not exported
- [ ] Mapping Notes include asset node → resource name
