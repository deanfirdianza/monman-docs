# `monman` Screen Specification

- **Product:** `monman`
- **Milestone:** `M4`
- **Status:** `Template (Pending)`
- **Workflow Reference:** [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md) (Phase 4) · [milestones.md](../../workpath/milestones.md#m4--vertical-slice--animation-proof)
- **Related Docs:** [screen-inventory.md](./screen-inventory.md) · [component-spec.md](./component-spec.md) · [design-tokens.md](./design-tokens.md) · [animation-spec.md](./animation-spec.md)

> **Gate Rule:** Specify each screen completely here before implementing its UI in Compose. Do not begin full-app implementation before the vertical-slice screen(s) and design system are reviewed.

---

## 1. Screen Specification Index

| Screen ID | Screen Name | Penpot Frame Link / ID | Compose Route / Destination | Spec Status | Implementation Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<SCR-01>` | `<Vertical Slice Core Screen>` | `<TBD>` | `<TBD>` | `Pending` | `Not Started` |
| `<SCR-02>` | `<TBD>` | `<TBD>` | `<TBD>` | `Pending` | `Not Started` |

---

## 2. Per-Screen Specification Template

> Duplicate this entire section for every screen ID listed in [screen-inventory.md](./screen-inventory.md).

### `<SCR-01>` — `<Screen Name>`

- **Purpose:** `<TBD — user goal satisfied by this screen>`
- **Mapped User Flow(s):** `<FLOW-01>` (see [user-flows.md](./user-flows.md))
- **Penpot Frame Reference:** `<File / Page / Frame ID>`
- **Compose Route / Entry:** `<Route class/object & screen Composable>`

#### 2.1 Entry & Exit Navigation

| Direction | Trigger / Source | Target Destination | Transition / Arguments | Back Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **Entry** | `<TBD — e.g., launch / tap CTA on SCR-XX>` | `<SCR-01>` | `<Native Compose transition / args>` | `<N/A>` |
| **Exit (Primary)** | `<TBD — tap primary CTA>` | `<SCR-02>` | `<TBD>` | `<Preserves state / pops?>` |
| **Exit (Secondary / Back)** | `<System Back / Close>` | `<Previous Screen>` | `<Native back transition>` | `<Confirm unsaved changes?>` |

#### 2.2 Layout & Component Hierarchy

```text
<ScreenScaffold>
├── <TopBar / Header Region>
├── <Scrollable / Main Content Region>
│   ├── <CMP-XX: Component Name>
│   └── <CMP-YY: Component Name>
└── <Bottom Bar / Sticky CTA / FAB Region>
```

- **Reusable Components Used:** `<CMP-01, CMP-03, ...>` (from [component-spec.md](./component-spec.md))
- **Token Overrides Allowed:** `None` (use [design-tokens.md](./design-tokens.md) exclusively)

#### 2.3 Content & Sample Data

| UI Element | Sample / Prototype Data | Formatting / Validation Rule | Overflow / Truncation |
| :--- | :--- | :--- | :--- |
| `<Header Title>` | `<TBD>` | `<Max chars / static string resource>` | `<Single line ellipsis>` |
| `<Primary Value / Metric>` | `<TBD>` | `<Locale / tabular numerals if numeric>` | `<Scale or wrap rule>` |
| `<List / Card Row>` | `<TBD>` | `<Realistic prototype fixture count>` | `<2 lines max>` |

#### 2.4 Responsive Behavior & System Insets

- **Window Size / Orientation Support:** `<Portrait baseline; compact/medium width rules>`
- **System Bars (Edge-to-Edge):** `<Status bar padding via WindowInsets.statusBars; navigation bar padding via WindowInsets.navigationBars>`
- **Keyboard / IME Insets:** `<imePadding() behavior; scroll-to-focused input>`
- **Scroll Behavior:** `<LazyColumn / verticalScroll + collapsing bar or pinned CTA>`

#### 2.5 Gestures & Interactive Behaviors

| Interaction Type | Target Element | Gesture / Input | Expected Result |
| :--- | :--- | :--- | :--- |
| **Tap / Click** | `<Element>` | `Single tap` | `<TBD>` |
| **Scroll / Pull** | `<Container>` | `Vertical scroll / pull-to-refresh` | `<TBD>` |
| **Swipe / Drag** | `<Element or N/A>` | `<Horizontal swipe / dismiss>` | `<TBD>` |

#### 2.6 UI States Matrix

| State | Trigger Condition | Visual & Component Behavior | User Action / Recovery CTA |
| :--- | :--- | :--- | :--- |
| `loading` | `<Initial load / async refresh>` | `<Skeleton / Lottie or Compose indicator>` | `<Disabled or cancelable>` |
| `empty` | `<Zero items / fresh state>` | `<Empty illustration/Rive + helper copy>` | `<Primary CTA to create/start>` |
| `error` | `<Failed validation / action failure>` | `<Inline error or error banner/state>` | `<Retry / Edit CTA>` |
| `disabled` | `<Missing prerequisites / submitting>` | `<Disabled CTA styling, guarded clicks>` | `<Helper explanation>` |
| `success` | `<Action completed>` | `<Success feedback / Rive or Lottie cue>` | `<Continue / Dismiss>` |
| `populated` | `<Normal data ready>` | `<Full screen hierarchy rendered>` | `<All interactive actions active>` |

#### 2.7 Accessibility & Touch Targets

- **Touch Targets:** All clickable items verified `>= 48dp x 48dp`.
- **Semantic Headings:** `<List elements marked with semantics { heading() }>`
- **Content Descriptions:** `<Icon-only buttons, images, Rive/Lottie views>`
- **Traversal Order:** `<Logical top-to-bottom TalkBack order>`

#### 2.8 Motion Intent

| Motion ID | What Moves | When (Trigger) | Why (UX Intent) | Implementation Type | Spec Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<MOT-01>` | `<TBD>` | `<TBD>` | `<TBD>` | `<Compose / Rive / Lottie>` | [animation-spec.md](./animation-spec.md) |

---

## 3. M4 / M5 Sign-Off Checklist

- [ ] Vertical-slice core screen is fully specified and approved before implementation (M4).
- [ ] All remaining screens in [screen-inventory.md](./screen-inventory.md) are specified with all states, insets, gestures, accessibility, and motion intent (M5).
