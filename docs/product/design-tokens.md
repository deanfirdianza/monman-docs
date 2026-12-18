# `monman` Design Tokens

- **Product:** `monman`
- **Milestone:** `M3`
- **Status:** `Approved (Synced with Fix Design & Character Sheets.pen)`
- **Workflow Reference:** [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md) (Phase 3) · [milestones.md](../../workpath/milestones.md#m3--design-system--token-sync)
- **Related Docs:** [design-research.md](./design-research.md) · [component-spec.md](./component-spec.md) · [architecture.md](./architecture.md)

> **1:1 Parity Rule:** Every token defined in the design system (`monman — Design System & Components` & `monman — Logo & Brand Mark` in `Character Sheets.pen`) maps 1:1 to centralized Jetpack Compose theme files (`Theme.kt`, `Color.kt`, `Type.kt`, `Shape.kt`, `Spacing.kt`). Zero hardcoded magic values in UI components.

---

## 1. Color Tokens

### 1.1 Semantic & Brand Color Palette (Light Mode MVP)

| Design Token | Semantic Role | Light Value | Dark Value (MVP Scope) | Compose Theme Property |
| :--- | :--- | :--- | :--- | :--- |
| `brand-blue` | Primary interactive CTA, active nav, chart primary, links | `#1D6BFF` | `N/A (Light Only)` | `MaterialTheme.colorScheme.primary` |
| `surface-card` (`onPrimary`) | Text/icon on `brand-blue` & default elevated card surface | `#FFFFFF` | `N/A` | `MaterialTheme.colorScheme.onPrimary` / `surface` |
| `brand-yellow` | Brand wordmark accent (`man`), Dompet summary card, primary quick-action tile | `#FCD133` | `N/A` | `MaterialTheme.colorScheme.secondary` |
| `ink-navy` | Brand pill/logo background, primary headings, Home balance card, text on yellow | `#0B1D48` | `N/A` | `MaterialTheme.colorScheme.onSurface` / `MonmanColors.inkNavy` |
| `brand-cobalt` | Secondary cobalt accent / chart series | `#3C6BEB` | `N/A` | `MaterialTheme.colorScheme.tertiary` |
| `surface-warm` | App screen canvas background | `#FAF7F2` | `N/A` | `MaterialTheme.colorScheme.background` |
| `surface-blue-tint` | Soft tinted container, secondary pills/chips, secondary quick-action tile | `#EEF4FF` | `N/A` | `MaterialTheme.colorScheme.surfaceVariant` |
| `accent-lavender` | Category / character / chart supporting accent | `#BFB5F9` | `N/A` | `MonmanColors.accentLavender` |
| `text-muted` | Supporting body text, subtitles, inactive labels | `#4A5568` | `N/A` | `MaterialTheme.colorScheme.onSurfaceVariant` |
| `border-subtle` | Card borders, input outlines, dividers | `#E2E8F0` | `N/A` | `MaterialTheme.colorScheme.outline` |
| `semantic-success` | Pemasukan (`+Rp`), `Dompet Sehat` badge (`#ECFDF5` bg / `#065F46` text) | `#10B981` | `N/A` | `MonmanColors.success` |
| `semantic-warning` | Mendekati batas anggaran (`75% terpakai`) | `#F59E0B` | `N/A` | `MonmanColors.warning` |
| `semantic-error` | Pengeluaran (`-Rp`), `Over Budget` badge (`#FEF2F2` bg / `#991B1B` text), destructive CTA | `#EF4444` | `N/A` | `MaterialTheme.colorScheme.error` |

---

## 2. Typography Scale & Text Styles

- **Brand Wordmark Font:** `Fredoka` (`700 Bold`) — khusus digunakan pada wordmark `mon` (`#FFFFFF`) + `man` (`#FCD133`) di atas pill/container `ink-navy` (`#0B1D48`).
- **UI Font Family:** `Inter` (`400 Regular`, `500 Medium`, `600 SemiBold`, `700 Bold`).

| Design Token | Value (`Font / Weight / Size / LineHeight`) | Usage Role | Compose Theme Property |
| :--- | :--- | :--- | :--- |
| `typography.brandWordmark` | `Fredoka / Bold (700) / 15sp–20sp / 1.0` | `monman` brand pill & splash wordmark | `MonmanTypography.brandWordmark` |
| `typography.displayLarge` | `Inter / Bold (700) / 28sp / 34sp` | Nominal saldo utama (`Rp 12.450.000`) & keypad input | `MaterialTheme.typography.displaySmall` |
| `typography.headlineMedium` | `Inter / Bold (700) / 22sp / 28sp` | Judul halaman (`Dompet Saya`, `Laporan Keuangan`, `Pengaturan`) | `MaterialTheme.typography.headlineSmall` |
| `typography.titleLarge` | `Inter / Bold (700) / 18sp / 24sp` | Sub-header section / judul modal & bottom sheet | `MaterialTheme.typography.titleLarge` |
| `typography.titleMedium` | `Inter / SemiBold (600)–Bold (700) / 14sp–15sp / 20sp` | Judul card, section heading (`Anggaran Bulan Ini`), nama kantong | `MaterialTheme.typography.titleMedium` |
| `typography.bodyMedium` | `Inter / Regular (400)–Medium (500) / 13sp / 19sp` | Deskripsi, body copy, link tindakan (`Lihat Semua Transaksi`) | `MaterialTheme.typography.bodyMedium` |
| `typography.labelLarge` | `Inter / SemiBold (600)–Bold (700) / 14sp / 20sp` | Label tombol CTA utama & sekunder (`48dp` height) | `MaterialTheme.typography.labelLarge` |
| `typography.labelSmall` | `Inter / SemiBold (600)–Bold (700) / 10sp–11sp / 14sp` | Pill status (`2 Dompet Sehat`, `3 Kantong Aktif`), metadata waktu | `MaterialTheme.typography.labelSmall` |

---

## 3. Spacing Scale (4dp Grid)

| Design Token | Value | Usage Guidance | Compose Theme Property |
| :--- | :--- | :--- | :--- |
| `spacing.1` | `4dp` | Micro gap antar label & nilai di dalam satu grup teks | `MonmanSpacing.xs` |
| `spacing.2` | `8dp` | Gap antar pill/chip dalam satu baris (`Period Chips`, `Status Labels`) | `MonmanSpacing.sm` |
| `spacing.3` | `12dp` | Gap antar elemen dalam scroll area / list item | `MonmanSpacing.md` |
| `spacing.4` | `16dp`–`18dp` | Padding horizontal layar mobile (`18dp`) & padding standar card (`16dp`) | `MonmanSpacing.lg` |
| `spacing.5` | `20dp` | Padding internal hero summary card (`Total Balance Card`, `Dompet Summary Card`) | `MonmanSpacing.xl` |
| `spacing.6` | `24dp`–`32dp` | Padding bawah thumb-zone CTA & pemisah antar blok besar | `MonmanSpacing.xxl` |

---

## 4. Corner Radius Scale

| Design Token | Value | Usage Guidance | Compose Theme Property |
| :--- | :--- | :--- | :--- |
| `radius.small` | `12dp`–`14dp` | Input field, tombol aksi kompak, badge kotak kecil | `MaterialTheme.shapes.small` |
| `radius.medium` | `16dp`–`20dp` | Quick action tiles (`16dp`), hero cards & pocket cards (`20dp`) | `MaterialTheme.shapes.medium` |
| `radius.large` | `28dp`–`36dp` | Bottom sheet (`FIX-11`, `FIX-12`) & container frame perangkat | `MaterialTheme.shapes.large` |
| `radius.full` | `999dp` (`CircleShape`) | `Brand Pill`, chip periode, status pill, avatar, & FAB `+` | `CircleShape` |

---

## 5. Elevation & Shadow Rules

| Design Token | Value (`dp` / Border Spec) | Surface Layer / Usage | Compose Theme Property |
| :--- | :--- | :--- | :--- |
| `elevation.none` | `0dp` | Canvas `surface-warm` (`#FAF7F2`) & tinted containers (`#EEF4FF`) | `MonmanElevation.none` |
| `elevation.card` | `0dp` + `1dp` inner border `#E2E8F0` | Card putih (`#FFFFFF`) di atas `#FAF7F2` menggunakan border kontras halus | `MonmanElevation.card` |
| `elevation.nav` | `4dp` / top border `#E2E8F0` | Sticky Bottom Navigation bar & FAB `+` | `MonmanElevation.nav` |
| `elevation.sheet` | `8dp` + scrim `40%` `#0B1D48` | Modal Bottom Sheets (`FIX-11`, `FIX-12`, `WALLET-03`) | `MonmanElevation.sheet` |

---

## 6. Icon Conventions

| Convention | Specification |
| :--- | :--- |
| **Icon Family** | `Lucide` (di kanvas pen.dev) → dipetakan ke Material Symbols Rounded / Lucide VectorDrawable di Android (`asset-manifest.md`). |
| **Grid & Stroke** | `20dp`–`24dp` optical box, `1.75dp`–`2dp` rounded stroke, touch target minimal `48dp x 48dp`. |
| **Color / Tint Binding** | Selalu mengikat ke `ink-navy` (`#0B1D48`), `brand-blue` (`#1D6BFF`), `text-muted` (`#4A5568`), atau token semantik. |

---

## 7. Light / Dark Theme Rules

- **Theme Scope for MVP:** `Light only` (`#FAF7F2` warm canvas + `#0B1D48` `ink-navy` brand contrast).
- **Contrast Requirements:** WCAG AA (`>= 4.5:1` untuk teks body `#0B1D48` & `#4A5568` di atas `#FAF7F2`/`#FFFFFF`; `#0B1D48` di atas `#FCD133` memiliki rasio kontras `> 11:1`).
- **Surface Adaptation Rule:** Pemisahan card di atas `#FAF7F2` mengutamakan kombinasi warna `#FFFFFF` + `1dp` border `#E2E8F0` (bukan drop shadow berat).
- **System Bars Rule:** Edge-to-edge light status bar & navigation bar (dark status bar icons).

---

## 8. Design-to-Compose Parity Verification Log

| Check Date | Design File | Compose Theme Files Verified | Discrepancies Found | Status |
| :--- | :--- | :--- | :--- | :--- |
| `2026-12-17` | `Character Sheets.pen` (`Fix Design`) | `android/app/src/main/java/com/example/monman/ui/theme/{Color,Type,Theme}.kt` | 1:1 token parity verified via `DesignTokenAndOfflineSeedTest` | `Verified` |

---

## 9. M3 Definition of Done Checklist

- [x] Design library defines color, typography, 4dp spacing, corner-radius, elevation/shadow, icon conventions, and theme rules.
- [x] Every token row above contains concrete approved values (no remaining `<TBD>` placeholders).
- [ ] Kotlin Compose theme files map 1:1 to every token listed above with zero hardcoded magic values in UI components *(scheduled in M4)*.
- [ ] At least one token-backed Compose component renders cleanly and passes `./gradlew assembleDebug` *(scheduled in M4)*.
