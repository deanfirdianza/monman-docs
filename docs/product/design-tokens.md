# `monman` Design Tokens

- **Product:** `monman`
- **Milestone:** `M3`
- **Status:** `Template (Pending)`
- **Workflow Reference:** [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md) (Phase 3) · [milestones.md](../../workpath/milestones.md#m3--design-system--token-sync)
- **Related Docs:** [design-research.md](./design-research.md) · [component-spec.md](./component-spec.md) · [architecture.md](./architecture.md)

> **1:1 Parity Rule:** Every token defined in the Penpot design library must appear in this document and map 1:1 to centralized Jetpack Compose theme files (`Theme.kt`, `Color.kt`, `Type.kt`, `Shape.kt`, `Spacing.kt`). Zero hardcoded magic values in UI components.

---

## 1. Color Tokens

### 1.1 Semantic Color Palette

| Penpot Token | Semantic Role | Light Value | Dark Value (if in scope) | Compose Theme Property |
| :--- | :--- | :--- | :--- | :--- |
| `<color.primary>` | `<Primary brand / key action>` | `<#RRGGBB>` | `<#RRGGBB / N/A>` | `<MaterialTheme.colorScheme.primary>` |
| `<color.onPrimary>` | `<Content on primary>` | `<#RRGGBB>` | `<#RRGGBB / N/A>` | `<MaterialTheme.colorScheme.onPrimary>` |
| `<color.secondary>` | `<Secondary accent>` | `<#RRGGBB>` | `<#RRGGBB / N/A>` | `<MaterialTheme.colorScheme.secondary>` |
| `<color.background>` | `<App canvas background>` | `<#RRGGBB>` | `<#RRGGBB / N/A>` | `<MaterialTheme.colorScheme.background>` |
| `<color.surface>` | `<Default card / sheet surface>` | `<#RRGGBB>` | `<#RRGGBB / N/A>` | `<MaterialTheme.colorScheme.surface>` |
| `<color.surfaceVariant>` | `<Elevated / grouped surface>` | `<#RRGGBB>` | `<#RRGGBB / N/A>` | `<MaterialTheme.colorScheme.surfaceVariant>` |
| `<color.text.primary>` | `<Primary body / heading text>` | `<#RRGGBB>` | `<#RRGGBB / N/A>` | `<MaterialTheme.colorScheme.onSurface>` |
| `<color.text.secondary>` | `<Supporting / caption text>` | `<#RRGGBB>` | `<#RRGGBB / N/A>` | `<MaterialTheme.colorScheme.onSurfaceVariant>` |
| `<color.outline>` | `<Borders / dividers>` | `<#RRGGBB>` | `<#RRGGBB / N/A>` | `<MaterialTheme.colorScheme.outline>` |
| `<color.error>` | `<Error / destructive state>` | `<#RRGGBB>` | `<#RRGGBB / N/A>` | `<MaterialTheme.colorScheme.error>` |
| `<color.success>` | `<Success / positive feedback>` | `<#RRGGBB>` | `<#RRGGBB / N/A>` | `<MonmanColors.success>` |
| `<color.warning>` | `<Warning / caution state>` | `<#RRGGBB>` | `<#RRGGBB / N/A>` | `<MonmanColors.warning>` |

---

## 2. Typography Scale & Text Styles

| Penpot Token | Value (`Font / Weight / Size / LineHeight / LetterSpacing`) | Usage Role | Compose Theme Property |
| :--- | :--- | :--- | :--- |
| `<typography.displayLarge>` | `<Family / Weight / __sp / __sp / __em>` | `<TBD>` | `<MaterialTheme.typography.displayLarge>` |
| `<typography.headlineMedium>` | `<Family / Weight / __sp / __sp / __em>` | `<Screen titles>` | `<MaterialTheme.typography.headlineMedium>` |
| `<typography.titleLarge>` | `<Family / Weight / __sp / __sp / __em>` | `<Section headers / top bar>` | `<MaterialTheme.typography.titleLarge>` |
| `<typography.titleMedium>` | `<Family / Weight / __sp / __sp / __em>` | `<Card titles>` | `<MaterialTheme.typography.titleMedium>` |
| `<typography.bodyLarge>` | `<Family / Weight / __sp / __sp / __em>` | `<Primary body copy>` | `<MaterialTheme.typography.bodyLarge>` |
| `<typography.bodyMedium>` | `<Family / Weight / __sp / __sp / __em>` | `<Secondary body copy>` | `<MaterialTheme.typography.bodyMedium>` |
| `<typography.labelLarge>` | `<Family / Weight / __sp / __sp / __em>` | `<Button / CTA labels>` | `<MaterialTheme.typography.labelLarge>` |
| `<typography.labelSmall>` | `<Family / Weight / __sp / __sp / __em>` | `<Captions / metadata>` | `<MaterialTheme.typography.labelSmall>` |

---

## 3. Spacing Scale (4dp Grid)

| Penpot Token | Value | Usage Guidance | Compose Theme Property |
| :--- | :--- | :--- | :--- |
| `<spacing.1>` | `4dp` | `<Tight inline gap / micro spacing>` | `<MonmanSpacing.xs / 4.dp>` |
| `<spacing.2>` | `8dp` | `<Related element spacing>` | `<MonmanSpacing.sm / 8.dp>` |
| `<spacing.3>` | `12dp` | `<Compact component padding>` | `<MonmanSpacing.md / 12.dp>` |
| `<spacing.4>` | `16dp` | `<Standard screen/card padding>` | `<MonmanSpacing.lg / 16.dp>` |
| `<spacing.6>` | `24dp` | `<Section separation>` | `<MonmanSpacing.xl / 24.dp>` |
| `<spacing.8>` | `32dp` | `<Major layout block spacing>` | `<MonmanSpacing.xxl / 32.dp>` |

---

## 4. Corner Radius Scale

| Penpot Token | Value | Usage Guidance | Compose Theme Property |
| :--- | :--- | :--- | :--- |
| `<radius.small>` | `<__dp>` | `<Chips, small inputs, badges>` | `<MaterialTheme.shapes.small>` |
| `<radius.medium>` | `<__dp>` | `<Cards, standard buttons>` | `<MaterialTheme.shapes.medium>` |
| `<radius.large>` | `<__dp>` | `<Bottom sheets, modal containers>` | `<MaterialTheme.shapes.large>` |
| `<radius.full>` | `<50% / CircleShape>` | `<Pills, avatars, FABs>` | `<CircleShape>` |

---

## 5. Elevation & Shadow Rules

| Penpot Token | Value (`dp` / Shadow Spec) | Surface Layer / Usage | Compose Theme Property |
| :--- | :--- | :--- | :--- |
| `<elevation.none>` | `0dp` | `<Flat / background surface>` | `<MonmanElevation.none / 0.dp>` |
| `<elevation.level1>` | `<__dp>` | `<Default cards, list containers>` | `<MonmanElevation.level1>` |
| `<elevation.level2>` | `<__dp>` | `<Sticky bars, floating controls>` | `<MonmanElevation.level2>` |
| `<elevation.level3>` | `<__dp>` | `<Dialogs, modal sheets>` | `<MonmanElevation.level3>` |

---

## 6. Icon Conventions

| Convention | Specification |
| :--- | :--- |
| **Icon Family** | `<TBD — recorded in asset-manifest.md>` |
| **Grid & Stroke** | `<24dp canvas / __dp stroke / optical padding>` |
| **Color / Tint Binding** | `<Always bound to color.text.* or color.primary tokens>` |

---

## 7. Light / Dark Theme Rules

- **Theme Scope for MVP:** `<Light only | Light + Dark (TBD)>`
- **Contrast Requirements:** `<WCAG AA >= 4.5:1 for body text, >= 3:1 for large text and UI controls>`
- **Surface Adaptation Rule:** `<TBD — tonal elevation vs. border contrast rules>`
- **System Bars Rule:** `<Edge-to-edge status/navigation bar icon appearance per theme>`

---

## 8. Penpot-to-Compose Parity Verification Log

| Check Date | Penpot Library Version / File ID | Compose Theme Files Verified | Discrepancies Found | Status |
| :--- | :--- | :--- | :--- | :--- |
| `<YYYY-MM-DD>` | `<TBD>` | `<Theme.kt, Color.kt, Type.kt, Shape.kt, Spacing.kt>` | `<None / Notes>` | `Pending` |

---

## 9. M3 Definition of Done Checklist

- [ ] Penpot design library defines color, typography, 4dp spacing, corner-radius, elevation/shadow, icon conventions, and theme rules.
- [ ] Every token row above contains concrete approved values (no remaining `<TBD>` placeholders).
- [ ] Kotlin Compose theme files map 1:1 to every token listed above with zero hardcoded magic values in UI components.
- [ ] At least one token-backed Compose component renders cleanly and passes `./gradlew assembleDebug`.
