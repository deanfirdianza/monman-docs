# Workpath Milestones (`M1`–`M5`)

Canonical milestone definitions for the Android-first AI + MCP prototype workflow. Every milestone uses **binary Definition of Done (DoD)** checkboxes: an item is either completely verified with observed command/tool output or remains unchecked.

> **Gate Policy:** Complete and verify all DoD checks in the current milestone before starting the next. Never mark a build, MCP check, or test as passing unless you executed it and inspected its output.

---

## Milestone Summary

| ID | Milestone | Primary Deliverables | Exit Gate |
| :--- | :--- | :--- | :--- |
| **M1** | MCP & Toolchain Foundation | Active Git repo, configured Penpot + Android MCPs, Android SDK/Emulator/Maestro, runnable blank Compose app | Penpot file inspected via MCP + blank Compose APK launches on emulator |
| **M2** | Product Definition & Visual Reference | `docs/product/{product-brief,user-flows,screen-inventory,design-research}.md`, indexed `reference/` | Scope, journeys, and screens frozen; references indexed and synthesized |
| **M3** | Design System & Token Sync | Penpot library, `docs/product/{design-tokens,component-spec}.md`, Compose `Theme.kt` | 1:1 token parity verified between Penpot, Markdown specs, and Compose |
| **M4** | Vertical Slice & Animation Proof | `docs/product/{screen-spec,animation-spec,asset-manifest,architecture}.md`, 1 core screen, 1 Rive proof, 1 Lottie proof | Core flow + `.riv` state machine + Lottie asset verified on emulator |
| **M5** | Professional Prototype & Visual QA | All MVP screens, Compose UI tests, Maestro E2E flows, `docs/product/qa-checklist.md` | All tests pass and emulator screenshots match approved Penpot frames |

---

## M1 — MCP & Toolchain Foundation

**Goal:** Establish a clean, zero-budget local development and MCP bridge before any product design or feature code begins.

### M1 Definition of Done

- [ ] Git repository is initialized on a feature/working branch with clean status tracking.
- [ ] Penpot Cloud account and starter workspace/project exist under a verified free/eligible plan.
- [ ] Penpot MCP is connected to the local AI agent and successfully reads the starter Penpot project/file.
- [ ] Android SDK (`ANDROID_HOME`), Platform-Tools (`adb`), Gradle, and at least one Android Virtual Device (AVD) emulator are installed and configured.
- [ ] Android CLI / Android MCP integration is configured and its available commands/tools are verified against the local emulator.
- [ ] Maestro CLI is installed and recognizes a running Android emulator.
- [ ] A blank Kotlin + Jetpack Compose app builds cleanly with Gradle, installs, and launches on the emulator with zero startup crashes.
- [ ] Plan/licence notes for Penpot Cloud, Rive, and Lottie Android runtime are reviewed per [mcp-toolchain.md](./mcp-toolchain.md).

### M1 Verification Commands & Evidence

