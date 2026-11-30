# `monman` Visual QA & Verification Checklist

- **Product:** `monman`
- **Milestone:** `M5`
- **Status:** `Template (Pending)`
- **Workflow Reference:** [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md) (Phase 7 & Section 7) · [milestones.md](../../workpath/milestones.md#m5--professional-prototype--visual-qa)
- **Related Docs:** [screen-inventory.md](./screen-inventory.md) · [screen-spec.md](./screen-spec.md) · [asset-manifest.md](./asset-manifest.md) · [architecture.md](./architecture.md)

> **Evidence Rule:** Never mark a check, build, or test as passing unless you ran it after the final code edit and directly observed the passing output or screenshot.

---

## 1. Build & Emulator Metadata

| Metadata Field | Recorded Value |
| :--- | :--- |
| **Git Branch & Commit SHA** | `<feat/android-mcp-workpath @ short-sha>` |
| **Build Variant & Gradle Command** | `<debug / ./gradlew assembleDebug>` |
| **App Version (`versionName` / `versionCode`)** | `<TBD>` |
| **Target Emulator / AVD Profile** | `<AVD Name — e.g., Pixel_8_API_35>` |
| **Android API Level** | `<API __>` |
| **Screen Resolution & Density** | `<____x____ / ___dpi>` |
| **Penpot File / Library Version** | `<TBD>` |
| **QA Reviewer & Date** | `<Reviewer / YYYY-MM-DD>` |

---

## 2. Prototype Definition of Done Checklist

Aligned with Section 7 of [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md#7-definition-of-done) and [milestones.md](../../workpath/milestones.md#m5-definition-of-done):

- [ ] The main user journey can be completed end to end.
- [ ] All in-scope screens from [screen-inventory.md](./screen-inventory.md) are implemented in Kotlin + Jetpack Compose.
- [ ] Visual tokens from [design-tokens.md](./design-tokens.md) are centralized and consistently applied.
- [ ] Reusable components from [component-spec.md](./component-spec.md) are used across screens.
- [ ] Rive/Lottie assets load and behave correctly on Android with clean Logcat.
- [ ] Native transitions and gestures work as specified in [animation-spec.md](./animation-spec.md).
- [ ] Loading, empty, error, disabled, and success states are handled on every screen.
- [ ] No important action (primary or secondary CTA) is merely decorative or non-functional.
- [ ] The app builds and launches cleanly on the target emulator/device.
- [ ] Critical Compose UI tests and Maestro E2E flows pass without skipped or relaxed assertions.
- [ ] Visual QA has been performed side-by-side against approved Penpot designs.
- [ ] Asset licences and third-party requirements are verified and recorded in [asset-manifest.md](./asset-manifest.md).

---

## 3. Minimum Interaction Test Matrix (Phase 7)

| Check ID | Test Area | Verification Criteria | Method (`Manual` / `Compose UI` / `Maestro`) | Result (`Pass` / `Fail` / `Pending`) | Evidence / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `QA-INT-01` | **Initial & returning-user flows** | First-launch onboarding vs. returning-user entry behaves accurately | `<Maestro / Manual>` | `Pending` | `<TBD>` |
| `QA-INT-02` | **Main navigation** | All primary tabs/routes transition smoothly and preserve/reset state as designed | `<Compose UI / Maestro>` | `Pending` | `<TBD>` |
| `QA-INT-03` | **Primary & secondary actions** | Every visible CTA triggers real state/navigation; zero dead buttons | `<Compose UI / Maestro>` | `Pending` | `<TBD>` |
| `QA-INT-04` | **Form validation** | Invalid/empty inputs show clear inline errors and block invalid submit | `<Compose UI / Maestro>` | `Pending` | `<TBD>` |
| `QA-INT-05` | **Loading, empty, error, disabled, success states** | All states render and recover cleanly across screens | `<Compose UI / Manual>` | `Pending` | `<TBD>` |
| `QA-INT-06` | **Back navigation** | System back & top-bar back pop sheets/routes predictably | `<Maestro / Manual>` | `Pending` | `<TBD>` |
| `QA-INT-07` | **Keyboard & system-bar insets** | Edge-to-edge status/nav bars and IME keyboard do not overlap fields or CTAs | `<Manual / Screenshot>` | `Pending` | `<TBD>` |
| `QA-INT-08` | **Animation state changes** | Rive state-machine inputs/triggers and Lottie animations respond accurately | `<Manual / Compose UI>` | `Pending` | `<TBD>` |
| `QA-INT-09` | **Screen rotation / window sizes** | Target orientations and window sizes (`compact`/`medium` if in scope) adapt cleanly | `<Manual / Screenshot>` | `Pending` | `<TBD>` |
| `QA-INT-10` | **Accessibility labels & touch targets** | TalkBack labels/headings present; interactive controls `>= 48dp x 48dp` | `<Compose UI / TalkBack>` | `Pending` | `<TBD>` |

---

## 4. Visual QA Screenshot Comparison Log (Penpot vs. Emulator)

| Check ID | Screen ID | Penpot Frame Ref | Emulator Screenshot Path | Viewport / Theme | Visual Parity (`Pass` / `Fixed` / `Deviation`) | Findings & Action Taken |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `QA-VIS-01` | `<SCR-01>` | `<Penpot Frame ID>` | `<path/to/screenshot.png>` | `<Phone Portrait / Light>` | `Pending` | `<Compare layout, typography, spacing, color, insets, assets>` |

---

## 5. Compose UI Test Results (`connectedDebugAndroidTest` / Unit Tests)

| Suite / Test Class | Scope Covered | Exact Command Executed | Passed / Failed / Skipped | Last Run Date | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<Unit Tests>` | `<ViewModels / State holders>` | `./gradlew testDebugUnitTest` | `<0 / 0 / 0>` | `<YYYY-MM-DD>` | `<Pending>` |
| `<Compose UI Tests>` | `<Components & screen interactions>` | `./gradlew connectedDebugAndroidTest` | `<0 / 0 / 0>` | `<YYYY-MM-DD>` | `<Pending>` |

---

## 6. Maestro E2E Test Results

| Flow File | Journey Covered | Exact Command Executed | Result (`Pass` / `Fail` / `Pending`) | Duration | Output / Artifact Path |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<maestro/flow-01.yaml>` | `<FLOW-01 Primary Journey>` | `maestro test <maestro-flows-dir>` | `Pending` | `<__s>` | `<TBD>` |

---

## 7. Open Defects & Deliberate Deviations

| Issue ID | Severity (`P0` / `P1` / `P2`) | Screen / Component | Summary | Status | Resolution / Deviation Ref |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<BUG-01>` | `<P0/P1/P2>` | `<SCR-XX>` | `<TBD>` | `<Open / Fixed / Deviation>` | `<architecture.md#6-penpot-to-compose-deviation-log>` |

---

## 8. M5 Final Sign-Off

- **Zero unresolved P0/P1 visual or functional defects:** `Pending`
- **APK Build Output Verified:** `<Pending>`
- **Sign-Off Date:** `<YYYY-MM-DD>`
