# Reusable Android-First AI + MCP Workpath Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the complete, English-language `.md` workpath foundation (`workpath/`, `workpath/agent-rules/`, `reference/`, and 11 `docs/product/` templates) so `monman` and future Android projects can execute the Penpot + MCP -> Kotlin + Jetpack Compose workflow milestone-by-milestone.

**Architecture:** Separate portable, project-agnostic workflow and export-ready agent rules under `workpath/` from `monman`-specific product templates under `docs/product/` and periodic visual references under `reference/`. Every milestone (M1–M5) has explicit Definition of Done criteria and verification gates before advancing.

**Tech Stack:** Markdown (`.md`), Git, Penpot Cloud + Penpot MCP (documented), Android Studio / Kotlin / Jetpack Compose / Maestro / Rive / Lottie (documented).

**Spec:** `docs/superpowers/specs/2026-12-01-android-mcp-workpath-design.md`

## Global Constraints

- **Output format:** Markdown (`.md`) files only; no Kotlin/Compose scaffolding, no Penpot edits, and no SDK/MCP installations in this phase.
- **Language:** All deliverable `.md` files (`workpath/`, `docs/product/`, `reference/README.md`) MUST be written in **English**.
- **Strict layer separation:** `workpath/` and `workpath/agent-rules/` MUST contain zero `monman`-specific product names, screens, or tokens.
- **Zero-budget first:** All toolchain recommendations and checklists must prioritize free tiers and open-source tools, with explicit licence/plan verification notes.
- **11-document product scaffold:** `docs/product/` MUST scaffold all 11 structured empty templates from `docs/android-first-ai-prototype-workflow.md`.

## Review Focus

1. **Product leakage into reusable layer:** `monman` appears inside `workpath/` or `workpath/agent-rules/` -> verified by `rg -i "monman" workpath/` returning 0 matches in Tasks 1 & 2.
2. **Unverified MCP setup assumptions:** `workpath/mcp-toolchain.md` assumes unverified Penpot MCP or Android MCP CLI flags -> must separate verified local state from M1 verification steps and official setup checks.
3. **Unlicensed Pinterest/character assets:** `reference/README.md` or `workpath/reference-protocol.md` omits source/licence tracking -> must require source URL, date, inspiration note, and licence status for every entry.
4. **Skipped milestone gates:** `workpath/milestones.md` lacks concrete pass/fail checks per milestone -> each milestone M1–M5 must include binary Definition of Done checkboxes and verification commands.
5. **Broken cross-references or missing templates:** Links between `workpath/`, `reference/`, and the 11 `docs/product/` files point to missing paths -> verified by path existence & link check in Task 4.

---

### Task 1: Initialize Git & Reusable Workpath Core Docs

**Files:**
- Create: `workpath/README.md`
- Create: `workpath/milestones.md`
- Create: `workpath/mcp-toolchain.md`
- Create: `workpath/reference-protocol.md`

**Interfaces:**
- Produces: Canonical milestone IDs (`M1`–`M5`), MCP verification checklist structure, and reference-indexing protocol consumed by `workpath/agent-rules/*.md` and `docs/product/*.md`.

- [ ] **Step 1: Initialize Git repository in workspace root (if not already initialized)**

Run: `git -C /Users/achmaddejan/Projects/monman status || git -C /Users/achmaddejan/Projects/monman init`
Expected: Git repository initialized (or already active) with `docs/` visible as untracked/tracked.

- [ ] **Step 2: Write `workpath/README.md`**

Cover:
- Purpose of the reusable Android-first AI + MCP workpath.
- Directory map (`workpath/` vs `docs/product/` vs `reference/`).
- How to copy `workpath/` into a new Android project and export `workpath/agent-rules/*.md` into `.agents/rules/` or `.agents/skills/`.
- Quick-start order pointing to `workpath/milestones.md`.

- [ ] **Step 3: Write `workpath/milestones.md`**

Define Milestones `M1` through `M5` starting from professional prototype readiness:
- **M1 — MCP & Toolchain Foundation:** Git init, Android SDK + Emulator + `adb` + `gradle`, Penpot Cloud + Penpot MCP verified, Android CLI/MCP verified, blank Compose app builds & launches on emulator.
- **M2 — Product Definition & Visual Reference:** `product-brief.md`, `user-flows.md`, `screen-inventory.md`, curated `reference/` -> `design-research.md`.
- **M3 — Design System & Token Sync:** Penpot design library + `design-tokens.md` + `component-spec.md` + 1:1 Compose `Theme.kt` mapping.
- **M4 — Vertical Slice & Animation Proof:** `screen-spec.md`, `animation-spec.md`, `asset-manifest.md`, `architecture.md`, 1 core screen end-to-end in Compose, 1 Rive (`.riv`) state-machine proof + 1 Lottie asset proof on emulator.
- **M5 — Professional Prototype & Visual QA:** All MVP screens, loading/empty/error/success states, native Compose transitions/gestures, Compose UI tests, Maestro E2E flows, screenshot comparison vs Penpot (`qa-checklist.md`).

