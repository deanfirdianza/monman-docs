# `monman` Visual Reference Library

Central index and storage structure for periodic visual inspiration drops (Pinterest boards, UI/motion studies, color/style moodboards, and character/mascot studies) supporting `monman` product design.

Follows the canonical protocol in [reference-protocol.md](../workpath/reference-protocol.md) and M2 deliverables in [milestones.md](../workpath/milestones.md).

---

## Mandatory IP, Licence & Attribution Rules

1. **Inspiration only — never copy directly into production.** Every file in `reference/` exists strictly to inform layout analysis in `docs/product/design-research.md` and original design authoring in Penpot.
2. **Zero direct bundling.** Never copy, trace 1:1, or bundle third-party screenshots, illustrations, icons, photos, fonts, or animations from `reference/` into `android-app/`, `assets/`, or any shipped build.
3. **Original or explicitly licensed production assets only.** All production visuals must be authored originally (Penpot, Inkscape, Rive) or sourced under a verified permissive licence recorded in `docs/product/asset-manifest.md`.
4. **No unindexed references.** Never cite or rely on any file in `reference/` unless it has a matching row in the [Visual Reference Index](#visual-reference-index) below with source and licence/inspiration-only attribution recorded.
5. **Respect platform access boundaries.** Save references only from public pages, saved boards, or user-provided exports; never bypass logins, paywalls, or anti-bot gates.

---

## Folder Layout

```text
reference/
├── README.md                   # Canonical master index (every file below must be listed here)
├── pinterest/
│   ├── ui-patterns/            # Navigation, cards, lists, sheets, forms, empty/error states
│   ├── motion/                 # Micro-interactions, transitions, gesture feedback clips
│   └── style-color/            # Color palettes, typography pairings, surface/elevation studies
└── character/                  # Mascot proportions, expression sheets, pose & state ideas
```

- [pinterest/ui-patterns/](./pinterest/ui-patterns/) — Screen layouts, navigation patterns, cards, sheets, forms, empty/error states
- [pinterest/motion/](./pinterest/motion/) — Micro-interactions, transitions, gesture feedback clips
- [pinterest/style-color/](./pinterest/style-color/) — Color palettes, typography pairings, surface/elevation moodboards
- [character/](./character/) — Character/mascot silhouettes, expression sheets, pose and state ideas

---

## Periodic Drop Instructions

Run this cycle during M2 and whenever new `monman` screens, flows, or character states are explored:

1. **Name and save the file deterministically** into the matching subfolder:
   ```text
   YYYY-MM-DD_<category>_<short-kebab-topic>_<nn>.<ext>
   ```
   - `YYYY-MM-DD`: Date added to the repository.
   - `<category>`: `ui-patterns`, `motion`, `style-color`, or `character`.
   - `<short-kebab-topic>`: 2–5 word lowercase kebab-case slug (e.g., `bottom-sheet-filters`, `pull-refresh-bounce`, `warm-neutral-surface`, `mascot-alert-pose`).
   - `<nn>`: Zero-padded sequence (`01`, `02`, ...).
   - `<ext>`: Lightweight media only (`.png`, `.jpg`, `.webp`, `.gif`, `.mp4`); trim motion clips to keep file sizes small.
2. **Add an index row** to the [Visual Reference Index](#visual-reference-index) using the next sequential ID prefix:
   - `REF-UI-NNN` — [pinterest/ui-patterns/](./pinterest/ui-patterns/)
   - `REF-MOT-NNN` — [pinterest/motion/](./pinterest/motion/)
   - `REF-STY-NNN` — [pinterest/style-color/](./pinterest/style-color/)
   - `REF-CHR-NNN` — [character/](./character/)
3. **Record source & licence/attribution** in `Source / Origin` (source URL or Pinterest board note, creator credit if known, and `Inspiration only` status).
4. **Synthesize learnings** in `docs/product/design-research.md` citing the reference ID (e.g., `REF-UI-001`), then update `Status` from `Pending Review` to `Synthesized`.
5. **Translate originally in Penpot** and prune outdated references by marking `Status` as `Archived` (or removing superseded files and their rows).

### Allowed `Status` Values

- `Pending Review` — Indexed, not yet analyzed in `docs/product/design-research.md`.
- `Synthesized` — Key learnings captured in `docs/product/design-research.md`.
- `Archived` — Superseded by newer direction; retained only for historical context.

### Example Row Format

Illustrative template rows (these example files do not exist in the repository):

| ID | Date Added | Category | File | Source / Origin | What to Learn | Target Flow / Component | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `REF-UI-001` | `2026-12-01` | `ui-patterns` | [2026-12-01_ui-patterns_example_01.png](./pinterest/ui-patterns/2026-12-01_ui-patterns_example_01.png) | Inspiration only — Pinterest board (`<URL or board note>`) | `<Specific layout/hierarchy takeaway>` | `<Screen / component>` | `Synthesized` |
| `REF-MOT-001` | `2026-12-01` | `motion` | [2026-12-01_motion_example_01.gif](./pinterest/motion/2026-12-01_motion_example_01.gif) | Inspiration only — Pinterest board (`<URL or board note>`) | `<Timing, easing, or gesture feedback>` | `<Transition / micro-interaction>` | `Pending Review` |
| `REF-STY-001` | `2026-12-01` | `style-color` | [2026-12-01_style-color_example_01.jpg](./pinterest/style-color/2026-12-01_style-color_example_01.jpg) | Inspiration only — Pinterest board (`<URL or board note>`) | `<Palette contrast, surface depth, type scale>` | `<Design tokens / theme>` | `Synthesized` |
| `REF-CHR-001` | `2026-12-01` | `character` | [2026-12-01_character_example_01.png](./character/2026-12-01_character_example_01.png) | Inspiration only — Character study (`<URL or creator note>`) | `<Silhouette clarity, expression readability>` | `<Rive character states>` | `Pending Review` |

---

## Visual Reference Index

> **Rule:** Inspiration only. Never copy third-party files from `reference/` into `android-app/` or production assets without explicit licence verification in `docs/product/asset-manifest.md`.

| ID | Date Added | Category | File | Source / Origin | What to Learn | Target Flow / Component | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
<!-- Add one row per indexed file in reference/ using clickable Markdown links: [filename](./relative/path/to/file.ext) -->
