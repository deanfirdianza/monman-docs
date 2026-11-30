# MCP & Zero-Budget Toolchain

Reference guide for the tools, MCP integrations, environment state, M1 verification gates, and licensing rules used across the Android-first AI prototype workpath.

---

## Verified Local Baseline vs. Pending Setup

> **Important:** Separate observed workstation state from unverified setup targets. Never assume an unconfigured tool works until its M1 verification gate passes.

### Verified Local Workstation State (macOS 15.2 Snapshot)

- **Present on machine:**
  - `Android Studio.app` (`/Applications/Android Studio.app`)
  - `openjdk@17` (Java 17 JDK)
  - `node` (`v24.18.0`) and `npx`
  - `python3`
  - `uv`
- **Not yet configured / missing on machine (resolved in M1):**
  - Android SDK (`ANDROID_HOME` unset; SDK directory not yet initialized)
  - `adb` (Android SDK Platform-Tools not on `PATH`)
  - `gradle` / project Gradle wrapper (`./gradlew` — created with Android project)
  - `maestro` CLI (not installed)
  - Penpot Cloud workspace + Penpot MCP server connection
  - Android CLI / Android MCP server connection

---

## Toolchain Matrix

| Area | Tool | Role in Workpath | Cost / Model |
| :--- | :--- | :--- | :--- |
| **UI Design** | **Penpot Cloud** | Screens, component library, design tokens, prototype flows | Free tier (verify current limits) |
| **Design-to-Agent Bridge** | **Penpot MCP** | Allows local AI agent to inspect Penpot files, frames, tokens, and components | Open-source / free |
| **Web Reference Inspection** | **Chrome DevTools MCP** | Inspect public UI pattern sites/references and capture reference screenshots during M2 | Free (local Chrome + MCP) |
| **Native Runtime & IDE** | **Android Studio + Kotlin + Jetpack Compose** | Gradle builds, Compose Preview, AVD Emulator, Logcat, native prototype & production UI | Free / Apache 2.0 |
| **Device-to-Agent Bridge** | **Android CLI / Android MCP** | Agent access to emulator state, install/launch, UI hierarchy, or Logcat inspection | Free / open-source |
| **Vector Authoring** | **Inkscape** | Create, clean up, and export SVGs before Android VectorDrawable or Rive import | Open-source (GPL) |
| **Interactive Characters** | **Rive** (`.riv`) | State-machine-driven mascots/characters with runtime inputs and triggers | Free tier (verify export/splash terms) |
| **Reusable Motion** | **Lottie / dotLottie** | Loading, empty, success, and decorative motion assets validated on Android renderer | Open-source runtimes; per-asset licences |
| **Composable Tests** | **Compose UI Test** | Semantics, state, and interaction tests at the Composable/screen level | Free (Jetpack) |
| **E2E Mobile Tests** | **Maestro** | Declarative user-flow tests running on real Android emulators/devices | Open-source CLI |
| **Version Control** | **Git** | Tracks `workpath/`, `docs/product/`, `reference/`, assets, and Android source | Open-source |

### Tool-Selection Guardrails

- **Start with Penpot Cloud, not self-hosting.** Avoid infrastructure maintenance unless team policy or scale requires self-hosting later.
- **Treat Penpot -> Compose as spec translation, not blind codegen.** The agent inspects Penpot structure and tokens via Penpot MCP, then writes idiomatic native Jetpack Compose using centralized theme tokens.
- **Verify tool flags before running.** For Penpot MCP and Android CLI/MCP, inspect the live MCP tool schemas or run `<cli> --help` after installation rather than guessing unverified CLI flags.

---

## M1 Verification Gates

All six gates below must pass with observed command/tool output before leaving **M1**.

### Gate M1-1: Version Control Ready

- **Check:**
  ```bash
  git status
  ```
- **Pass Criteria:** Active Git repository on a working branch with `workpath/` tracked cleanly.

### Gate M1-2: Penpot Cloud & Penpot MCP Verified