Include binary DoD checkboxes and verification commands/evidence requirements for every milestone.

- [ ] **Step 4: Write `workpath/mcp-toolchain.md`**

Document:
- Toolchain matrix (Penpot Cloud, Penpot MCP, Android Studio / Kotlin / Compose, Android CLI/MCP, Chrome DevTools MCP for web/Pinterest inspection, Rive, Lottie/dotLottie, Inkscape, Maestro).
- M1 Verification Gates (exact checks to confirm Penpot MCP can inspect a file, `adb devices` sees an emulator, `./gradlew assembleDebug` succeeds, and `maestro --version` works).
- Zero-budget & licensing verification rules (Penpot Cloud free tier, Rive free-tier export/splash terms, Lottie Android renderer check).

- [ ] **Step 5: Write `workpath/reference-protocol.md`**

Document:
- How periodic visual references (`reference/pinterest/{ui-patterns,motion,style-color}/` and `reference/character/`) are added, named, and indexed in `reference/README.md`.
- Mandatory rule: references are for pattern/visual direction in `design-research.md` and Penpot only—never copy third-party assets directly into production without licence verification.

- [ ] **Step 6: Verify Task 1 constraints**

Run:
```bash
ls -1 workpath/README.md workpath/milestones.md workpath/mcp-toolchain.md workpath/reference-protocol.md
! rg -i "monman" workpath/
```
Expected: All 4 files exist and `rg` finds 0 matches for `monman`.

- [ ] **Step 7: Commit Task 1**

```bash
git add workpath/README.md workpath/milestones.md workpath/mcp-toolchain.md workpath/reference-protocol.md
git commit -m "docs(workpath): add reusable Android MCP milestones, toolchain, and reference protocol"
```

---

### Task 2: Create Export-Ready Agent Rules (`workpath/agent-rules/*.md`)

**Files:**
- Create: `workpath/agent-rules/01-core-workflow.md`
- Create: `workpath/agent-rules/02-penpot-to-compose.md`
- Create: `workpath/agent-rules/03-animation-assets.md`
- Create: `workpath/agent-rules/04-visual-qa-testing.md`

**Interfaces:**
- Consumes: Milestone IDs (`M1`–`M5`) and protocols from `workpath/milestones.md`, `workpath/mcp-toolchain.md`, and `workpath/reference-protocol.md`.
- Produces: 4 standalone, export-ready `.md` rule files with clean headers/frontmatter (`name`, `description`, `scope`) ready to copy into `.agents/rules/` or `.agents/skills/`.

- [ ] **Step 1: Write `workpath/agent-rules/01-core-workflow.md`**

Include:
- YAML frontmatter (`name`, `description`, `trigger`/`scope`).
- Mandatory rules: read `product-brief.md` & specs before coding; never invent out-of-scope screens; respect M1–M5 gates; ask when ambiguous; keep changes small and reviewable; never claim build/test pass without running it.

- [ ] **Step 2: Write `workpath/agent-rules/02-penpot-to-compose.md`**

Include:
- YAML frontmatter.
- Rules for inspecting Penpot via MCP, translating design tokens to Compose `Theme.kt` (no hardcoded screen-level colors/spacing), building reusable components before screens, native Compose for navigation/gestures/bottom sheets, no WebViews for native UI, accessibility semantics & touch targets, and logging deliberate Penpot-vs-Compose deviations.

- [ ] **Step 3: Write `workpath/agent-rules/03-animation-assets.md`**

Include:
- YAML frontmatter.
- Format selection matrix: Rive `.riv` for interactive characters/state machines, Lottie/dotLottie for loading/success/decorative motion, Compose Animation for screen transitions & layout changes, SVG/VectorDrawable for static illustrations.
- Mandatory rules: never silently replace an animation with a static image; document artboard/state machine/inputs/triggers & licence in `asset-manifest.md`; validate on Android renderer early.

- [ ] **Step 4: Write `workpath/agent-rules/04-visual-qa-testing.md`**

Include:
- YAML frontmatter.
- Repeatable QA loop: Gradle build -> launch emulator -> capture screenshots -> compare vs Penpot -> fix layout/typography/spacing/insets -> test Compose UI Test + Maestro flows -> update `qa-checklist.md`.
- Minimum test matrix (initial/returning flows, navigation, form validation, loading/empty/error/success states, back nav, keyboard/system-bar insets, animation state changes, a11y).

- [ ] **Step 5: Verify Task 2 constraints**

Run:
```bash
ls -1 workpath/agent-rules/01-core-workflow.md workpath/agent-rules/02-penpot-to-compose.md workpath/agent-rules/03-animation-assets.md workpath/agent-rules/04-visual-qa-testing.md
! rg -i "monman" workpath/
```
Expected: All 4 rule files exist and `rg` finds 0 matches for `monman` across `workpath/`.

- [ ] **Step 6: Commit Task 2**

```bash
git add workpath/agent-rules/
git commit -m "docs(workpath): add export-ready Android AI agent rule drafts"
```

---

### Task 3: Set Up Periodic Visual Reference Structure (`reference/`)

