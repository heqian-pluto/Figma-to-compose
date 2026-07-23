## Purpose

Map Figma variables / styles to Compose theme tokens. Avoid raw `Color(0xFF...)`
and magic numbers when the project already exposes tokens.

## Pipeline

```
Figma variable / paint style / text style
        ↓
   TokenMapper (name + value match)
        ↓
MaterialTheme / project DesignSystem tokens
```

## Color mapping

Preferred generation:

```kotlin
// Good
color = MaterialTheme.colorScheme.primary

// Avoid when a token exists
color = Color(0xFF123456)
```

Resolution order:
1. Exact Figma variable name → known Compose token (`color.primary` → `colorScheme.primary`)
2. Semantic alias table (project-specific or below)
3. Nearest existing theme color by ARGB value (tolerance small; document if approximate)
4. If missing and required: add to project's `Color.kt` / theme—**not** a one-off hard-code in the screen file—unless user forbids theme edits

### Common aliases

| Figma (examples) | Compose Material 3 |
|------------------|--------------------|
| `color.primary` / `Primary` | `MaterialTheme.colorScheme.primary` |
| `onPrimary` | `colorScheme.onPrimary` |
| `secondary` | `colorScheme.secondary` |
| `background` / `surface` | `colorScheme.background` / `surface` |
| `onBackground` / `onSurface` | `colorScheme.onBackground` / `onSurface` |
| `error` | `colorScheme.error` |
| `outline` | `colorScheme.outline` |

Custom design systems: use the project's accessors (e.g. `AppTheme.colors.brand`) instead of Material names.

## Typography mapping

| Figma | Compose |
|-------|---------|
| Display / Headline / Title / Body / Label roles | `MaterialTheme.typography.*` |
| fontSize + weight only | nearest typography role; override with `.copy(...)` only if needed |
| custom font family | project `FontFamily` if present; else note **Mapping Notes** |

Prefer:

```kotlin
style = MaterialTheme.typography.titleLarge
```

over:

```kotlin
fontSize = 22.sp, fontWeight = FontWeight.Bold
```

when a role matches.

## Spacing & shape

- Prefer shared dimen tokens (`Dimens.PaddingMedium`, `MaterialTheme.spacing`) when the project has them
- Corner radii → `MaterialTheme.shapes.*` or project shape tokens before raw `RoundedCornerShape(8.dp)`
- Elevation / shadow: Compose `shadow` / `tonalElevation` is an approximation of Figma blur—document differences in Mapping Notes

## Rules

- **Reuse over creation:** do not invent a second palette if theme exists
- **Minimum theme edits:** only add tokens required by this Figma target
- **No silent hard-codes:** if forced to use literal color/size, list under **Mapping Notes**
- **Dark mode:** if project has light/dark schemes, map to roles that already flip; do not bake light-only hex into the composable

## Output requirements

Document in Mapping Notes:
1. Figma token/style → Compose expression
2. Approximations (nearest color, font substitute)
3. New tokens added to theme files
