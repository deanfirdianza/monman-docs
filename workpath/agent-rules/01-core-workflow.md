---
name: android-workpath-core-workflow
description: Always-on core workflow, scope discipline, M1-M5 milestone gates, and zero-budget verification rules for the Android-first AI + MCP prototype workpath.
scope: always-on
trigger: Always active across all tasks in repositories using workpath/
---

# Core Workflow & Guardrails

Follow this workflow for any project adopting `workpath/`. The prototype is built directly in **Kotlin + Jetpack Compose**—never as a throwaway HTML/React mockup—and evolves through gated milestones (`M1`–`M5`).

## 1. Read Before Writing

Before designing screens or writing Kotlin code, read the active project specifications:
- `workpath/milestones.md` (canonical `M1`–`M5` gates)
- `docs/product/product-brief.md` (target user, problem, strict MVP boundary, NFRs)
- `docs/product/user-flows.md` and `docs/product/screen-inventory.md`
- Phase-specific specs when present: `design-research.md`, `design-tokens.md`, `component-spec.md`, `screen-spec.md`, `animation-spec.md`, `asset-manifest.md`, `architecture.md`

## 2. Scope & Boundary Discipline

1. **Never invent out-of-scope screens or flows.** Every screen and interaction must trace to `docs/product/screen-inventory.md`, `docs/product/user-flows.md`, and the MVP boundary in `docs/product/product-brief.md`.
2. **Ask when ambiguous.** If a product rule, visual detail, state transition, or acceptance criterion is unclear or missing from the specs, ask for clarification instead of guessing.
3. **Keep `workpath/` project-agnostic.** Store project specs in `docs/product/`, visual inspiration in `reference/`, and Android source in `android-app/`. Never place project-specific names, screens, or token values inside `workpath/`.
4. **Isolate references from production.** Never copy, trace 1:1, or bundle files from `reference/` into `android-app/` or `assets/`. All reference files must be indexed in `reference/README.md` per `workpath/reference-protocol.md`.
5. **Keep changes small and reviewable.** Work incrementally (one milestone, one design system layer, or one screen/journey slice at a time) so diffs remain easy to verify.

## 3. Respect Sequential `M1`–`M5` Milestone Gates

Do not skip ahead. Verify all binary Definition of Done (DoD) checks in the current milestone before starting the next:

| Gate | Milestone | Must Be Verified Before Advancing |
| :--- | :--- | :--- |
| **M1** | MCP & Toolchain Foundation | Git repo active; Penpot Cloud + Penpot MCP reads live file; Android SDK (`adb`), AVD emulator, Android CLI/MCP, and Maestro CLI verified; blank Compose APK builds and launches cleanly. |
| **M2** | Product Definition & Visual Reference | `product-brief.md`, `user-flows.md`, `screen-inventory.md`, indexed `reference/` (`reference/README.md`), and `design-research.md` complete; MVP scope frozen. |
| **M3** | Design System & Token Sync | Penpot design library, `design-tokens.md`, `component-spec.md`, and 1:1 Compose `Theme.kt` token mapping verified with passing `./gradlew assembleDebug`. |
| **M4** | Vertical Slice & Animation Proof | `screen-spec.md`, `animation-spec.md`, `asset-manifest.md`, `architecture.md`; 1 core screen, 1 Rive `.riv` state-machine proof, and 1 Lottie proof verified on emulator with clean Logcat. |
| **M5** | Professional Prototype & Visual QA | All MVP screens + `loading`/`empty`/`error`/`disabled`/`success` states; native transitions/gestures/insets; Compose UI tests + Maestro E2E pass; Penpot-vs-emulator parity logged in `qa-checklist.md`. |

## 4. Zero-Budget & Licensing Verification

- **Free tiers & open source first.** Default to Penpot Cloud free tier, Inkscape, Rive free tier, Lottie/dotLottie open-source runtimes, Compose UI Test, and Maestro CLI.
- **Verify terms before lock-in.** Explicitly check current Penpot Cloud free-tier limits, Rive export/attribution/splash-screen rules, and exact asset licences before depending on a tool or bundling an asset. Record asset licences in `docs/product/asset-manifest.md`.
- **Inspect CLI/MCP schemas first.** Never guess unverified flags or MCP parameters—inspect live MCP schemas or `--help` output first.

## 5. Evidence & Verification Integrity

- **Never claim a build, MCP check, or test passed without running it.** Only report `./gradlew`, `adb`, `maestro`, or MCP inspection results as passing if you executed them after your final edit and observed clean output.
- **Report unsupported features honestly.** If a design or animation feature cannot be reliably implemented or exported on Android, report the limitation and propose an idiomatic native alternative.

## 6. Specialist Workflows Reference

Coordinate work through a single orchestrator using focused specialist workflows (one skill/role at a time as needed):
- `product-discovery`, `design-research`, `penpot-design`, `design-system`
- `svg-illustration`, `rive-animation`, `lottie-animation`
- `compose-engineering`, `compose-motion`, `android-visual-qa`, `android-testing`
