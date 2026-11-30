# Android-First AI Design-to-Prototype Workflow

> **Goal:** Build polished, interactive mobile-app prototypes with a
> zero-software-subscription budget, while keeping the implementation
> directly reusable for a production Android app built with **Kotlin +
> Jetpack Compose**.

## 1. Core principles

1.  **Jetpack Compose is the prototype runtime.** Do not build a
    throwaway HTML/React prototype and plan to rewrite it in Kotlin
    later.
2.  **Penpot is the design workspace.** It is the source for layouts,
    visual direction, components, and design tokens.
3.  **Portable assets stay portable.** Prefer `.riv` for interactive
    character animations and Lottie JSON/dotLottie for supported
    reusable motion assets.
4.  **Use native Compose for app behavior.** Navigation, layout
    transitions, gestures, bottom sheets, and state-driven UI should
    generally use native Compose APIs.
5.  **Keep one source of truth.** Design tokens, component
    specifications, asset manifests, and interaction contracts should be
    documented and version-controlled.
6.  **AI output is not done when it renders.** Every screen must be
    reviewed in an emulator and tested for real interactions.
7.  **Zero-budget first.** Use free tiers and open-source tools.
    Re-check plan limits, export restrictions, attribution, and asset
    licences before depending on a service.

## 2. Target toolchain

  -----------------------------------------------------------------------
  Area                    Primary tool            Purpose
  ----------------------- ----------------------- -----------------------
  UI design               Penpot Cloud            Screens, components,
                                                  design tokens,
                                                  prototypes

  Design-to-agent         Penpot MCP              Let the local AI agent
  connection                                      inspect and work with
                                                  Penpot

  UI inspiration          Mobbin free access and  Study real-world UI
                          public references       patterns

  SVG editing             Inkscape                Create and refine
                                                  vector assets

  Interactive characters  Rive                    Character animation and
                                                  state machines

  Reusable motion assets  Lottie / dotLottie      Loading, success,
                                                  empty-state, and
                                                  decorative animation

  Android implementation  Kotlin + Jetpack        Actual prototype and
                          Compose                 eventual production UI

  Android IDE / runtime   Android Studio          Gradle builds, Compose
                                                  Preview, emulator,
                                                  Logcat

  UI tests                Compose UI Test         Composable-level
                                                  interaction and
                                                  semantics tests

  E2E tests               Maestro                 User-flow tests on
                                                  Android
                                                  devices/emulators

  AI orchestration        Existing local agent    Research, design,
                          (Hermes / Antigravity)  implementation, review,
                                                  and iteration

  Version control         Git                     Track source, specs,
                                                  and assets
  -----------------------------------------------------------------------

### Tool-selection notes

-   Start with **Penpot Cloud**, not self-hosting. Avoid server
    maintenance until there is a concrete need.
-   Penpot Cloud and its MCP availability/limits may change. Verify the
    current official MCP setup and account requirements before
    configuring it.
-   Rive has plan-dependent authoring/export/runtime terms. Verify the
    current free-plan restrictions and any required attribution or
    splash screen before using it in a distributable app.
-   Lottie compatibility depends on the animation features and the
    Android renderer. Test exported files on Android early.
-   Use only assets whose licences permit the intended use. Keep a
    licence/source note for downloaded illustrations, icons, fonts, and
    animations.
-   Do not assume every Penpot design element can be converted
    automatically into Compose. The agent should translate design
    specifications into native components.

## 3. End-to-end workflow

### Phase 1 --- Product definition

Before designing screens, produce:

-   Product brief
-   Target user and primary problem
-   Main user journeys
-   Feature list and MVP boundary
-   Screen inventory
-   Functional requirements
-   Interaction and state requirements
-   Non-functional requirements (accessibility, performance, supported
    Android versions)

**Deliverable:** `docs/product-brief.md`

Do not ask the design agent to generate every screen from a vague
one-line prompt. Establish the product flow first.

### Phase 2 --- UI research

Collect references from real applications and public design sources.

Research:

-   Navigation patterns
-   Screen composition and information hierarchy
-   Typography and spacing
-   Cards, forms, charts, and data visualisation
-   Empty, loading, error, and success states
-   Motion and interaction references

Record the source and what should be learned from it. Use references as
inspiration, not as assets to copy wholesale.

**Deliverable:** `docs/design-research.md`

### Phase 3 --- Design system in Penpot

Define the visual foundation before producing all screens.

Create:

-   Color tokens
-   Typography scale and text styles
-   Spacing scale (prefer a consistent 4dp-based scale)
-   Corner-radius scale
-   Elevation/shadow rules
-   Icon conventions
-   Component variants and states
-   Light/dark theme rules, if required

Example token names:

