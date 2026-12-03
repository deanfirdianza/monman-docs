# AGENTS.md — `monman` Workspace Architecture

This workspace uses a **layered Android-First AI Design-to-Prototype** setup (Penpot + MCP -> Kotlin + Jetpack Compose + Rive/Lottie + Emulator/Maestro QA).

## Workspace Folder Architecture

```text
monman/
├── AGENTS.md                          # Root workspace guide & folder architecture outline
├── workpath/                          # LAYER 1: Reusable & project-agnostic (safe to copy to other Android projects)
│   ├── README.md                      # Adoption guide & how to export rules to .agents/rules/ or .agents/skills/
│   ├── milestones.md                  # Milestone gates M1–M5 with Definition of Done & verification commands
│   ├── mcp-toolchain.md               # MCP & CLI toolchain matrix, M1 setup gates, & zero-budget/licence checks
│   ├── reference-protocol.md          # Naming, indexing, & IP rules for periodic visual references
│   └── agent-rules/                   # Modular, export-ready rule drafts
│       ├── 01-core-workflow.md        # Core workflow, M1–M5 gates, & evidence rules
│       ├── 02-penpot-to-compose.md    # Penpot MCP inspection & Compose token/component mapping
│       ├── 03-animation-assets.md     # Rive, Lottie, Compose Animation, & asset licensing rules
│       └── 04-visual-qa-testing.md    # Emulator screenshot QA, Compose UI Test, & Maestro loop
├── docs/                              # LAYER 2: Product & workflow documentation
│   ├── android-first-ai-prototype-workflow.md  # Source methodology document
│   ├── product/                       # monman-specific product specs (11 structured templates, M2–M5)
│   │   ├── product-brief.md           # M2: Product definition, journeys, & MVP boundary
│   │   ├── design-research.md         # M2: UI pattern research & reference synthesis
│   │   ├── user-flows.md              # M2: Core user journeys & state transitions
│   │   ├── screen-inventory.md        # M2: In-scope screens & navigation map
│   │   ├── design-tokens.md           # M3: Penpot -> Compose theme token mapping
│   │   ├── component-spec.md          # M3: Reusable component variants, states, & a11y
│   │   ├── screen-spec.md             # M4: Per-screen layout, insets, gestures, & states
│   │   ├── animation-spec.md          # M4: Motion intent & Rive/Lottie/Compose split
│   │   ├── asset-manifest.md          # M4: Asset registry, Rive contracts, & licence log
│   │   ├── architecture.md            # M4: Android module layout, UDF state, & deviation log
│   │   └── qa-checklist.md            # M5: Visual QA, Compose UI Test, & Maestro verification log
│   └── superpowers/                   # Design specs & implementation plans
├── reference/                         # LAYER 3: Periodic visual & character references for monman
│   ├── README.md                      # Canonical index (`REF-*-NNN`) & attribution/licence log
│   ├── character/                     # Character & mascot visual references
│   └── pinterest/                     # Periodic Pinterest reference drops
│       ├── ui-patterns/               # Navigation, cards, forms, states
│       ├── motion/                    # Transitions, micro-interactions, character motion
│       └── style-color/               # Palettes, typography, surface & elevation moodboards
└── android-app/                       # (Planned in M1/M4) Native Kotlin + Jetpack Compose project
```

## Core Workspace Rules for Agents

1. **Preserve Layer Separation:**
   - `workpath/` and `workpath/agent-rules/` are **strictly project-agnostic**. Never add `monman`-specific screen names, copy, tokens, or product assumptions inside `workpath/`.
   - All `monman`-specific specs belong in `docs/product/`, and visual references belong in `reference/`.
2. **Follow Milestone Gates (`M1`–`M5`):**
   - Check `workpath/milestones.md` before starting work. Do not jump into full app implementation before toolchain/MCP readiness (`M1`), product & research (`M2`), and design tokens (`M3`) are verified.
3. **Treat `reference/` as Inspiration Only:**
   - Index new periodic drops in `reference/README.md` following `workpath/reference-protocol.md`. Never copy third-party Pinterest assets directly into `android-app/` without licence verification and `docs/product/asset-manifest.md` tracking.
4. **Native Compose Runtime & Evidence-Based QA:**
   - Build prototypes directly in Kotlin + Jetpack Compose (never throwaway HTML/React mockups).
   - Never claim a build, emulator launch, or test passed without running it and checking the output.
5. **Exporting Agent Rules:**
   - To activate rules in this or another Android workspace, copy `workpath/agent-rules/*.md` into `.agents/rules/` (or `.agents/skills/`).
