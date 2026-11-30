# Visual Reference Protocol

Standard protocol for collecting, naming, indexing, and synthesizing periodic visual references (UI patterns, motion studies, color/style moodboards, and character studies) so AI agents and designers share a single, licence-safe inspiration library.

---

## Mandatory IP & Asset-Isolation Rules

1. **Inspiration only — never copy directly into production.** All files in `reference/` exist strictly to inform layout analysis in `docs/product/design-research.md` and original design authoring in Penpot.
2. **Zero direct bundling.** Never copy, trace 1:1, or bundle third-party screenshots, illustrations, icons, photos, fonts, or animations from `reference/` into `android-app/`, `assets/`, or any shipped build.
3. **Original or explicitly licensed production assets only.** Every production visual must either be authored originally (Penpot, Inkscape, Rive) or sourced under a verified permissive licence recorded in `docs/product/asset-manifest.md`.
4. **No unindexed references.** An agent must not cite or rely on any file in `reference/` that is missing an entry in `reference/README.md`. Flag unindexed files during M2/design review and index them before use.
5. **Respect platform access boundaries.** Gather references from public pages, saved boards, or user-provided exports; never bypass logins, paywalls, or anti-bot gates.

---

## Directory Structure

```text
reference/
├── README.md                   # Canonical master index (required for all files below)
├── pinterest/
│   ├── ui-patterns/            # Navigation, cards, lists, sheets, forms, empty/error states
│   ├── motion/                 # Micro-interactions, transitions, gesture feedback clips
│   └── style-color/            # Color palettes, typography pairings, surface/elevation studies
└── character/                  # Mascot proportions, expression sheets, pose & state ideas
```

---

## Naming Convention

Name every file deterministically when adding it to `reference/`:

```text
YYYY-MM-DD_<category>_<short-kebab-topic>_<nn>.<ext>
```

- `YYYY-MM-DD`: Date added to the repository.
- `<category>`: Matches the subfolder (`ui-patterns`, `motion`, `style-color`, or `character`).
- `<short-kebab-topic>`: Concise 2–5 word topic slug in lowercase kebab-case (e.g., `bottom-sheet-filters`, `empty-state-illustration`, `spring-tab-switch`, `mascot-celebration-pose`).
- `<nn>`: Zero-padded sequence (`01`, `02`, ...).
- `<ext>`: Lightweight web/media formats only (`.png`, `.jpg`, `.webp`, `.gif`, `.mp4`). Keep motion clips short and trimmed; avoid committing multi-megabyte raw recordings.

Examples:
- `reference/pinterest/ui-patterns/2026-12-01_ui-patterns_card-list-hierarchy_01.png`
- `reference/pinterest/motion/2026-12-01_motion_pull-refresh-bounce_01.gif`
- `reference/pinterest/style-color/2026-12-01_style-color_warm-neutral-surface_01.jpg`
- `reference/character/2026-12-01_character_idle-happy-alert-sheet_01.png`

---

## Periodic Intake Workflow

Run this cycle whenever adding new inspiration batches (initially during **M2**, and periodically whenever new screens or character states are explored):

1. **Curate & Save:** Save only relevant, high-signal examples into the matching `reference/` subfolder using the naming convention above.
2. **Index in `reference/README.md`:** Add one row per file using the canonical index schema below. Do not leave orphan files.
3. **Synthesize in `docs/product/design-research.md`:** Extract concrete design takeaways (hierarchy, spacing rhythm, state handling, motion intent) citing the `reference/README.md` IDs (e.g., `REF-UI-001`).
4. **Translate in Penpot:** Author original tokens, components, and frames in Penpot Cloud based on `design-research.md`—never paste reference screenshots as final UI layers.
5. **Prune Stale Clutter:** Archive or remove superseded references that no longer align with the approved visual direction, updating `reference/README.md` status accordingly.

---

## Canonical `reference/README.md` Index Schema

Every project's `reference/README.md` must maintain this table structure so agents can query references deterministically:

```markdown
# Visual Reference Index

> **Rule:** Inspiration only. Never copy third-party files from `reference/` into `android-app/` or production assets without explicit licence verification in `docs/product/asset-manifest.md`.

| ID | Date Added | Category | File | Source / Origin | What to Learn | Target Flow / Component | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `REF-UI-001` | `2026-12-01` | `ui-patterns` | `[file](./pinterest/ui-patterns/2026-12-01_ui-patterns_example_01.png)` | `<URL or board note>` | `<Specific layout/hierarchy takeaway>` | `<Screen / component>` | `Synthesized` |
| `REF-MOT-001` | `2026-12-01` | `motion` | `[file](./pinterest/motion/2026-12-01_motion_example_01.gif)` | `<URL or board note>` | `<Timing, easing, or gesture feedback>` | `<Transition / micro-interaction>` | `Pending Review` |
| `REF-STY-001` | `2026-12-01` | `style-color` | `[file](./pinterest/style-color/2026-12-01_style-color_example_01.jpg)` | `<URL or board note>` | `<Palette contrast, surface depth, type scale>` | `<Design tokens / theme>` | `Synthesized` |
| `REF-CHR-001` | `2026-12-01` | `character` | `[file](./character/2026-12-01_character_example_01.png)` | `<URL or board note>` | `<Silhouette clarity, expression readability>` | `<Rive character states>` | `Pending Review` |
```

### ID Prefixes

- `REF-UI-NNN` — `pinterest/ui-patterns/`
- `REF-MOT-NNN` — `pinterest/motion/`
- `REF-STY-NNN` — `pinterest/style-color/`
- `REF-CHR-NNN` — `character/`

### Allowed `Status` Values

- `Pending Review` — Indexed, not yet analyzed in `docs/product/design-research.md`.
- `Synthesized` — Key learnings captured in `docs/product/design-research.md`.
- `Archived` — Superseded by newer direction; retained only for historical context.
