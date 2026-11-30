---
name: penpot-to-compose-engineering
description: Rules for inspecting Penpot designs via MCP, maintaining 1:1 Compose design tokens, building reusable components before screens, native Compose UI/navigation, accessibility, and logging deviations.
scope: design-system-and-ui
trigger: Active when designing in Penpot (M3+), inspecting Penpot via MCP, translating tokens, or writing Jetpack Compose UI code.
---

# Penpot-to-Compose Engineering Rules

Treat Penpot Cloud as the visual design workspace and **Kotlin + Jetpack Compose** as the single native UI runtime. Penpot-to-Compose is **spec translation**, never blind automated code generation.

## 1. Penpot MCP Inspection Rules

1. **Inspect live Penpot sources before coding UI.** Use Penpot MCP tools to read the approved file structure, frames, color/text/spacing tokens, and component variants before writing Compose code.
2. **Respect Penpot Cloud free-tier boundaries.** Verify current free-plan limits (projects, editors, MCP usage) during **M1**/**M3** and avoid workflows that depend on paid-only features.
3. **Never paste reference media as design layers.** Reference screenshots in `reference/` inform `docs/product/design-research.md`; author original components and screens in Penpot.

## 2. Design System & 1:1 Token Parity (`M3`)

1. **Centralize all tokens in Compose.** Map every token in Penpot and `docs/product/design-tokens.md` 1:1 into centralized theme files under `android-app/` (e.g., `Theme.kt`, `Color.kt`, `Type.kt`, `Shape.kt`, `Spacing.kt`).
2. **Zero hardcoded screen styling.** Never scatter raw hex colors, ad-hoc font sizes, arbitrary corner radii, or magic `dp` spacing values inside feature screens. Reference centralized theme tokens exclusively.
3. **Consistent 4dp spacing rhythm.** Follow the documented spacing scale from `docs/product/design-tokens.md` (and light/dark theme mappings if light/dark mode is in scope).

## 3. Reusable Components Before Screens

1. **Build the component foundation first.** Implement and verify reusable base components documented in `docs/product/component-spec.md` before building full feature screens or duplicating card, button, input, or sheet patterns.
2. **Cover all interactive states.** Every base component must support the applicable states defined in `component-spec.md`: `default`, `pressed`, `focused`, `disabled`, `loading`, and `error`.
3. **Separate state from rendering.** Keep business and UI state in a `ViewModel` or state holder (`docs/product/architecture.md`) and pass immutable state + event callbacks into stateless Composables.

## 4. Native Compose Behavior (No WebViews)

1. **Use native Compose APIs for app behavior.** Implement navigation, layout transitions, gestures (swipe, drag, scroll), bottom sheets, dialogs, and state-driven UI with native Jetpack Compose APIs.
2. **No WebViews for native UI.** Never use a `WebView` to render prototype screens, forms, cards, or interactive app flows.
3. **Keep module structure proportional.** Adapt `android-app/` package/module boundaries (`core/design-system`, `core/ui-components`, `core/navigation`, `core/animation`, `feature/*`) to actual prototype complexity—do not over-engineer modules for a small scope.

## 5. Accessibility, Touch Targets, & Insets

1. **Minimum `48dp` touch targets.** Every interactive element (buttons, icon buttons, list rows, chips, toggles) must meet or exceed `48dp × 48dp` clickable bounds.
2. **Explicit accessibility semantics.** Provide meaningful `contentDescription` values for non-decorative icons/media, semantic headings, state descriptions (e.g., selected, expanded, error), and proper semantic grouping for screen readers.
3. **Edge-to-edge & keyboard insets.** Respect system-bar (`statusBars`, `navigationBars`) and software keyboard (`ime`) insets cleanly across target viewport sizes per `docs/product/screen-spec.md`.

## 6. Handling Unsupported Features & Deviations

- **Report unsupported Penpot features.** If a Penpot blend mode, shadow, mask, or layout effect does not map cleanly or performantly to Compose, flag it early and propose an idiomatic native Compose alternative.
- **Log deliberate deviations.** Record any approved visual or behavioral difference between the Penpot design and the Jetpack Compose implementation—along with rationale—in `docs/product/qa-checklist.md`.