``` text
color.primary
color.background
color.surface
color.text.primary
color.text.secondary
spacing.1
spacing.2
spacing.3
radius.small
radius.medium
radius.large
typography.titleLarge
typography.bodyMedium
```

Values above are naming examples, not a prescribed visual theme.

**Deliverables:** - Penpot design library - `docs/design-tokens.md` - A
mapping from Penpot tokens to Kotlin Compose theme values

### Phase 4 --- Screen design

Design one user journey or screen group at a time.

For each screen, specify:

-   Purpose and entry/exit navigation
-   Layout and component hierarchy
-   Content and sample data
-   Responsive behavior and system insets
-   Click, swipe, drag, and scroll behavior
-   Loading, empty, error, disabled, and success states
-   Accessibility labels and touch-target expectations
-   Motion intent (what moves, when, and why)

**Deliverable:** approved Penpot screens plus `docs/screen-spec.md`.

Do not begin implementation of the entire app before the core screens
and design system have been reviewed.

### Phase 5 --- Asset and animation production

Use the right format for each job.

  -----------------------------------------------------------------------
  Asset type              Preferred format/tool   Guidance
  ----------------------- ----------------------- -----------------------
  Interactive mascot /    Rive `.riv`             Define state machines,
  character                                       inputs, triggers, and
                                                  events

  Loading / success /     Lottie JSON or          Validate Android
  decorative motion       dotLottie               renderer compatibility

  Static illustrations    SVG / Android           Convert or adapt SVGs
                          VectorDrawable          for Android as needed

  Icons                   Consistent icon family  Avoid mixing unrelated
                          / vector assets         visual styles

  Fonts                   Licensed font files     Include licence and
                                                  font weights
  -----------------------------------------------------------------------

For each Rive file, document:

-   File name
-   Artboard name
-   State machine name
-   Inputs and their types
-   Trigger/event names
-   Default state
-   Expected behavior for each state
-   Android runtime integration notes

For each Lottie asset, document its source, licence, intended use, and
tested renderer/version.

**Deliverables:** version-controlled assets and
`docs/asset-manifest.md`.

### Phase 6 --- Native Kotlin + Compose implementation

Implement the prototype directly in the Android project.

Recommended initial structure:

``` text
android-app/
├── app/
├── core/
│   ├── design-system/
│   ├── ui-components/
│   ├── navigation/
│   └── animation/
├── feature/
│   ├── onboarding/
│   ├── dashboard/
│   ├── transaction/
│   └── profile/
├── assets/
│   ├── rive/
│   ├── lottie/
│   ├── svg/
│   └── fonts/
├── docs/
└── .agents/
    └── skills/
```

Adapt module boundaries to the actual project size. Do not create a
complex multi-module architecture for a tiny prototype unless there is a
reason.

Implementation rules:

1.  Map design tokens into a central Compose theme.
2.  Build reusable components before duplicating patterns across
    screens.
3.  Keep business/UI state separate from visual rendering where
    practical.
4.  Use native Compose for navigation, layout, gestures, and
    state-driven transitions.
5.  Integrate Rive and Lottie through Android-compatible runtimes.
6.  Avoid WebViews as a substitute for native UI.
7.  Avoid hardcoded styling scattered across individual screens.
8.  Include accessibility semantics and sensible touch targets.
9.  Keep animation work efficient; avoid unnecessary recomposition and
    expensive per-frame work.
10. Record any deliberate differences between Penpot and the implemented
    UI.

**Deliverable:** runnable Android prototype source.

### Phase 7 --- Visual QA and interaction testing

Use a repeatable loop:

1.  Build the app with Gradle.
2.  Launch it in an Android emulator.
3.  Capture screenshots at agreed device sizes/densities.
4.  Compare screenshots with the approved Penpot designs.
5.  Fix layout, typography, color, spacing, insets, and asset issues.
6.  Test navigation, gestures, forms, keyboard behavior, and animation
    states.
7.  Run Compose UI tests and relevant Maestro flows.
8.  Repeat until acceptance criteria pass.

Test at minimum:

-   Initial and returning-user flows
-   Main navigation
-   Primary and secondary actions
-   Form validation
-   Loading, empty, error, and success states
-   Back navigation
-   Keyboard and system-bar insets
-   Animation state changes
-   Screen rotation or supported window sizes, if in scope
-   Accessibility labels and touch targets

**Deliverable:** `docs/qa-checklist.md` and a tested APK.

## 4. Animation portability strategy

