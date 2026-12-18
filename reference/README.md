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
| `REF-CHR-001` | `2026-12-03` | `character` | [pinterest1.jpg](./character/pinterest1.jpg) | Inspiration only — Pinterest (user drop) | Geometric flat character with bold color blocks, expressive closed-eye laugh & pose variations | Mascot expressions & celebration states | `Pending Review` |
| `REF-CHR-002` | `2026-12-03` | `character` | [pinterest2.jpg](./character/pinterest2.jpg) | Inspiration only — Pinterest (user drop) | Minimalist 2-tone line-art + flat fill characters in everyday scenes on warm neutral background | Empty states & financial habit scenes | `Pending Review` |
| `REF-CHR-003` | `2026-12-03` | `character` | [pinterest3.jpg](./character/pinterest3.jpg) | Inspiration only — Pinterest (user drop) | Friendly flat character portraits with consistent round cheek highlights and simple facial shapes | Profile/avatar presets & reaction states | `Pending Review` |
| `REF-CHR-004` | `2026-12-03` | `character` | [pinterest4.jpg](./character/pinterest4.jpg) | Inspiration only — Pinterest (user drop) | Crisp black-and-orange duotone spot illustration grid for compact action vignettes | Empty states, tips cards & goal vignettes | `Pending Review` |
| `REF-UI-001` | `2026-12-03` | `ui-patterns` | [mobile-ui1.jpg](./pinterest/ui-patterns/mobile-ui1.jpg) | Inspiration only — Pinterest (user drop) | Clean white surface, high-contrast black + lime CTAs, 2-column quick-amount grid, rounded cards | Onboarding, quick-add amount & home | `Pending Review` |
| `REF-UI-002` | `2026-12-03` | `ui-patterns` | [mobile-ui2.jpg](./pinterest/ui-patterns/mobile-ui2.jpg) | Inspiration only — Pinterest (user drop) | Curved top header, total balance & expense summary, circular category icons, bar chart & card carousel | Dashboard, wallet, analytics & transfer | `Pending Review` |
| `REF-STY-001` | `2026-12-03` | `style-color` | [color1.jpg](./pinterest/style-color/color1.jpg) | Inspiration only — Pinterest (user drop) | High-energy cyan (`#00BCC8`) + neon lime (`#D0FF00`) duo with bold dark display typography | Accent highlights & CTA contrast | `Pending Review` |
| `REF-STY-002` | `2026-12-03` | `style-color` | [color2.jpg](./pinterest/style-color/color2.jpg) | Inspiration only — Pinterest (user drop) | Warm eggshell (`#F5EBE1`) surface with bottle green (`#003223`), salad green (`#8CC850`), pumpkin orange (`#FF6400`) | Light surface, income green & expense orange | `Pending Review` |
| `REF-STY-003` | `2026-12-03` | `style-color` | [color3.jpg](./pinterest/style-color/color3.jpg) | Inspiration only — Pinterest (user drop) | Cream (`#F3E8CC`) + forest green (`#19532B`) paired with sunshine (`#FFCA26`), kiwi (`#9ABC04`), carrot (`#F86015`), tomato (`#D42518`) | Category tags & semantic budget status | `Pending Review` |
| `REF-STY-004` | `2026-12-03` | `style-color` | [color4.jpg](./pinterest/style-color/color4.jpg) | Inspiration only — Pinterest (user drop) | Fintech UI palette application (emerald, warm yellow, bright blue, deep navy) on action tiles & stacked cards | Action tiles, card stack & button hierarchy | `Pending Review` |
| `REF-STY-005` | `2026-12-03` | `style-color` | [color5.jpg](./pinterest/style-color/color5.jpg) | Inspiration only — Pinterest (user drop) | Fresh mint (`#EBFFF3`) + cultured off-white (`#F5F5F5`) surfaces with dark moss green (`#486C26`) and gold (`#FFD600`) | Light background surfaces & savings accents | `Pending Review` |
| `REF-MOT-001` | `2026-12-03` | `motion` | [vid1.mp4](./pinterest/motion/vid1.mp4) | Inspiration only — Pinterest (user drop) | Motion study clip (review timing, easing, transitions, and gesture feedback) | Screen transitions & micro-interactions | `Pending Review` |
| `REF-MOT-002` | `2026-12-03` | `motion` | [vid2.mp4](./pinterest/motion/vid2.mp4) | Inspiration only — Pinterest (user drop) | Motion study clip (review timing, easing, transitions, and gesture feedback) | Screen transitions & micro-interactions | `Pending Review` |
| `REF-MOT-003` | `2026-12-03` | `motion` | [vid3.mp4](./pinterest/motion/vid3.mp4) | Inspiration only — Pinterest (user drop) | Motion study clip (review timing, easing, transitions, and gesture feedback) | Screen transitions & micro-interactions | `Pending Review` |
| `REF-MOT-004` | `2026-12-03` | `motion` | [vid4.mp4](./pinterest/motion/vid4.mp4) | Inspiration only — Pinterest (user drop) | Motion study clip (review timing, easing, transitions, and gesture feedback) | Screen transitions & micro-interactions | `Pending Review` |
| `REF-MOT-005` | `2026-12-03` | `motion` | [vid6.mp4](./pinterest/motion/vid6.mp4) | Inspiration only — Pinterest (user drop) | Motion study clip (review timing, easing, transitions, and gesture feedback) | Screen transitions & micro-interactions | `Pending Review` |
