# Android-First AI + MCP Workpath

A reusable, zero-budget playbook for building interactive mobile-app prototypes directly in **Kotlin + Jetpack Compose**, backed by **Penpot** for visual design, **MCP** integrations for agent-assisted inspection and verification, **Rive** and **Lottie** for portable motion assets, and **Compose UI Test + Maestro** for real-device QA.

> **Core rule:** Never build a throwaway HTML/React mockup and plan to rewrite it later. The prototype runs in native Jetpack Compose from day one so every validated screen, token, component, and interaction carries directly into production.

---

## Core Principles

1. **Jetpack Compose is the prototype runtime.** All prototype screens run natively on Android.
2. **Penpot Cloud is the design workspace.** Layouts, visual direction, components, and design tokens originate in Penpot.
3. **Portable assets stay portable.** Use Rive (`.riv`) for interactive character state machines and Lottie/dotLottie for reusable decorative, loading, empty, and success motion.
4. **Use native Compose for app behavior.** Navigation, layout transitions, gestures, bottom sheets, and state-driven UI use native Compose APIs—never WebViews as UI substitutes.
5. **Single source of truth.** Product briefs, tokens, component specs, asset manifests, and interaction contracts live in version-controlled Markdown alongside code.
6. **AI output is not done when it renders.** Every screen must be built with Gradle, inspected on an Android emulator, compared visually against Penpot, and tested for real interactions.
7. **Zero-budget first.** Default to free tiers and open-source tools, and explicitly verify plan limits, export restrictions, attribution rules, and asset licences before depending on any tool or asset.

---

## Directory Map

Keep process playbooks (`workpath/`), product specifications (`docs/product/`), visual references (`reference/`), and Android source (`android-app/`) cleanly separated so `workpath/` remains portable across projects.

```text
<project-root>/
├── workpath/                       # Reusable, project-agnostic playbook (copy to any project)
│   ├── README.md                   # Overview, directory map, adoption guide, quick-start
│   ├── milestones.md               # Canonical M1–M5 definitions, binary DoD, verification gates
│   ├── mcp-toolchain.md            # Toolchain matrix, verified local baseline, M1 gates, licences
│   ├── reference-protocol.md       # Reference intake, naming, indexing, IP/licensing boundaries
│   └── agent-rules/                # Portable AI agent rules & specialist workflows
│       └── *.md
├── docs/
│   └── product/                    # Project-specific product, design, and architecture specs
│       ├── product-brief.md        # M2: Problem, target users, MVP boundary, NFRs
│       ├── user-flows.md           # M2: Primary and returning-user journeys
│       ├── screen-inventory.md     # M2: In-scope screens mapped to user flows
│       ├── design-research.md      # M2: Synthesized learnings from reference/
│       ├── design-tokens.md        # M3: Color, type, spacing, radius, elevation tokens
│       ├── component-spec.md       # M3: Reusable component contracts and states
│       ├── screen-spec.md          # M4: Per-screen layout, insets, states, motion intent
│       ├── animation-spec.md       # M4: Rive state machines, Lottie specs, Compose motion
│       ├── asset-manifest.md       # M4: Asset inventory, sources, licences, renderer notes
│       ├── architecture.md         # M4: Module boundaries, state management, navigation
│       └── qa-checklist.md         # M5: Visual QA comparisons, test logs, known deviations
├── reference/                      # Curated visual inspiration only (never copied to prod)
│   ├── README.md                   # Canonical index of all reference files
│   ├── pinterest/
│   │   ├── ui-patterns/            # Layout, navigation, cards, forms, states
│   │   ├── motion/                 # Interaction and transition inspiration
│   │   └── style-color/            # Color harmony, typography, surface moodboards
│   └── character/                  # Mascot/character expression and pose studies
└── android-app/                    # Native Kotlin + Jetpack Compose project (created in M1)
    ├── app/
    ├── core/                       # design-system, ui-components, navigation, animation
    ├── feature/                    # Screen/journey modules or packages
    └── assets/                     # rive/, lottie/, svg/, fonts/ (licensed & manifest-tracked)
```

---

## Adopting `workpath/` in a New Android Project

1. **Copy the reusable folder:** Copy `workpath/` into the root of your new repository without adding project-specific names, tokens, or screens inside `workpath/`.
2. **Initialize project directories:** Create empty `docs/product/` and `reference/` directories (`reference/pinterest/{ui-patterns,motion,style-color}/`, `reference/character/`, and `reference/README.md`).
3. **Export agent rules into your AI harness:**
   - For always-on project guardrails, copy or symlink the core rule files from `workpath/agent-rules/*.md` into `.agents/rules/` (or your agent harness's equivalent rules directory).
   - For on-demand specialist workflows, package or symlink role guides from `workpath/agent-rules/*.md` into `.agents/skills/<skill-name>/SKILL.md` (adding required frontmatter if your harness expects it).
   - Keep `workpath/agent-rules/` as the canonical source of truth so process improvements stay portable across repositories.
4. **Track project decisions outside `workpath/`:** Write all product briefs, token values, screen specs, and QA logs inside `docs/product/`.

---

## Quick-Start Order

Do not install, design, and implement everything at once. Follow the sequential milestones in [milestones.md](./milestones.md), verifying every gate before advancing:

| Milestone | Name | Core Outcome | Reference |
| :--- | :--- | :--- | :--- |
| **M1** | MCP & Toolchain Foundation | Git active; Penpot Cloud + MCP verified; Android SDK, emulator, `adb`, Gradle, Android CLI/MCP, and Maestro verified; blank Compose app launches on emulator | [milestones.md#m1](./milestones.md#m1--mcp--toolchain-foundation), [mcp-toolchain.md](./mcp-toolchain.md) |
| **M2** | Product Definition & Visual Reference | `product-brief.md`, `user-flows.md`, `screen-inventory.md`, indexed `reference/` -> `design-research.md` | [milestones.md#m2](./milestones.md#m2--product-definition--visual-reference), [reference-protocol.md](./reference-protocol.md) |
| **M3** | Design System & Token Sync | Penpot design library + `design-tokens.md` + `component-spec.md` + 1:1 Compose `Theme.kt` mapping | [milestones.md#m3](./milestones.md#m3--design-system--token-sync) |
| **M4** | Vertical Slice & Animation Proof | `screen-spec.md`, `animation-spec.md`, `asset-manifest.md`, `architecture.md`, 1 core Compose screen E2E, 1 Rive `.riv` state-machine proof + 1 Lottie proof on emulator | [milestones.md#m4](./milestones.md#m4--vertical-slice--animation-proof) |
| **M5** | Professional Prototype & Visual QA | All MVP screens + all UI states, native Compose transitions/gestures, Compose UI tests, Maestro E2E flows, Penpot screenshot parity in `qa-checklist.md` | [milestones.md#m5](./milestones.md#m5--professional-prototype--visual-qa) |