Not every animation should be portable in the same way.

  -----------------------------------------------------------------------
  Requirement             Preferred               Migration expectation
                          implementation          
  ----------------------- ----------------------- -----------------------
  Character with multiple Rive                    Reuse `.riv` in
  expressions/states                              prototype and Android

  Small decorative        Lottie                  Reuse supported
  animation                                       JSON/dotLottie asset

  Screen transition       Compose Animation       Implement directly in
                                                  native prototype

  Animated layout/content Compose Animation       Implement directly in
  change                                          native prototype

  Swipe/drag interaction  Compose gestures        Implement directly in
                                                  native prototype

  Complex custom visual   Evaluate per case       May need a native
  effect                                          Compose implementation
  -----------------------------------------------------------------------

**Important:** "Portable" does not mean every animation exports
perfectly. Validate the exact asset and runtime on Android early. Keep
source files and document renderer limitations.

## 5. AI agent responsibilities

Use one orchestrator to coordinate work. Skills describe repeatable
specialist workflows; they do not require creating a separate agent for
every skill.

Suggested skills:

  -----------------------------------------------------------------------
  Skill                               Responsibility
  ----------------------------------- -----------------------------------
  `product-discovery`                 Turn an idea into a brief,
                                      journeys, and screen inventory

  `design-research`                   Gather and analyse UI references

  `penpot-design`                     Work with Penpot files, components,
                                      and screens

  `design-system`                     Maintain tokens and component
                                      specifications

  `svg-illustration`                  Create/refine SVG assets

  `rive-animation`                    Define and validate Rive
                                      artboards/state machines

  `lottie-animation`                  Source, inspect, and validate
                                      Lottie assets

  `compose-engineering`               Implement native Kotlin Compose UI

  `compose-motion`                    Implement native motion and gesture
                                      behavior

  `android-visual-qa`                 Run emulator screenshot review and
                                      visual fixes

  `android-testing`                   Write and run Compose UI and
                                      Maestro tests
  -----------------------------------------------------------------------

### Mandatory agent rules

-   Read the product brief and design specifications before
    implementation.
-   Do not invent screens or interactions that are not in scope.
-   Reuse existing tokens and components.
-   Ask for clarification when a design or interaction requirement is
    ambiguous.
-   Never claim a build or test passed unless it was actually run and
    its result checked.
-   Never silently replace an animation with a static image.
-   Preserve source assets and licences.
-   Report unsupported design features and propose a native alternative.
-   Include screenshots or test evidence in visual QA reports.
-   Keep changes small and reviewable.

## 6. Suggested repository documentation

``` text
docs/
├── product-brief.md
├── design-research.md
├── user-flows.md
├── screen-inventory.md
├── design-tokens.md
├── component-spec.md
├── screen-spec.md
├── animation-spec.md
├── asset-manifest.md
├── architecture.md
└── qa-checklist.md
```

Keep these documents close to the code so the AI agent can use them as
project context.

## 7. Definition of done

A prototype is ready for review when:

-   [ ] The main user journey can be completed end to end.
-   [ ] All in-scope screens are implemented in Kotlin + Compose.
-   [ ] Visual tokens are centralized and consistently applied.
-   [ ] Reusable components are used across screens.
-   [ ] Rive/Lottie assets load and behave correctly on Android.
-   [ ] Native transitions and gestures work as specified.
-   [ ] Loading, empty, error, and success states are handled.
-   [ ] No important action is merely decorative or non-functional.
-   [ ] The app builds and launches on the target emulator/device.
-   [ ] Critical Compose UI and Maestro tests pass.
-   [ ] Visual QA has been performed against the approved design.
-   [ ] Asset licences and third-party requirements are recorded.

## 8. Zero-budget implementation order

Do not install and configure everything at once. Complete and verify
each step before moving on.

1.  **Penpot Cloud:** create an account and a project.
2.  **Penpot MCP:** connect the design workspace to the local AI agent
    and verify that it can inspect a file.
3.  **Android Studio:** install/configure Kotlin, Android SDK, and an
    emulator.
4.  **Compose baseline:** create a blank app and verify a successful
    build/run.
5.  **Design system:** define the first tokens in Penpot and map them to
    Compose.
6.  **First screen:** design and implement one screen end to end.
7.  **Animation proof:** test one Rive character and one Lottie asset on
    Android.
8.  **Reusable components:** build the component foundation.
9.  **Remaining screens:** implement the approved user journey.
10. **QA:** automate critical flows and review screenshots.

### First milestone

The first milestone is deliberately small:

-   A Penpot project exists.
-   The AI agent can inspect the Penpot design through MCP.
-   A blank Kotlin + Jetpack Compose app builds and runs in an emulator.
-   One design token and one simple component have been mapped from
    Penpot to Compose.

Once this works, continue with one screen and one animation proof of
concept.

------------------------------------------------------------------------

**Project principle:** Design in Penpot, create portable visual assets,
implement the actual prototype in Kotlin + Jetpack Compose, and validate
it on Android. The prototype should be the foundation of the final
Android app---not a disposable mockup.
