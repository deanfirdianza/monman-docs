# `monman` Android Architecture

- **Product:** `monman`
- **Milestone:** `M4`
- **Status:** `Template (Pending)`
- **Workflow Reference:** [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md) (Phase 6) · [milestones.md](../../workpath/milestones.md#m4--vertical-slice--animation-proof)
- **Related Docs:** [design-tokens.md](./design-tokens.md) · [component-spec.md](./component-spec.md) · [screen-spec.md](./screen-spec.md) · [animation-spec.md](./animation-spec.md)

---

## 1. Architecture Principles

1. **Kotlin + Jetpack Compose is the prototype and production runtime.** Avoid WebViews as a substitute for native UI.
2. **Centralized design system:** All styling flows from `core/design-system` (`Theme.kt`, `Color.kt`, `Type.kt`, `Shape.kt`, `Spacing.kt`) mapped 1:1 to [design-tokens.md](./design-tokens.md).
3. **Unidirectional Data Flow (UDF):** Screen/feature state holders (`ViewModel` or state holder classes) expose immutable `UiState` streams; Composables remain stateless and render purely from state + event callbacks.
4. **Right-sized modularity:** Follow the baseline layout below without over-engineering multi-module Gradle overhead if a lightweight package/module split fits the prototype better.

---

## 2. Module & Directory Layout

Target structure aligned with Phase 6 of [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md#phase-6----native-kotlin--compose-implementation):

```text
android-app/
├── app/                         # Application entry point, MainActivity, DI/app wiring, NavHost root
├── core/
│   ├── design-system/           # Theme.kt, Color.kt, Type.kt, Shape.kt, Spacing.kt (1:1 with design-tokens.md)
│   ├── ui-components/           # Reusable token-backed Composables (component-spec.md)
│   ├── navigation/              # Typed routes, NavGraph extensions, transition specs
│   └── animation/               # Rive Compose wrapper, Lottie helpers, shared motion specs
├── feature/
│   ├── <feature-1>/             # Screen Composables, ViewModel, UiState, local prototype repository/fixtures
│   └── <feature-2>/             # Additional approved MVP features from product-brief.md
└── assets/                      # Portable source assets (mirrored/bundled into Android res/assets as needed)
    ├── rive/                    # .riv character/interactive state-machine files
    ├── lottie/                  # .json / .lottie motion files
    ├── svg/                     # Source SVGs (converted to VectorDrawable)
    └── fonts/                   # Licensed font files
```

### Module / Package Adaptation Notes

- **Actual Gradle Module Split:** `<Single app module with core/ & feature/ packages | Multi-module Gradle setup — record actual decision here>`
- **Minimum & Target SDK:** `minSdk = <TBD>`, `targetSdk = <TBD>` (must match [product-brief.md](./product-brief.md))

---

## 3. State Management Architecture

### 3.1 State & Event Contract

| Layer | Responsibility | Rules |
| :--- | :--- | :--- |
| **`UiState` (Immutable Data Class / Sealed Interface)** | Represents all UI states (`loading`, `empty`, `error`, `disabled`, `success`, `populated`) | Single source of truth for screen rendering |
| **`ViewModel` / State Holder** | Holds `StateFlow<UiState>`, handles user intents, coordinates prototype/local data | No Android `Context` or Compose UI references inside state |
| **Stateless Screen Composable** | Renders `UiState`, emits `onAction(UiAction)` callbacks, triggers Rive/Lottie state changes | Zero business logic or hardcoded style values |
| **One-Off Effects (`Channel` / `SharedFlow`)** | Navigation triggers, snackbars, Rive one-shot triggers | Consumed safely via `LaunchedEffect` |

### 3.2 Screen State Holders Index

| Screen ID | State Holder / ViewModel | `UiState` Type | Data Source (Prototype / Local) |
| :--- | :--- | :--- | :--- |
| `<SCR-01>` | `<Screen01ViewModel>` | `<Screen01UiState>` | `<In-memory / Room / DataStore TBD>` |

---

## 4. Navigation Architecture

- **Navigation Library:** `<androidx.navigation:navigation-compose (type-safe routes) | TBD>`
- **Start Destination:** `<TBD — Onboarding vs. Primary route logic>`
- **Back Stack & System Back Rules:** `<Predictable single-top / popUpTo behavior; modal sheet dismissal precedes route pop>`
- **Default Route Transitions:** `<Native Compose enter/exit/pop transitions per animation-spec.md>`

### Route Registry

| Route / Destination | Screen ID | Arguments | Entry Guard / Redirect |
| :--- | :--- | :--- | :--- |
| `<Route01>` | `<SCR-01>` | `<None / arg: Type>` | `<None>` |

---

## 5. Asset & Animation Integration Layer

| Engine | Wrapper / Integration Pattern | Recomposition & Lifecycle Guard |
| :--- | :--- | :--- |
| **Rive** | `<Reusable RiveMascotComposable in core/animation>` | `<Remember controller/view cleanly; sync inputs via SideEffect/LaunchedEffect>` |
| **Lottie** | `<Reusable LottieFeedbackComposable in core/animation>` | `<rememberLottieComposition + animateLottieCompositionAsState>` |
| **Compose** | `<Shared motion specs in core/animation>` | `<Avoid allocating AnimationSpec inside recomposition>` |

---

## 6. Penpot-to-Compose Deviation Log

Record every deliberate difference between approved Penpot designs and native Compose implementation (e.g., platform inset conventions, Material ripple, unsupported Penpot shadow/blend modes).

| Deviation ID | Screen / Component | Penpot Specification | Compose Implementation | Reason / Rationale | Approved By / Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<DEV-01>` | `<TBD>` | `<TBD>` | `<TBD>` | `<Native Android convention / Accessibility / Renderer constraint>` | `<Pending>` |

---

## 7. M4 Definition of Done Checklist

- [ ] Module/package layout and state separation (`ViewModel`/state holder vs. stateless Composables) are documented and reflected in `android-app/`.
- [ ] Centralized theme (`core/design-system`) and reusable components (`core/ui-components`) are wired with zero hardcoded magic styling.
- [ ] Core vertical-slice screen + Rive state machine + Lottie asset build cleanly and run on the Android emulator with clean Logcat.
