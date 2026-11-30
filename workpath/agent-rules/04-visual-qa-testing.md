---
name: android-visual-qa-and-testing
description: Repeatable Gradle + emulator + Penpot visual comparison loop, minimum test matrix, Compose UI + Maestro verification gates, and qa-checklist.md reporting rules.
scope: qa-and-testing
trigger: Active when verifying builds, inspecting emulator screenshots against Penpot, writing Compose UI or Maestro tests, or signing off M4/M5 gates.
---

# Visual QA & Android Testing Rules

AI output is **not** done when code compiles or renders once. Every screen and flow must be built with Gradle, launched on an Android emulator, compared visually against approved Penpot frames, and verified with automated tests.

## 1. Repeatable Visual QA Loop

Run this loop for the vertical slice (**M4**) and across all MVP screens (**M5**):

1. **Build with Gradle:** Run `./gradlew assembleDebug` (and fix any compilation/resource warnings or errors).
2. **Launch on Emulator:** Confirm target AVD is online (`adb devices`), install the debug APK, launch the app, and check `adb logcat -d` for runtime exceptions (including Rive/Lottie errors).
3. **Capture Screenshots:** Capture emulator screenshots at the agreed device sizes/densities (`adb exec-out screencap -p ...` or via Android CLI/MCP).
4. **Compare Against Penpot:** Inspect the approved Penpot frames via Penpot MCP and compare side-by-side against emulator screenshots.
5. **Fix Discrepancies:** Resolve layout, typography, color, spacing, corner-radius, system-bar/keyboard inset, and asset issues in code (or log deliberate deviations with rationale in `docs/product/qa-checklist.md`).
6. **Verify Interactions & Motion:** Manually or via Android CLI/MCP verify navigation, gestures, forms, keyboard behavior, and Rive/Lottie/Compose animation state changes.
7. **Run Automated Tests:** Execute unit tests, Compose UI tests, and Maestro E2E flows after the final code edit.
8. **Update `docs/product/qa-checklist.md`:** Record exact commands run, observed test counts, screenshot paths, and sign-off status; repeat until zero P0/P1 defects remain.

## 2. Minimum Test Matrix

Every prototype passing **M5** must verify at minimum:

- [ ] **Initial / onboarding & returning-user flows** end to end
- [ ] **Main navigation & back navigation** (no broken back stacks or trapped screens)
- [ ] **Primary & secondary actions** (zero decorative or dead CTAs)
- [ ] **Form validation & keyboard behavior** (inline errors, IME action/dismiss, no occluded inputs)
- [ ] **All UI states per screen:** `loading`, `empty`, `error`, `disabled`, and `success`
- [ ] **Edge-to-edge system-bar & keyboard insets** across target viewport sizes
- [ ] **Animation state changes** (Rive state-machine inputs/triggers, Lottie playback, native Compose transitions)
- [ ] **Screen rotation / responsive window sizes** (if declared in scope in `docs/product/product-brief.md`)
- [ ] **Accessibility labels & touch targets** (`contentDescription`, semantic headings/states, `>= 48dp` tap areas)

## 3. Automated Testing Rules (Compose UI Test + Maestro)

1. **Compose UI Tests (`connectedDebugAndroidTest`):**
   - Test critical reusable components (`component-spec.md`) and screen-level state rendering (`loading`, `empty`, `error`, `success`) plus accessibility semantics.
   - Do not skip tests or relax assertions to make a suite appear green.
2. **Maestro E2E Flows (`maestro test <maestro-flows-dir>`):**
   - Cover primary user journeys from `docs/product/user-flows.md`: first-time flow, returning-user flow, primary action completion, form validation, and error recovery.
   - Confirm `maestro --version` and active emulator connection before running flows.

## 4. Reporting & Evidence Integrity

- **Run after the final edit.** Never report `./gradlew testDebugUnitTest`, `./gradlew connectedDebugAndroidTest`, or `maestro test` as passing unless executed after the last code change with all reported cases passing.
- **Attach concrete evidence.** Every visual QA report in `docs/product/qa-checklist.md` must reference:
  - Exact Gradle/ADB/Maestro commands executed and observed outputs
  - Emulator screenshot paths paired with the corresponding Penpot frame names/IDs
  - Explicit table of any deliberate Penpot-vs-Compose deviations
  - Confirmed zero unresolved P0/P1 visual or functional defects
