---
name: animation-and-portable-assets
description: Format selection matrix, Rive/Lottie/Compose/SVG documentation contracts, zero-budget licensing checks, and early Android renderer validation rules.
scope: assets-and-motion
trigger: Active when selecting, authoring, documenting, or integrating animations, illustrations, icons, or fonts (M4-M5).
---

# Animation & Portable Assets Rules

Choose the motion or asset format that preserves portability and renders reliably on Android, verify every licence on a zero-budget basis, and test on the real Android runtime early.

## 1. Format Selection Matrix

Use the right implementation for each motion or visual requirement:

| Requirement | Preferred Format / Runtime | Migration & Usage Rule |
| :--- | :--- | :--- |
| **Interactive mascot / character with states** | **Rive (`.riv`)** via `rive-android` | Author state machines, inputs, and triggers; reuse `.riv` from prototype to production. |
| **Loading, empty, success, or small decorative motion** | **Lottie (`.json` / `.lottie`)** via `lottie-compose` | Validate exported animation on the Android Lottie renderer before approving. |
| **Screen transitions & layout/content changes** | **Native Compose Animation** (`AnimatedContent`, `AnimatedVisibility`, `animate*AsState`, Navigation transitions) | Implement directly in Kotlin + Jetpack Compose; no external animation file needed. |
| **Swipe / drag / pull interactions** | **Native Compose Gestures** (`draggable`, `anchoredDraggable`, `pointerInput`) | Implement directly in native Compose with state-driven feedback. |
| **Complex custom visual effects** | **Evaluate per case** | Prefer native Compose `Canvas`/modifiers if Lottie/Rive export shows renderer gaps. |
| **Static illustrations & icons** | **SVG -> Android VectorDrawable** | Refine in Inkscape/Penpot; keep consistent icon family and store source `.svg` files. |
| **Typography** | **Licensed font files** (`.ttf` / `.otf`) | Prefer SIL OFL; record exact weights and licence files. |

## 2. Mandatory Asset & Animation Rules

1. **Never silently replace an animation with a static image.** If a Rive or Lottie asset fails to render or cannot be exported cleanly, report the blocker and propose an explicit fallback or native Compose alternative—never swap in a static PNG/SVG silently.
2. **Never bundle unverified assets.** Do not copy assets from `reference/` or unverified web downloads into `android-app/` or `assets/`.
3. **Preserve source files.** Keep editable source files (`.rev`, `.svg`, Lottie source JSON) alongside Android-ready exports so assets remain maintainable.
4. **Keep runtime rendering efficient.** Avoid unnecessary Composable recompositions, per-frame allocations, or oversized bitmap caches inside animated screens.

## 3. Required Documentation (`animation-spec.md` & `asset-manifest.md`)

### Rive (`.riv`) Contract (`docs/product/animation-spec.md` + `docs/product/asset-manifest.md`)

For every Rive file, document:
- File name and repository path
- Artboard name
- State machine name
- Inputs and exact types (`Boolean`, `Number`, `Trigger`)
- Trigger and event names
- Default state and expected behavior for every state/transition
- Android runtime (`rive-android` / Compose wrapper) integration notes

### Asset & Licence Manifest (`docs/product/asset-manifest.md`)

For every `.riv`, `.json`/`.lottie`, `.svg`/VectorDrawable, icon pack, and font file, record:
- Asset ID and repository path
- Source URL / authoring origin
- Exact licence (e.g., SIL OFL, Apache 2.0, MIT, CC0, CC BY, Lottie Simple License)
- Attribution requirements (and where attribution is displayed if required)
- Intended screen/component usage
- Verified Android renderer/library version

## 4. Zero-Budget Licence & Early Emulator Validation (`M4`)

1. **Verify plan & runtime terms upfront:**
   - **Rive:** Check current Rive free-tier export limits, commercial rights, and whether any attribution or mandatory Rive splash screen applies before committing `.riv` dependencies.
   - **Lottie:** Verify both the asset's licence and `lottie-compose` compatibility; web preview parity does **not** guarantee Android parity (expressions, mattes, strokes, and blend modes can differ).
2. **Prove on emulator in M4:** Before scaling to all screens in **M5**, validate at least one Rive `.riv` state-machine interaction (switching between ≥2 live states) and one Lottie asset on the target Android emulator with zero runtime exceptions in Logcat.
