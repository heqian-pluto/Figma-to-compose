## Purpose

Generate idiomatic Jetpack Compose Kotlin from the **optimized** intermediate
model after token and component resolution. This is the final codegen step—not
a dump of raw Figma JSON.

## Generator responsibilities (conceptual)

```
ComposeNode
  → KotlinGenerator
      ├── LayoutGenerator   (Column/Row/Box)
      ├── TextGenerator
      ├── ModifierGenerator
      ├── ImportResolver
  → .kt file(s)
```

(You implement this by writing Kotlin directly; KotlinPoet is optional for tooling products.)

## File & naming conventions

Follow the project (Step 2). Defaults when none exist:

| Artifact | Example |
|----------|---------|
| Screen | `HomeScreen.kt` → `@Composable fun HomeScreen(...)` |
| Content (stateless) | `HomeScreenContent(...)` if splitting state |
| Pieces | `HomeComponents.kt` for extracted rows/cards |
| Preview | `HomeScreenPreview()` with `@Preview` / `@PreviewLightDark` if project uses it |

Package: match existing UI package (e.g. `com.example.app.ui.home`).

## Code shape

```kotlin
@Composable
fun LoginScreen(
    onConfirm: () -> Unit,
    modifier: Modifier = Modifier,
) {
    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(20.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp),
    ) {
        Text(
            text = "Login",
            style = MaterialTheme.typography.headlineMedium,
            color = MaterialTheme.colorScheme.onBackground,
        )
        PrimaryButton(
            text = "Confirm",
            onClick = onConfirm,
            modifier = Modifier.fillMaxWidth(),
        )
        Image(
            painter = painterResource(R.drawable.ic_logo),
            contentDescription = null,
            modifier = Modifier.size(48.dp),
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun LoginScreenPreview() {
    ProjectTheme {
        LoginScreen(onConfirm = {})
    }
}
```

## Modifier generation

Emit modifiers in a readable, conventional order:
`size/fill` → `padding` → `background/border/clip` → `offset` → interaction.

Use `.dp` / `.sp` extensions; never raw px from Figma without converting (Figma px ≈ dp at 1x design unless project documents otherwise).

## MCP fast path

If `generate_compose_code(file_key, node_id)` is available:
1. Use output as a **draft** only
2. Reconcile with intermediate model: replace hard-coded colors, swap in mapped components, fix asset refs, match package/theme/Preview patterns
3. Discard draft patterns that violate layout-inference rules (e.g. everything is Box+offset)

## Output requirements

- Full Kotlin file content with necessary imports
- ≥1 `@Preview` wrapped in project theme when a theme exists
- No ViewModel / navigation / UI tests unless requested
- Prefer project components and `MaterialTheme` tokens
- Add brief KDoc only for non-obvious mapping decisions

## Deliverables checklist

- [ ] Screen (and components) Kotlin files written to the project
- [ ] Drawable resources for icons/images
- [ ] Theme token additions only if required
- [ ] **Mapping Notes** (tokens, components, assets, approximations)
