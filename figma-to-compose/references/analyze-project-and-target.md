## 1. Project health & build validation

Before generating UI, confirm the destination Android project is usable.

- **Integrity check:** Prefer verifying Gradle sync / build succeeds when tools allow it.
- **Error resolution:** If sync/build already fails, report and fix blockers first. Do not proceed with Figma codegen until a stable baseline exists (unless the user only wants draft Kotlin files with no project integration).

## 2. Compose presence & consistency

Scan for existing `@Composable` usage and align with project style.

- **Pattern identification:** Naming (`*Screen`, `*Content`, `*Item`), file layout (`ui/`, `feature/`, `presentation/`), state hoisting, Preview conventions.
- **Theming review:** Locate `MaterialTheme`, custom `AppTheme`, or design-system theme wrappers.
- **Reuse constraint:** If a Compose theme already exists, **do not** create a parallel theme. Extend existing color/type/dimen tokens only as needed for this Figma target.

## 3. Design system & infrastructure audit

Classify the design system: Material 2, Material 3, or custom.

- **Compose tokens:** `Color.kt`, `Type.kt`, `Shape.kt`, `Dimens.kt`, theme modules.
- **XML resources (if hybrid):** `colors.xml`, `dimens.xml`, `styles.xml` — map only when Compose tokens are missing and project still relies on resources.
- **Hybrid vs Compose-only:** Prefer Compose APIs (`MaterialTheme.colorScheme`, `typography`) over `colorResource` unless the project standard is resources-backed.

## 4. Target surface analysis

Document what the generated composable must provide:

- **Inputs:** Text content, image/icon refs, click callbacks, optional UI state params.
- **Styling:** Colors, type roles, corner radii, elevations referenced by the Figma tree.
- **Resources:** Existing drawables/strings to reuse vs new assets from Figma.
- **Layout logic:** Auto Layout direction/spacing vs absolute layers; Mobile vs TV / large-screen needs.

## 5. Architectural & non-UI analysis

Understand host environment for optional integration (Step 10).

- **State management:** ViewModel / Flow patterns (do not invent ViewModels unless asked).
- **DI:** Hilt / Koin / manual — only relevant if wiring into an existing screen.
- **Navigation:** Note graph/entry points; wire only if the user requests.

Unless the user explicitly asks, **do not** change non-UI architecture beyond the minimum needed to compile and Preview the new composables.

***

> **Pro-tip:** Always prioritize existing infrastructure over default templates. If the project has custom spacing, colors, or button wrappers, generated Compose must use those.
