# `monman` Animation & Motion Specification

- **Product:** `monman`
- **Milestone:** `M4`
- **Status:** `Template (Pending)`
- **Workflow Reference:** [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md) (Sections 3–4, Phase 4 & Phase 5) · [milestones.md](../../workpath/milestones.md#m4--vertical-slice--animation-proof)
- **Related Docs:** [screen-spec.md](./screen-spec.md) · [asset-manifest.md](./asset-manifest.md) · [architecture.md](./architecture.md)

---

## 1. Animation Portability Strategy

| Requirement | Implementation Engine | Rationale & Expectation |
| :--- | :--- | :--- |
| Interactive character / mascot with expressions & states | **Rive (`.riv`)** | Portable `.riv` state machine driven by Compose state inputs |
| Loading, success, empty-state, or decorative motion | **Lottie (`.json` / `.lottie`)** | Portable reusable motion asset; verify Android renderer early |
| Screen transitions & route navigation | **Native Jetpack Compose** | `NavHost` / `AnimatedContent` native Android transitions |
| Layout / content / state changes | **Native Jetpack Compose** | `AnimatedVisibility`, `animateContentSize`, `animate*AsState` |
| Swipe, drag, pull-to-refresh gestures | **Native Jetpack Compose** | Native Compose gesture modifiers and physics |
| Complex custom visual effects | **Evaluate per case** | Prefer native Compose `Canvas` / shaders if portability fails |

---

## 2. Motion Intent Master Table

| Motion ID | Screen / Component | Trigger | What Moves | Why (Intent) | Engine (`Rive` / `Lottie` / `Compose`) | Duration / Physics | Reduced-Motion Behavior |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<MOT-01>` | `<SCR-01 / Mascot>` | `<State change / tap>` | `<Character expression/pose>` | `<Provide emotional / state feedback>` | `Rive` | `<State machine>` | `<Snap to target static pose>` |
| `<MOT-02>` | `<SCR-01 / Feedback>` | `<Async loading or success>` | `<Status indicator>` | `<Confirm progress or completion>` | `Lottie` | `<__ms / loop policy>` | `<Static final/accessible frame>` |
| `<MOT-03>` | `<SCR-01 -> SCR-02>` | `<Navigation>` | `<Screen container>` | `<Spatial continuity>` | `Compose` | `<__ms / easing>` | `<Crossfade / instant>` |

---

## 3. Rive State Machine Contracts

> Document every `.riv` file registered in [asset-manifest.md](./asset-manifest.md). Never guess input or state names in Kotlin—verify exact spelling against the `.riv` export.

### `<ASSET-RIV-01>` — `<Character / Interactive Asset Name>`

- **Asset Manifest ID:** `<ASSET-RIV-01>` (see [asset-manifest.md](./asset-manifest.md))
- **File Path:** `assets/rive/<filename>.riv`
- **Artboard Name:** `<ArtboardName>`
- **State Machine Name:** `<StateMachineName>`
- **Default State:** `<Idle>`

#### 3.1 Inputs

| Input Name | Data Type (`Boolean` / `Number` / `Trigger`) | Default Value | Driven By (Compose / ViewModel State) |
| :--- | :--- | :--- | :--- |
| `<isLoading>` | `Boolean` | `false` | `<UiState.isLoading>` |
| `<moodLevel>` | `Number` | `0` | `<UiState.moodScore>` |
| `<onSuccess>` | `Trigger` | `N/A` | `<UiEvent.ActionSucceeded>` |

#### 3.2 Triggers & Rive Events

| Name | Direction (`App -> Rive` / `Rive -> App`) | Meaning / Payload | Compose Handler |
| :--- | :--- | :--- | :--- |
| `<onSuccess>` | `App -> Rive` | `<Play celebration transition>` | `<LaunchedEffect on event>` |
| `<onIntroComplete>` | `Rive -> App` | `<Rive timeline event fired>` | `<Optional callback>` |

#### 3.3 State Transitions & Expected Behavior

| From State | Condition / Input | To State | Expected Visual Behavior |
| :--- | :--- | :--- | :--- |
| `<Idle>` | `<isLoading == true>` | `<Thinking>` | `<TBD>` |
| `<Thinking>` | `<onSuccess fired>` | `<Happy>` | `<TBD>` |
| `<Any>` | `<error state>` | `<Alert>` | `<TBD>` |

#### 3.4 Android Runtime Integration Notes

- **Rive Android Version:** `<Recorded in asset-manifest.md>`
- **Lifecycle & Disposal:** `<Bind cleanly to AndroidView / lifecycle; avoid recreating RiveAnimationView on recomposition>`
- **Fallback Policy:** `<Never silently replace with a static image; log and escalate unsupported Rive features>`

---

## 4. Lottie / dotLottie Motion Specifications

| Asset ID | File Path | Screen / Component | Play / Loop Policy | Speed / Progress Binding | Renderer Compatibility Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<ASSET-LOT-01>` | `assets/lottie/<filename>.json` | `<SCR-01 / StateView>` | `<Play once / Loop while loading>` | `<1.0f / LottieAnimationState>` | `<Tested on Android Lottie v__ — zero unsupported masks/mattes>` |

---

## 5. Native Compose Animation Specifications

| Motion ID | Scope (`Navigation` / `Layout` / `Gesture`) | Compose API | AnimationSpec (`spring` / `tween`) | Interruption & State Notes |
| :--- | :--- | :--- | :--- | :--- |
| `<MOT-03>` | `Navigation` | `<AnimatedContent / NavHost>` | `<tween(__ms, FastOutSlowInEasing)>` | `<Matches system back gesture>` |
| `<MOT-04>` | `Layout` | `<AnimatedVisibility / animateContentSize>` | `<spring(dampingRatio = ..., stiffness = ...)>` | `<Avoid expensive per-frame allocations>` |

---

## 6. M4 / M5 Sign-Off Checklist

- [ ] Every motion in [screen-spec.md](./screen-spec.md) is classified as Rive, Lottie, or native Compose.
- [ ] Rive state machine artboard, inputs, triggers/events, and default states match the exported `.riv` file 1:1.
- [ ] At least one Rive state machine proof and one Lottie asset proof are verified running cleanly on the Android emulator (M4).
