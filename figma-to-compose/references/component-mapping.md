## Purpose

Map Figma Components / Instances to existing project `@Composable`s so generated
UI reuses the design system instead of re-drawing every button and field.

## Config

Prefer a project file if present (e.g. `figma-compose-mapping.json`, `.cursor/figma-components.json`):

```json
{
  "Button.Primary": "PrimaryButton",
  "Button.Secondary": "SecondaryButton",
  "TextField.Search": "SearchField",
  "AppBar.Top": "AppTopBar"
}
```

Keys may be Figma component name, `ComponentSet` name, or `componentKey` if stable.

## Resolution algorithm

```
for each INSTANCE / COMPONENT node:
  name = component name or overriding name
  if name in mapping → ComposeComponentRef(composeName, props)
  else if fuzzy match to existing composable (same role) → use it; note assumption
  else → expand instance children into intermediate tree (inline)
         generate local private composable if subtree is reusable
         add Mapping Notes entry: unmapped component
```

## Prop inference

From Figma instance overrides / child text:

| Figma signal | Typical Compose param |
|--------------|------------------------|
| TEXT child / override | `text`, `label`, `title` |
| BOOLEAN visible variant | `enabled`, `selected`, `loading` |
| variant property (e.g. `State=Disabled`) | enum / boolean params |
| nested icon instance | `icon: ImageVector` / `@DrawableRes` |
| fill token on component | prefer component defaults; only pass color params if API exposes them |

Call site example:

```kotlin
PrimaryButton(
    text = "Confirm",
    onClick = onConfirm,
    modifier = Modifier.fillMaxWidth(),
)
```

Always include interaction lambdas (`onClick`, `onValueChange`) as parameters of the
**screen** composable even if Figma has no prototype links—do not no-op without a hook.

## When not to force a mapping

- Visual mismatch is large (different structure) → inline + Mapping Notes
- Target composable API unknown → read source; if unclear, inline visually faithful UI
- Do not invent fake wrappers that only call Material `Button` under a project name unused elsewhere

## Design system promotion

If the same unmapped pattern appears ≥2 times in one screen (or user asks),
extract:

```kotlin
@Composable
fun FigmaDerivedChip(...){ ... }
```

and list under Mapping Notes as a candidate for the real design system.

## Output requirements

- Prefer mapped components over regenerated Material defaults
- Keep a table in Mapping Notes: Figma component → Compose symbol → status (mapped / inline / new)
