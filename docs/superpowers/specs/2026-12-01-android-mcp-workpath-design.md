# Design Doc: Reusable Android-First AI + MCP Workpath (`monman`)

**Date:** 2026-12-01
**Status:** Ready for User Approval
**Source Workflow:** [android-first-ai-prototype-workflow.md](file:///Users/achmaddejan/Projects/monman/docs/android-first-ai-prototype-workflow.md)

---

## 1. Intent & Why

Workspace `monman` akan digunakan untuk membangun aplikasi Android **`monman`** dengan alur kerja **Android-First AI Design-to-Prototype** (Penpot + MCP -> Kotlin + Jetpack Compose + Rive/Lottie + Emulator/Maestro QA).

Selain menghasilkan produk `monman`, workspace ini juga harus berfungsi sebagai **workpath reusable** yang bisa disalin ke project Android lain di masa depan. Untuk fase ini, seluruh output berupa **file Markdown (`.md`)** yang terstruktur dan modular sehingga mudah di-export menjadi **agent rules / skills** di workspace tanpa tercampur konteks spesifik produk `monman`.

---

## 2. Goals, Non-Goals, & Anti-Goals

### Goals
1. **Pemisahan Layer Reusable vs Produk:** Memisahkan dokumen workpath generik (`workpath/`) dari dokumen & aset khusus `monman` (`docs/product/`, `reference/`).
2. **Milestone Terukur dari Prototype Ready:** Menyusun roadmap milestone bertahap (M1–M5) dengan Definition of Done (DoD) dan verification gate yang jelas sebelum lanjut ke tahap berikutnya.
3. **Integrasi Reference Pinterest Berkala:** Menyediakan konvensi folder dan indeks referensi visual (`reference/pinterest/`, `reference/character/`) agar penambahan referensi berkala bisa langsung dibaca dan dipahami AI agent.
4. **Agent-Rule-Ready `.md`:** Menyediakan draft aturan & workflow AI agent dalam format `.md` yang siap di-export ke `.agents/rules/` atau `.agents/skills/`.

### Non-Goals (Fase Ini)
- Belum melakukan instalasi Android SDK, `adb`, `gradle`, `maestro`, atau konfigurasi MCP server secara langsung (hanya mendokumentasikan spesifikasi & checklist verifikasinya).
- Belum melakukan scaffolding project `android-app/` atau menulis kode Kotlin/Compose.
- Belum membuat atau mengedit file desain di Penpot.

### Anti-Goals
- Mencampur detail spesifik `monman` (nama layar, copy, aset karakter) ke dalam template workpath atau draft agent rules yang seharusnya reusable.
- Menggunakan prototype HTML/React sekali buang sebagai pengganti target runtime Kotlin + Jetpack Compose.
- Mengambil aset dari Pinterest untuk dipakai langsung di aplikasi tanpa mencatat sumber/lisensi atau mengadaptasinya sebagai referensi desain.

---

## 3. Constraints & Current Environment

- **Budget:** Zero-software-subscription (Penpot Cloud free tier, Android Studio, Kotlin + Jetpack Compose, Inkscape, Maestro, Rive/Lottie dengan pengecekan batasan free tier).
- **Kondisi Workspace Saat Ini:**
  - Belum diinisialisasi Git.
  - Hanya berisi `docs/android-first-ai-prototype-workflow.md` dan folder kosong `reference/character/`.
- **Kondisi Mesin Saat Ini (macOS):**
  - Tersedia: `Android Studio.app`, Java 17 (`openjdk@17`), `node`, `npx`, `python3`, `uv`.
  - Belum tersedia/terhubung: `~/Library/Android/sdk`, `adb`, `gradle`, `maestro`, Penpot MCP, Android CLI/MCP.
- **Format Output Fase Ini:** Seluruh deliverable berupa file `.md` berbahasa **Inggris** (`English`).
- **Scope `docs/product/` Fase Ini:** Seluruh 11 dokumen produk dari workflow sumber di-scaffold sebagai **template terstruktur kosong** (siap diisi pada Milestone 2–5).

---

## 4. Approaches Considered

| Pendekatan | Deskripsi | Tradeoff |
|---|---|---|
| **A. Layered Separation (Dipilih)** | Memisahkan `workpath/` (reusable + draft agent rules) dari `docs/product/` (`monman`) dan `reference/` sejak awal. | Struktur awal sedikit lebih banyak, tetapi nol refactor saat workpath disalin ke project Android baru. |
| **B. Product-First Monorepo** | Menulis semua dokumen & rule menyatu untuk `monman` di `docs/`, lalu mengekstrak bagian reusable belakangan. | Lebih cepat di awal untuk satu project, tetapi berisiko mencampur konteks produk ke rules dan butuh refactor sebelum dipakai ulang. |

**Keputusan:** Menggunakan **Pendekatan A (Layered Separation)** karena kebutuhan utama user adalah portabilitas workpath antar project Android dan kesiapan export agent rules.

---

## 5. Architecture & Deliverable Structure

### 5.1 Struktur Direktori Target (`.md` Deliverables)

```text
monman/
├── workpath/                          # LAYER REUSABLE (siap copy ke project Android lain)
│   ├── README.md                      # Panduan adopsi workpath & cara export agent rules
│   ├── milestones.md                  # Roadmap M1–M5, DoD, dan verification gates
│   ├── mcp-toolchain.md               # Spesifikasi koneksi MCP (Penpot, Android, Browser/QA)
│   ├── reference-protocol.md          # Konvensi input & kurasi referensi Pinterest/karakter
│   └── agent-rules/                   # Draft modular siap export ke .agents/rules/ & skills
│       ├── 01-core-workflow.md        # Prinsip kerja & mandatory agent rules
│       ├── 02-penpot-to-compose.md    # Aturan translasi desain & token ke Compose
│       ├── 03-animation-assets.md     # Aturan Rive, Lottie, SVG, dan lisensi aset
│       └── 04-visual-qa-testing.md    # Aturan emulator QA, screenshot diff, & Maestro
├── docs/
│   ├── android-first-ai-prototype-workflow.md  # Dokumen sumber (dipertahankan)
│   ├── superpowers/specs/             # Design specs
│   └── product/                       # LAYER PRODUK (khusus monman — 11 template terstruktur kosong)
│       ├── product-brief.md           # M2: Product definition, goals, MVP boundary
│       ├── design-research.md         # M2: UI references, Pinterest & character analysis
│       ├── user-flows.md              # M2: Core user journeys & state transitions
│       ├── screen-inventory.md        # M2: Full list of in-scope screens
│       ├── design-tokens.md           # M3: Penpot -> Compose theme token mapping
│       ├── component-spec.md          # M3: Reusable component variants & states
│       ├── screen-spec.md             # M4: Screen-by-screen layout, insets, & behavior
│       ├── animation-spec.md          # M4: Motion intent, Rive/Lottie/Compose split
│       ├── asset-manifest.md          # M4: Source, licence, artboard/state-machine registry
│       ├── architecture.md            # M4: Android module & state-management structure
│       └── qa-checklist.md            # M5: Visual QA, Compose UI Test, & Maestro gates
└── reference/                         # Aset referensi visual monman (ditambah berkala)
    ├── README.md                      # Indeks & format pencatatan sumber/lisensi
    ├── character/                     # Sudah ada (referensi maskot/karakter)
    └── pinterest/                     # Drop berkala referensi UI, motion, & layout
        ├── ui-patterns/
        ├── motion/
        └── style-color/
```

### 5.2 Desain Milestone (Dimulai dari Prototype Ready)

1. **Milestone 1 — MCP & Toolchain Foundation**
   - Inisialisasi Git & struktur workpath.
   - Verifikasi Android SDK, `adb`, `gradle`, emulator, dan Android CLI/MCP.
   - Verifikasi akun Penpot Cloud & koneksi Penpot MCP (agent bisa inspect file).
   - Verifikasi baseline blank app Kotlin + Jetpack Compose build & launch di emulator.
2. **Milestone 2 — Product Definition & Visual Reference (`monman`)**
   - Pengisian `product-brief.md`, `user-flows.md`, `screen-inventory.md`.
   - Kurasi referensi awal dari `reference/pinterest/` & `reference/character/` ke `design-research.md`.
3. **Milestone 3 — Design System & Token Sync**
   - Penpot design library (color, typography, spacing 4dp, radius, elevation, states).
   - Mapping token Penpot -> Compose `Theme.kt` terdokumentasi di `design-tokens.md`.
4. **Milestone 4 — Vertical Slice & Animation Proof**
   - 1 layar inti end-to-end (Penpot -> Compose) berjalan di emulator.
   - 1 bukti Rive (`.riv` state machine) + 1 bukti Lottie berjalan lancar di Android.
5. **Milestone 5 — Professional Prototype & Visual QA**
   - Seluruh layar MVP + state (loading, empty, error, success) + native Compose transitions/gestures.
   - Visual QA screenshot comparison vs Penpot, Compose UI Test, dan Maestro E2E flows (`qa-checklist.md`).

### 5.3 Alur Referensi Pinterest Berkala (`reference-protocol.md`)
- Setiap kali user menambahkan gambar/link ke `reference/pinterest/<kategori>/` atau `reference/character/`, user cukup mencatat konteks singkat (atau meminta agent mengindeks) di `reference/README.md`: nama file/URL, kategori, elemen yang diambil (misalnya hierarchy kartu, spacing, ekspresi karakter), dan catatan lisensi.
- AI agent menggunakan referensi ini **hanya sebagai inspirasi pola & arah visual** saat menyusun `design-research.md` dan spesifikasi Penpot, bukan menyalin aset secara mentah.

---

## 6. Left to the Builder

- Detail isi, tabel checklist, dan format penulisan tiap file `.md` di `workpath/`, `docs/product/`, dan `reference/`.
- Penyesuaian format frontmatter/header pada `workpath/agent-rules/*.md` agar kompatibel dengan mekanisme rule/skill workspace saat di-export nanti.
- Detail spesifik konfigurasi Penpot MCP dan Android MCP terbaru (akan diverifikasi/didokumentasikan saat menyusun rencana implementasi `.md`).
