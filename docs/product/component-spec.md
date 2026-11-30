# `monman` Component Specification

- **Product:** `monman`
- **Milestone:** `M3`
- **Status:** `Template (Pending)`
- **Workflow Reference:** [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md) (Phase 3 & Phase 6) · [milestones.md](../../workpath/milestones.md#m3--design-system--token-sync)
- **Related Docs:** [design-tokens.md](./design-tokens.md) · [screen-spec.md](./screen-spec.md) · [architecture.md](./architecture.md)

> **Reuse Rule:** Build and verify shared components here before implementing full screens. Every interactive component must enforce a minimum `48dp x 48dp` touch target, token-only styling, and full accessibility semantics.

---

## 1. Component Index

| Component ID | Component Name | Category | Penpot Component Name | Compose Composable Name | Module / Package | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<CMP-01>` | `<Primary Button>` | `Actions` | `<TBD>` | `<MonmanPrimaryButton>` | `<core/ui-components>` | `Pending` |
| `<CMP-02>` | `<Input Field>` | `Inputs` | `<TBD>` | `<MonmanTextField>` | `<core/ui-components>` | `Pending` |
| `<CMP-03>` | `<Summary / Content Card>` | `Containers` | `<TBD>` | `<MonmanCard>` | `<core/ui-components>` | `Pending` |
| `<CMP-04>` | `<State View (Loading / Empty / Error)>` | `Feedback` | `<TBD>` | `<MonmanStateView>` | `<core/ui-components>` | `Pending` |

---

## 2. Global Component Standards

- **Token Usage:** Bind all colors, typography, spacing, radii, and elevations exclusively via [design-tokens.md](./design-tokens.md) properties.
- **Minimum Touch Target:** Every clickable/tappable control must provide at least `48dp x 48dp` hit area (visual bounds may be smaller only when padded with touch target expansion).
- **Mandatory Interactive States:** Document and implement `default`, `pressed`, `focused`, `disabled`, `loading`, and `error` where applicable.
- **Accessibility Semantics:** Define `contentDescription`, semantic `Role`, `stateDescription`, and merge/traversal rules.

---

## 3. Component Specification Template

> Duplicate this section for each reusable component in the Component Index above.

### `<CMP-01>` — `<Component Name>`

- **Penpot Component:** `<Penpot Component / Variant Set Name>`
- **Compose Composable Name:** `<ComposableFunctionName>`
- **Module / Package:** `<core/ui-components/...>`
- **Purpose & Usage:** `<TBD — when to use and when not to use>`

#### 3.1 Anatomy & Slots

| Slot / Part | Required? | Content Type | Token Bindings (from `design-tokens.md`) |
| :--- | :--- | :--- | :--- |
| `<Container>` | `Yes` | `<Surface / Shape>` | `<color.*, radius.*, elevation.*>` |
| `<Leading Icon / Media>` | `Optional` | `<Vector / Icon / Rive>` | `<spacing.*, color.*>` |
| `<Label / Primary Text>` | `Yes` | `<Text>` | `<typography.*, color.text.*>` |
| `<Supporting / Error Text>` | `Optional` | `<Text>` | `<typography.*, color.error>` |

#### 3.2 Variants

| Variant Name | Purpose | Layout / Visual Difference | Compose Parameter |
| :--- | :--- | :--- | :--- |
| `<Primary>` | `<TBD>` | `<TBD>` | `<variant = ...>` |
| `<Secondary>` | `<TBD>` | `<TBD>` | `<variant = ...>` |

#### 3.3 States Matrix

| State | Visual & Token Behavior | Motion / Feedback | Interaction Allowed? |
| :--- | :--- | :--- | :--- |
| `default` | `<TBD>` | `<None>` | `Yes` |
| `pressed` | `<TBD — ripple / scale / tint>` | `<Native Compose ripple / spring>` | `Yes` |
| `focused` | `<TBD — focus ring / outline>` | `<Immediate>` | `Yes` |
| `disabled` | `<TBD — reduced alpha / muted token>` | `<None>` | `No` |
| `loading` | `<TBD — indicator slot, fixed width>` | `<Lottie or Compose indicator>` | `No (guarded)` |
| `error` | `<TBD — error border / message slot>` | `<TBD>` | `Yes (corrective)` |

#### 3.4 Touch Target & Layout Constraints

- **Minimum Touch Target:** `48dp x 48dp` (`<confirmed / padded method>`)
- **Min / Max Width & Height:** `<TBD>`
- **Text Overflow / Wrapping:** `<maxLines / ellipsis rules>`

#### 3.5 Accessibility Semantics

- **`contentDescription`:** `<TBD — dynamic or parameter-driven>`
- **Semantic `Role`:** `<Button / Tab / Checkbox / etc.>`
- **`stateDescription`:** `<TBD — e.g., loading, selected, error>`
- **Focus & Keyboard Order:** `<TBD>`

---

## 4. M3 Definition of Done Checklist

- [ ] Every reusable component needed for MVP screens is specified above (anatomy, variants, states, tokens, `48dp` target, semantics).
- [ ] Penpot component library matches these variants and token bindings.
- [ ] Base Compose components exist under `core/ui-components` with `@Preview` coverage and pass `./gradlew assembleDebug`.
