## Purpose

Layout inference is the hardest part of Figma → Compose (~70% of quality). Prefer
Auto Layout semantics; use absolute positioning only when necessary.

## Priority order

```
Auto Layout  →  Column / Row (+ spacedBy, padding, weight)
Absolute / overlap  →  Box + offset (or Alignment)
```

Never default an Auto Layout frame to `Box` + hardcoded `offset` for every child.

## Auto Layout → Compose

### Vertical

```
layoutMode: VERTICAL  →  Column(
  verticalArrangement = Arrangement.spacedBy(itemSpacing.dp),
  horizontalAlignment = <counterAxis>,
)
```

### Horizontal

```
layoutMode: HORIZONTAL  →  Row(
  horizontalArrangement = Arrangement.spacedBy(itemSpacing.dp),
  verticalAlignment = <counterAxis>,
)
```

### Padding & gap

| Figma | Compose |
|-------|---------|
| padding 20 (all) | `Modifier.padding(20.dp)` |
| asymmetric padding | `Modifier.padding(start, top, end, bottom)` |
| itemSpacing / gap 16 | `Arrangement.spacedBy(16.dp)` |

Prefer parent `spacedBy` over inserting `Spacer(Modifier.height(16.dp))` between every child when gaps are uniform.

### Alignment & growth

| Figma | Compose |
|-------|---------|
| primaryAxisAlignItems: SPACE_BETWEEN | `Arrangement.SpaceBetween` (and drop redundant spacedBy if conflicting) |
| counterAxisAlignItems: CENTER | `Alignment.CenterHorizontally` / `CenterVertically` |
| layoutGrow: 1 | `Modifier.weight(1f)` inside Row/Column |
| layoutAlign: STRETCH | `Modifier.fillMaxWidth()` / `fillMaxHeight()` as appropriate |
| fixed width/height | `Modifier.size` / `width` / `height` |
| HUG contents | omit fill; size wraps content |

## Absolute layout

When `layoutMode` is NONE / children have explicit `x,y` relative to parent and
overlap (or cannot be ordered as a single axis stack):

```kotlin
Box {
    Child(Modifier = Modifier.offset(x.dp, y.dp))
}
```

Rules:
- Convert coordinates relative to parent, not page absolute.
- Prefer `Modifier.align(Alignment.*)` over offset when the child is pinned to edges/center.
- Do **not** mass-convert every sibling to offset if a Column/Row would match visual order and spacing within tolerance (~2dp).

## Required optimizations

1. **Merge wrappers:** Single-child Column/Row/Box with no padding/arrangement/background → unwrap into parent.
2. **Drop empty containers:** Zero-size or invisible groups with no fill/stroke/effect/children of value.
3. **Collapse spacing:** Uniform gaps → parent `spacedBy`; fold duplicate outer paddings carefully (don't double-count).
4. **Extract repeats:** Identical subtrees (list rows, chip groups) → one reusable `@Composable` + calls.
5. **Background frames:** Frame whose only job is fill + corner radius + one child → apply background/clip on the child or a single Box; avoid nested empty shells.
6. **Text + icon rows:** Common pattern → `Row(verticalAlignment = CenterVertically, spacedBy)` not absolute icon placement.

## Mobile vs TV / large screen

- **Mobile:** denser padding; prefer scroll (`verticalScroll` / `LazyColumn`) when frame height exceeds typical phone viewport and content is a list/stack.
- **TV / leanback:** larger touch targets / focus; prefer existing TV theme components when project is Android TV; do not invent Focus APIs unless the project already uses them.
- **Adaptive:** only introduce `WindowSizeClass` / pane layouts if the Figma file or user request includes multi-breakpoint frames.

## Output checklist

- [ ] Every Auto Layout frame mapped to Column/Row (not Box+offset)
- [ ] Absolute used only for true overlap / freeform
- [ ] No redundant single-child wrappers
- [ ] Gaps expressed as `spacedBy` or intentional Spacers
- [ ] Repeated UI extracted when ≥2 identical blocks
