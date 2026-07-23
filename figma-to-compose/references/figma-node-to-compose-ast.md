## Purpose

Parse Figma JSON AST into a **Compose Intermediate Model** before emitting Kotlin.
This layer enables layout optimization, token mapping, component substitution, and
Mobile/TV variants without coupling to raw Figma shape.

## Intermediate model (conceptual)

```kotlin
sealed class ComposeNode

data class ComposeColumn(
    val children: List<ComposeNode>,
    val modifier: ModifierSpec = ModifierSpec(),
    val arrangement: ArrangementSpec? = null,
    val alignment: AlignmentSpec? = null,
) : ComposeNode()

data class ComposeRow(
    val children: List<ComposeNode>,
    val modifier: ModifierSpec = ModifierSpec(),
    val arrangement: ArrangementSpec? = null,
    val alignment: AlignmentSpec? = null,
) : ComposeNode()

data class ComposeBox(
    val children: List<ComposeNode>,
    val modifier: ModifierSpec = ModifierSpec(),
) : ComposeNode()

data class ComposeText(
    val text: String,
    val style: TextStyleSpec,
    val modifier: ModifierSpec = ModifierSpec(),
) : ComposeNode()

data class ComposeImage(
    val asset: AssetRef,
    val modifier: ModifierSpec = ModifierSpec(),
    val contentScale: ContentScaleSpec = ContentScaleSpec.Fit,
) : ComposeNode()

data class ComposeIcon(
    val asset: AssetRef,
    val tint: ColorSpec? = null,
    val modifier: ModifierSpec = ModifierSpec(),
) : ComposeNode()

data class ComposeComponentRef(
    val figmaComponentKey: String,
    val composeName: String,
    val props: Map<String, Any?>,
    val modifier: ModifierSpec = ModifierSpec(),
) : ComposeNode()
```

`Modifier` / style specs are structured data (padding, size, fillMaxWidth, weight,
offset, background, border, clip, shadow)—not Kotlin strings yet.

## Node parsing rules

### Frame / Group / Component / Instance (as container)

1. If `layoutMode == VERTICAL` → `ComposeColumn`
2. If `layoutMode == HORIZONTAL` → `ComposeRow`
3. Else if children overlap or use absolute positioning → `ComposeBox`
4. Else default to `ComposeBox` (safer than inventing Auto Layout)

Map Auto Layout fields:

| Figma | Intermediate |
|-------|----------------|
| `paddingLeft/Right/Top/Bottom` or `padding` | `modifier.padding` |
| `itemSpacing` | `arrangement = spacedBy(n)` |
| `primaryAxisAlignItems` / `counterAxisAlignItems` | arrangement / alignment |
| `layoutGrow` / `layoutAlign` | `weight` / fill / align modifiers |
| `cornerRadius` / rectangleCornerRadii | clip / background shape |
| fills / strokes / effects | background / border / shadow specs |

### Text

- `characters` → `ComposeText.text`
- `fontSize`, `fontWeight`, `lineHeight`, `letterSpacing`, `textAlign` → `TextStyleSpec`
- Text fill color → `ColorSpec` (token-resolved later)

### Rectangle / Ellipse / Line

- Decorative surface with fill/stroke → `ComposeBox` with background/border (or `Spacer` if only size)
- Image fill → `ComposeImage`
- Do not emit empty `Box` for zero-visual nodes (filter in layout optimize)

### Vector / Boolean / Star / Polygon

- Prefer `ComposeIcon` + asset ref when size ≈ icon range or name suggests icon
- Complex illustration → `ComposeImage` / vector drawable asset

### Instance / Component

1. Look up component name / key in component mapping config
2. If mapped → `ComposeComponentRef` with props inferred from text/overrides
3. Else expand children like a Frame (inline tree) and flag for Mapping Notes

## Parsing algorithm

```
parse(node):
  if mapped component instance → ComposeComponentRef
  if TEXT → ComposeText
  if IMAGE or image-fill → ComposeImage
  if VECTOR-like icon → ComposeIcon
  if container:
    children = node.children.map(parse).filterNotNull
    pick Column | Row | Box from layoutMode / absolute
    attach ModifierSpec + arrangement from Auto Layout
    return container(children)
  else → decorative Box / skip
```

## Output requirements

- Produce a tree of intermediate nodes (written outline or in-memory)—**no `.kt` yet**
- Preserve Figma node names as hints for composable / asset naming
- Record unresolved colors, fonts, and components for Steps 7–8