**Files:**
- Create: `reference/README.md`
- Create: `reference/pinterest/ui-patterns/.gitkeep`
- Create: `reference/pinterest/motion/.gitkeep`
- Create: `reference/pinterest/style-color/.gitkeep`
- Create: `reference/character/.gitkeep`

**Interfaces:**
- Consumes: Indexing & licence conventions from `workpath/reference-protocol.md`.
- Produces: `reference/README.md` index table and folder structure for periodic Pinterest and character drops.

- [ ] **Step 1: Write `reference/README.md`**

Include:
- Folder layout (`character/`, `pinterest/ui-patterns/`, `pinterest/motion/`, `pinterest/style-color/`).
- Quick instructions for adding periodic Pinterest drops.
- Markdown index table (`ID | File / URL | Category | Key Takeaway | Licence / Attribution | Date Added`) with an example row format.

- [ ] **Step 2: Create `.gitkeep` files for empty reference directories**

Create `.gitkeep` in `reference/pinterest/ui-patterns/`, `reference/pinterest/motion/`, `reference/pinterest/style-color/`, and `reference/character/`.

- [ ] **Step 3: Verify Task 3**

Run:
```bash
ls -1 reference/README.md reference/pinterest/ui-patterns/.gitkeep reference/pinterest/motion/.gitkeep reference/pinterest/style-color/.gitkeep reference/character/.gitkeep
```
Expected: All 5 files exist.

- [ ] **Step 4: Commit Task 3**

```bash
git add reference/
git commit -m "docs(reference): add Pinterest and character reference structure"
```

---

### Task 4: Scaffold All 11 Structured `monman` Product Templates (`docs/product/*.md`)

**Files:**
- Create: `docs/product/product-brief.md`
- Create: `docs/product/design-research.md`
- Create: `docs/product/user-flows.md`
- Create: `docs/product/screen-inventory.md`
- Create: `docs/product/design-tokens.md`
- Create: `docs/product/component-spec.md`
- Create: `docs/product/screen-spec.md`
- Create: `docs/product/animation-spec.md`
- Create: `docs/product/asset-manifest.md`
- Create: `docs/product/architecture.md`
- Create: `docs/product/qa-checklist.md`

**Interfaces:**
- Consumes: Milestone IDs (`M2`–`M5`) from `workpath/milestones.md` and reference index from `reference/README.md`.
- Produces: Complete 11-file structured empty template scaffold for `monman` ready for Milestone 2–5 execution.

- [ ] **Step 1: Create M2 product & research templates (`product-brief.md`, `design-research.md`, `user-flows.md`, `screen-inventory.md`)**

Each template must include:
- Header metadata (`Product: monman`, `Milestone: M2`, `Status: Template (Pending)`).
- Structured sections/tables matching `docs/android-first-ai-prototype-workflow.md` (Phase 1 & Phase 2), with `design-research.md` linking to `reference/README.md`.

- [ ] **Step 2: Create M3 design system templates (`design-tokens.md`, `component-spec.md`)**

Include:
- `design-tokens.md`: Token mapping tables (`Penpot Token | Value | Compose Theme Property`) for colors, typography, 4dp spacing scale, corner radius, elevation, light/dark rules.
- `component-spec.md`: Component specification template (variants, states, accessibility semantics, Compose composable name).

- [ ] **Step 3: Create M4 screen, motion, asset, & architecture templates (`screen-spec.md`, `animation-spec.md`, `asset-manifest.md`, `architecture.md`)**

Include:
- `screen-spec.md`: Per-screen template (purpose, entry/exit nav, hierarchy, sample data, insets, gestures, loading/empty/error/disabled/success states, a11y, motion intent).
- `animation-spec.md`: Motion intent table separating Rive, Lottie, and native Compose animations.
- `asset-manifest.md`: Rive (`.riv`, artboard, state machine, inputs, triggers/events, default state) and Lottie/SVG/Font registry with licence tracking.
- `architecture.md`: Module layout (`app/`, `core/`, `feature/`, `assets/`), state management, navigation, and Penpot-to-Compose deviation log.

- [ ] **Step 4: Create M5 QA template (`qa-checklist.md`)**

Include:
- Build & emulator metadata, Definition of Done checklist from `android-first-ai-prototype-workflow.md` Section 7, minimum interaction test matrix, screenshot comparison log, Compose UI Test & Maestro results table.

- [ ] **Step 5: Verify all 11 templates & cross-links**

Run:
```bash
ls -1 docs/product/ | wc -l
ls -1 docs/product/product-brief.md docs/product/design-research.md docs/product/user-flows.md docs/product/screen-inventory.md docs/product/design-tokens.md docs/product/component-spec.md docs/product/screen-spec.md docs/product/animation-spec.md docs/product/asset-manifest.md docs/product/architecture.md docs/product/qa-checklist.md
```
Expected: `11` files in `docs/product/`, all present and non-empty.

- [ ] **Step 6: Commit Task 4**

```bash
git add docs/product/
git commit -m "docs(product): scaffold 11 structured monman product templates"
```