Run and record observed outputs (see [mcp-toolchain.md](./mcp-toolchain.md#m1-verification-gates) for detailed gate criteria):

```bash
git status
adb version
adb devices
./gradlew assembleDebug
maestro --version
```

Required evidence:
1. Terminal output showing active Git repo, `adb devices` listing an online emulator (`device`), `./gradlew assembleDebug` exiting `0`, and `maestro --version` exiting `0`.
2. MCP tool output proving Penpot MCP can inspect the starter Penpot file/page structure.
3. Verified Android CLI/MCP inspection output (device status or Logcat check).
4. Emulator screenshot (`adb exec-out screencap -p > /tmp/m1-blank-app.png` or equivalent) showing the blank Compose app rendered without errors.

---

## M2 — Product Definition & Visual Reference

**Goal:** Freeze product scope, user journeys, and screen inventory, and gather curated visual inspiration before creating production UI in Penpot.

### M2 Definition of Done

- [ ] `docs/product/product-brief.md` defines target user, core problem, feature list, strict MVP boundary (in-scope vs. out-of-scope), interaction requirements, and non-functional requirements (accessibility, performance, min/target Android SDK).
- [ ] `docs/product/user-flows.md` documents primary, onboarding/initial, returning-user, and error/recovery journeys step by step.
- [ ] `docs/product/screen-inventory.md` lists every in-scope screen with unique ID, purpose, entry/exit triggers, and mapped user flow(s).
- [ ] Visual and character references are curated under `reference/` and 100% indexed in `reference/README.md` per [reference-protocol.md](./reference-protocol.md).
- [ ] `docs/product/design-research.md` synthesizes findings across navigation, hierarchy, typography/spacing, cards/lists/charts, empty/loading/error/success states, and motion—citing `reference/README.md` IDs.
- [ ] Zero third-party assets from `reference/` are copied into production app directories.

### M2 Verification Commands & Evidence

```bash
ls -1 docs/product/product-brief.md docs/product/user-flows.md docs/product/screen-inventory.md docs/product/design-research.md reference/README.md
```

Required evidence:
1. File presence check passes for all five documents.
2. Audit confirming every file under `reference/pinterest/` and `reference/character/` has a corresponding row in `reference/README.md` with source, takeaway, and licence/inspiration-only status.
3. Cross-reference check confirming every screen in `screen-inventory.md` traces to `user-flows.md` and fits within the `product-brief.md` MVP boundary.

---

## M3 — Design System & Token Sync

**Goal:** Build the reusable visual foundation in Penpot and mirror every token 1:1 into centralized Jetpack Compose theme files before designing or coding full screens.

### M3 Definition of Done

- [ ] Penpot design library contains color styles/tokens, typography scale, 4dp-based spacing scale, corner-radius scale, elevation/shadow rules, icon conventions, and base component variants (including light/dark rules if in scope).
- [ ] `docs/product/design-tokens.md` documents every token name, semantic role, exact value, and light/dark mapping.
- [ ] `docs/product/component-spec.md` defines each base reusable component: anatomy, token bindings, interactive states (`default`, `pressed`, `focused`, `disabled`, `loading`, `error`), touch-target minimum (`48dp`), and accessibility semantics.
- [ ] Kotlin Compose `Theme.kt` (and companion `Color.kt`, `Type.kt`, `Shape.kt`, `Spacing.kt` as structured in `android-app/`) maps tokens 1:1 from `docs/product/design-tokens.md` with zero hardcoded magic values in UI components.
- [ ] At least one token-backed Compose component renders in the app or Compose Preview and passes a Gradle debug build.

### M3 Verification Commands & Evidence

```bash
./gradlew assembleDebug
```

Required evidence:
1. Penpot MCP inspection output reading the Penpot design library tokens/styles and base components.
2. Token parity check confirming every token in `docs/product/design-tokens.md` matches the Kotlin definitions in `Theme.kt` / token files.
3. Passing `./gradlew assembleDebug` output plus a screenshot or Compose Preview verification of the initial token-mapped component(s).

---

## M4 — Vertical Slice & Animation Proof

**Goal:** Prove the full design-to-code-to-emulator pipeline end-to-end on one core screen plus one real Rive state machine and one Lottie asset before scaling to the remaining screens.

### M4 Definition of Done

- [ ] `docs/product/screen-spec.md` specifies the vertical-slice screen (and any approved screen group): purpose, entry/exit navigation, component hierarchy, sample data, system insets, gestures/scroll, all UI states, accessibility labels, and motion intent.
- [ ] `docs/product/animation-spec.md` documents native Compose motion rules plus exact Rive state-machine contracts (artboard, state machine name, inputs/types, triggers/events, default state, state transitions) and Lottie usage specs.
- [ ] `docs/product/asset-manifest.md` records every `.riv`, `.json`/`.lottie`, `.svg`/VectorDrawable, icon, and font file with source URL, licence terms, attribution requirement, and verified Android renderer/runtime version.
- [ ] `docs/product/architecture.md` defines package/module boundaries, state separation (`ViewModel` / UI state holder vs. stateless Composables), and navigation architecture.
- [ ] One core screen is implemented end-to-end in Kotlin + Jetpack Compose using centralized tokens and reusable components (no hardcoded styling or fake static substitutes).
- [ ] One Rive (`.riv`) character/interactive proof responds to live state-machine input changes on the Android emulator.
- [ ] One Lottie (`.json` or `.lottie`) proof renders accurately with the Android Lottie renderer on the emulator.

### M4 Verification Commands & Evidence

```bash
./gradlew assembleDebug
adb devices
```

Required evidence:
1. Passing `./gradlew assembleDebug` and successful install/launch on the target Android emulator with clean Logcat (no Rive/Lottie runtime exceptions).
2. Emulator screenshots or screen recording showing the vertical-slice screen, at least two distinct Rive state-machine states triggered via interaction, and the Lottie animation rendering cleanly.
3. Complete entries in `docs/product/asset-manifest.md` verifying zero unverified licences or missing attribution notes.

---

## M5 — Professional Prototype & Visual QA

**Goal:** Complete all in-scope MVP screens, native transitions, automated UI/E2E tests, and visual parity verification against approved Penpot designs.

### M5 Definition of Done

- [ ] All screens in `docs/product/screen-inventory.md` are designed/approved in Penpot, specified in `docs/product/screen-spec.md`, and implemented in native Kotlin + Jetpack Compose.
- [ ] Every screen handles `loading`, `empty`, `error`, `disabled`, and `success` states—no primary or secondary CTA is decorative or dead.
- [ ] Native Compose navigation transitions, back navigation, gestures (swipe/drag/scroll), keyboard behavior, and edge-to-edge system-bar insets work cleanly across target viewport sizes.
- [ ] Accessibility semantics (`contentDescription`, headings, state descriptions) and minimum `48dp` touch targets are implemented and checked.
- [ ] Compose UI tests cover critical component and screen interactions and pass without skipped/relaxed assertions.
- [ ] Maestro E2E flows cover main user journeys (first-time and returning user flows, primary actions, form validation, error recovery) and pass on the emulator.
- [ ] Visual QA compares emulator screenshots side-by-side against approved Penpot frames; layout, typography, spacing, color, and asset discrepancies are fixed or logged as deliberate deviations in `docs/product/qa-checklist.md`.
- [ ] All third-party asset licences, attributions, and Rive/Lottie runtime obligations are verified and recorded in `docs/product/asset-manifest.md`.

### M5 Verification Commands & Evidence

```bash
./gradlew assembleDebug
./gradlew testDebugUnitTest
./gradlew connectedDebugAndroidTest
maestro test <maestro-flows-dir>
```

*(Adjust Gradle task names only if the project defines custom build variants; record the exact commands executed in `docs/product/qa-checklist.md`.)*

Required evidence:
1. Observed passing output from unit tests, Compose UI tests (`connectedDebugAndroidTest`), and Maestro E2E runs after the final code edit.
2. Side-by-side Penpot-vs-emulator visual comparison entries and captured screenshots referenced in `docs/product/qa-checklist.md`.
3. Signed-off DoD checklist in `docs/product/qa-checklist.md` confirming zero unresolved P0/P1 visual or functional defects.