- **Setup:** Create a Penpot Cloud account and starter project; configure the official Penpot MCP server in your agent harness according to its current documentation.
- **Check:** Ask the AI agent to call Penpot MCP read/inspect tools against the starter Penpot file.
- **Pass Criteria:** Agent returns live project/file/page metadata from Penpot Cloud with no authentication or connection errors.

### Gate M1-3: Android SDK, `adb`, and Emulator Running

- **Setup:** Complete Android Studio first-run SDK setup, install Android SDK Platform-Tools and a target system image, create an AVD, and export `ANDROID_HOME` and Platform-Tools on `PATH`.
- **Check:**
  ```bash
  echo "$ANDROID_HOME"
  adb version
  adb devices
  ```
- **Pass Criteria:** `ANDROID_HOME` resolves to the SDK directory, `adb version` succeeds, and `adb devices` shows at least one emulator in `device` state (not `offline` or `unauthorized`).

### Gate M1-4: Android CLI / Android MCP Verified

- **Setup:** Install/configure the chosen Android CLI or Android MCP server.
- **Check:** Inspect its available MCP tool schemas or run its `--help` command, then execute one read-only emulator inspection command (e.g., list devices or inspect active window/Logcat).
- **Pass Criteria:** Tool responds cleanly against the running emulator without permission or path failures.

### Gate M1-5: Blank Jetpack Compose Baseline Builds & Launches

- **Setup:** Create the initial Kotlin + Jetpack Compose Android project in `android-app/` (or repo root) with a Gradle wrapper (`./gradlew`).
- **Check:**
  ```bash
  ./gradlew assembleDebug
  adb install -r app/build/outputs/apk/debug/app-debug.apk
  adb exec-out screencap -p > /tmp/m1-baseline.png
  ```
  *(Adjust APK path if module layout differs; launch the main activity and inspect `adb logcat -d` for runtime errors.)*
- **Pass Criteria:** `./gradlew assembleDebug` exits `0`, APK installs and launches on the emulator with zero crash stack traces in Logcat, and the captured screenshot confirms rendered Compose UI.

### Gate M1-6: Maestro CLI Verified

- **Setup:** Install Maestro CLI and confirm `ANDROID_HOME` / `adb` visibility.
- **Check:**
  ```bash
  maestro --version
  ```
  *(Plus a smoke check against the running emulator, e.g., verifying Maestro detects the active device or runs a 1-step `launchApp` flow.)*
- **Pass Criteria:** `maestro --version` exits `0` and Maestro connects to the booted Android emulator without driver errors.

---

## Zero-Budget & Licensing Verification Rules

Every external tool, runtime, font, icon pack, illustration, and animation must pass a licensing check before dependency lock-in (recorded in `docs/product/asset-manifest.md` during M4/M5):

1. **Penpot Cloud Free Tier:** Confirm current free-plan limits (projects, editors, file history, MCP access/rate limits) at setup time. Do not rely on paid-only features for core prototype delivery.
2. **Rive Plan & Runtime Terms:** Before shipping or distributing an app using `.riv` files:
   - Verify current Rive free-tier export rules, commercial usage permissions, and whether any attribution or mandatory Rive splash screen applies to the active plan.
   - Verify the exact Android runtime library version (`rive-android` / Compose integration) on the target `minSdk` and emulator early in **M4**.
3. **Lottie / dotLottie Android Compatibility:**
   - Record the source URL and exact licence (e.g., Lottie Simple License, CC BY, MIT) for every downloaded animation.
   - Test every exported `.json` / `.lottie` asset inside the Android Lottie renderer (`lottie-compose`) on the emulator—do not assume web preview parity, as expressions, mattes, or blend modes may behave differently on Android.
4. **Icons, Fonts, & Static SVGs:**
   - Prefer permissive open licences (SIL OFL for fonts; Apache 2.0 / MIT / CC0 for icons and illustrations).
   - Store original source `.svg` files alongside Android VectorDrawables and log attribution notices if required by the licence.
5. **No Unverified Third-Party Scraping or Copying:**
   - Web and Pinterest visuals collected via browser/Chrome DevTools MCP belong strictly in `reference/` for structural and aesthetic study per [reference-protocol.md](./reference-protocol.md). Never bundle reference media in the APK.
