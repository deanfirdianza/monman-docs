# `monman` Product Brief

- **Product:** `monman`
- **Milestone:** `M2`
- **Status:** `Approved (Reconciled with Fix Design)`
- **Workflow Reference:** [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md) (Phase 1) · [milestones.md](../../workpath/milestones.md#m2--product-definition--visual-reference)

> **Scope Rule:** All production screens in `Fix Design` (`Character Sheets.pen`) and native Jetpack Compose implementations must trace directly to this brief, [user-flows.md](./user-flows.md), and [screen-inventory.md](./screen-inventory.md).

---

## 1. Product Overview & Vision

- **Product Name:** `monman`
- **One-Line Summary:** Aplikasi pencatat keuangan harian dan pengelola dompet bersama keluarga (*shared family wallet*) yang dirancang ergonomis untuk penggunaan satu tangan (*one-hand easy access*).
- **Core Problem Statement:** Individu dan pasangan/keluarga kesulitan mencatat pengeluaran harian secara konsisten karena alur input aplikasi keuangan terlalu panjang, sulit dioperasikan satu tangan saat beraktivitas, serta belum mendukung pelacakan transaksi bersama (*shared wallet*) dalam satu kantong yang transparan.
- **Primary Value Proposition:** Catat transaksi dalam 3 ketukan dengan *one-hand keypad*, pisahkan pos dana ke dalam beberapa kantong (*Dompet Sehat* vs *Over Budget*), kelola *Dompet Keluarga* bersama pasangan secara real-time, dan pahami pola keborosan lewat grafik tren & kategori yang otomatis memberi *insight*.

---

## 2. Target User & Primary Problem

| Persona / Segment | Context & Goals | Primary Pain Points | Success Metric / Outcome |
| :--- | :--- | :--- | :--- |
| **Pengelola Keuangan Keluarga (Owner)** | Pasangan muda / kepala keluarga yang ingin membagi anggaran belanja, tabungan, dan dana darurat serta memantau pengeluaran harian dengan cepat. | Input transaksi ribet saat sedang memegang barang; pengeluaran bersama pasangan tidak tercatat di satu dompet yang sama; tidak tahu kategori/tanggal paling boros. | Mencatat transaksi < 5 detik dengan satu tangan; seluruh kantong terpantau status kesehatannya; pengeluaran bersama pasangan tercatat transparan. |
| **Anggota Keluarga / Pasangan (Shared Member)** | Pasangan / anggota keluarga yang diundang ke *Dompet Keluarga* untuk ikut mencatat dan memantau belanja rumah tangga. | Harus melapor manual via chat setiap habis belanja kebutuhan rumah; tidak tahu sisa anggaran belanja bulanan saat ini. | Bergabung ke *Dompet Keluarga* lewat 1 link/kode undangan dan langsung mencatat transaksi ke kantong bersama dengan atribusi nama pencatat. |

---

## 3. Main User Journeys

Detailed step-by-step journeys live in [user-flows.md](./user-flows.md).

| Flow ID | Journey Name | Category | Summary | Link |
| :--- | :--- | :--- | :--- | :--- |
| `FLOW-01` | Onboarding & Autentikasi (Register / Login) | `Onboarding` | Pengguna baru mendaftar atau pengguna lama masuk dari Splash screen menuju Home. | [user-flows.md](./user-flows.md#flow-01--onboarding--autentikasi-register--login) |
| `FLOW-02` | Catat Transaksi Cepat (3-Step One-Hand Keypad) | `Primary` | Input nominal (mode 1 atau 2 tangan), pilih/konfirmasi tebakan kategori, pilih sumber dana (pribadi/bersama), simpan. | [user-flows.md](./user-flows.md#flow-02--catat-transaksi-cepat-3-step-one-hand-keypad) |
| `FLOW-03` | Kelola Dompet & Detail Transaksi per Periode | `Primary` | Pantau status dompet (`Sehat` / `Over Budget`), tambah kantong baru, buka detail dompet dengan filter `Minggu Ini` / `Bulan Ini` / `Tahun Ini`. | [user-flows.md](./user-flows.md#flow-03--kelola-dompet--detail-transaksi-per-periode) |
| `FLOW-04` | Shared Family Wallet (Undang & Transaksi Bersama) | `Primary` | Undang anggota ke dompet bersama, anggota menerima undangan, dan transaksi dari 2+ user tercatat dalam satu dompet dengan atribusi pencatat. | [user-flows.md](./user-flows.md#flow-04--shared-family-wallet-undang--transaksi-bersama) |
| `FLOW-05` | Laporan Keuangan, Grafik & Insight Keborosan | `Returning` | Pantau Pemasukan vs Pengeluaran, Pie/Donut Chart proporsi kategori, Line Chart tren tanggal paling boros, & kartu *auto-insight*. | [user-flows.md](./user-flows.md#flow-05--laporan-keuangan-grafik--insight-keborosan) |
| `FLOW-ERR-01` | Empty State & Offline Sync Recovery | `Error-Recovery` | Penanganan dompet kosong (Empty State) dan penyimpanan lokal saat koneksi terputus (Offline Sheet). | [user-flows.md](./user-flows.md#flow-err-01--empty-state--offline-sync-recovery) |

---

## 4. Feature List & Strict MVP Boundary

### 4.1 In-Scope (MVP)

| Feature ID | Feature Name | Description | Mapped Flow(s) | Priority |
| :--- | :--- | :--- | :--- | :--- |
| `FEAT-01` | Autentikasi Akun (Register & Login) | Pendaftaran akun baru dan login akun lama untuk sinkronisasi dompet pribadi & keluarga. | `FLOW-01` | `Must-Have` |
| `FEAT-02` | Dashboard Home & Semua Transaksi | Ringkasan total saldo, quick actions, progres anggaran utama, transaksi terbaru, & layar riwayat lengkap (`Lihat Semua Transaksi`). | `FLOW-01`, `FLOW-02` | `Must-Have` |
| `FEAT-03` | Multi-Kantong & Detail Dompet | Daftar dompet dengan indikator status (`Dompet Sehat` / `Over Budget`), tambah kantong, dan detail transaksi per dompet (`Minggu Ini`, `Bulan Ini`, `Tahun Ini`). | `FLOW-03` | `Must-Have` |
| `FEAT-04` | Shared Family Wallet | Undang pasangan/anggota ke satu dompet, terima undangan, dan lacak transaksi bersama lengkap dengan label pencatat per transaksi. | `FLOW-04` | `Must-Have` |
| `FEAT-05` | 3-Step One-Hand Catat Transaksi | Input nominal ergonomis (mode 1 tangan & 2 tangan) + tebakan kategori otomatis + pilih sumber dana (termasuk dompet bersama). | `FLOW-02` | `Must-Have` |
| `FEAT-06` | Laporan Analitik Visual & Auto-Insight | Filter periode & dompet, ringkasan pemasukan/pengeluaran, Pie/Donut Chart kategori terboros, Line Chart tren puncak pengeluaran harian, dan kartu insight. | `FLOW-05` | `Must-Have` |
| `FEAT-07` | Pengaturan & Offline Resilience | Profil akun, kelola anggota keluarga/kantong, keamanan PIN, dan penyimpanan transaksi offline otomatis. | `FLOW-04`, `FLOW-ERR-01` | `Must-Have` |

### 4.2 Out-of-Scope (Explicitly Deferred — Visual Roadmap Markers Only)

| Item | Reason Excluded from MVP | Revisit Milestone / Phase |
| :--- | :--- | :--- |
| **Bayar QR (QRIS Payment)** | Membutuhkan integrasi payment gateway & lisensi pembayaran; tombol di `FIX-02 Home` tetap dipertahankan sebagai penanda roadmap (*"Segera Hadir"*). | `Post-MVP (Phase 2)` |
| **Transfer Antar Bank / E-Wallet** | Membutuhkan integrasi open-banking / disbursement; tombol di `FIX-02 Home` tetap dipertahankan sebagai penanda roadmap (*"Segera Hadir"*). | `Post-MVP (Phase 2)` |
| **Dark Mode Theme** | MVP fokus pada **Light Mode** (`surface-warm` `#FAF7F2` + brand `ink-navy` `#0B1D48` & `brand-yellow` `#FCD133`). | `Post-MVP` |

---

## 5. Screen Inventory Reference

Every in-scope screen and bottom sheet is registered with a unique ID and mapped to a user flow in [screen-inventory.md](./screen-inventory.md).

- **Total Planned MVP Screens & Sheets:** `19` (`15` Screens + `4` Bottom Sheets)
- **Master Inventory:** [screen-inventory.md](./screen-inventory.md)

---

## 6. Functional Requirements

| Req ID | Requirement Statement | Acceptance Criteria | Mapped Screen(s) | Priority |
| :--- | :--- | :--- | :--- | :--- |
| `FR-01` | Pengguna dapat mendaftar dan masuk ke akun `monman`. | Validasi input email/sandi berhasil dan mengarahkan ke `FIX-02 Home`. | `FIX-01`, `AUTH-01`, `AUTH-02` | `P0` |
| `FR-02` | Pengguna dapat mencatat pemasukan/pengeluaran dalam 3 langkah (mode 1 atau 2 tangan). | Nominal, kategori, dan dompet tersimpan; muncul `FIX-11 Success Sheet` dan saldo dompet terbarui. | `CATAT-01a/b`, `CATAT-02`, `CATAT-03`, `FIX-11` | `P0` |
| `FR-03` | Pengguna dapat melihat detail transaksi spesifik suatu dompet berdasarkan periode waktu. | Klik card dompet di `FIX-03` membuka `WALLET-02` dengan chip filter `Minggu Ini`, `Bulan Ini`, `Tahun Ini`. | `FIX-03`, `WALLET-02` | `P0` |
| `FR-04` | Pengguna dapat mengundang user lain ke satu dompet bersama (*Shared Family Wallet*). | Link/kode undangan dibuat di `FAMILY-01`, diterima di `FAMILY-02`, dan transaksi kedua user muncul di `WALLET-02` dengan label nama pencatat. | `WALLET-03`, `FAMILY-01`, `FAMILY-02`, `WALLET-02` | `P0` |
| `FR-05` | Pengguna dapat menganalisis kategori terboros dan tanggal puncak pengeluaran melalui grafik. | `FIX-09` menampilkan Donut/Pie Chart kategori, Line Chart tren tanggal, serta Insight Card otomatis. | `FIX-09` | `P0` |
| `FR-06` | Pengguna dapat melihat seluruh riwayat transaksi lintas dompet dari Home. | Tap `Lihat Semua Transaksi` di `FIX-02` membuka `TX-01` dengan filter & pencarian. | `FIX-02`, `TX-01` | `P1` |

---

## 7. Interaction & State Requirements

| Requirement Area | Prototype Expectation |
| :--- | :--- |
| **Interactive States** | Every screen and actionable control supports `loading`, `empty` (`FIX-04`), `error`/`offline` (`FIX-12`), `disabled`, and `success` (`FIX-11`) states. |
| **Action Completeness** | Zero dead primary/secondary CTAs; roadmap markers (`Bayar QR`, `Transfer`) display a clear *"Segera Hadir"* feedback toast/sheet. |
| **Navigation & Back Behavior** | One-hand friendly bottom navigation (`Home`, `Dompet`, `+ Catat`, `Laporan`, `Akun`), predictable sheet dismissal, and preserved filter state. |
| **Gestures & Input** | Ergonomic thumb-zone controls; toggle between One-Hand offset keypad (`CATAT-01a`) and Two-Hand full keypad (`CATAT-01b`). |
| **Character / Motion Feedback** | Smooth native Compose transitions for keypad steps, chart animations, and mascot/status feedback on empty/success/offline sheets. |

---

## 8. Non-Functional Requirements

| Category | Requirement | Target / Constraint |
| :--- | :--- | :--- |
| **Android SDK Support** | Minimum & Target SDK levels | `minSdk: 26` (Android 8.0) / `targetSdk: 35` |
| **Accessibility** | TalkBack labels, headings, state descriptions, minimum touch target | `>= 48dp x 48dp` touch targets; WCAG AA contrast on Light theme |
| **Performance** | Smooth rendering, zero dropped frames on keypad & chart transitions | Cold start `< 1.5s`; 60fps UI rendering |
| **Responsive / Window Sizes** | Portrait-first mobile ergonomics (`375x812` baseline) with edge-to-edge insets | Compact width phone priority, thumb-zone reachable primary actions |
| **Data & Persistence (Prototype)** | Local offline-first state with seeded multi-user family wallet transactions | Supports simulated multi-member shared wallet transactions & offline queue |
| **Zero-Budget & Licensing** | Free-tier tools and permissive Google Fonts (`Inter`, `Fredoka`) & Lucide icons | Tracked in [asset-manifest.md](./asset-manifest.md) |

---

## 9. Open Questions & Decisions Log

| ID | Question / Decision Topic | Owner | Status | Resolution |
| :--- | :--- | :--- | :--- | :--- |
| `OQ-01` | Apakah `Bayar QR` dan `Transfer` dibuatkan layar penuh pada MVP? | Product / User | `Resolved` | Tidak; tetap ditampilkan di Home sebagai penanda fitur roadmap (*"Segera Hadir"*). |
| `OQ-02` | Tema warna utama untuk fase MVP? | Product / User | `Resolved` | **Light Mode** (`#FAF7F2` canvas) dengan identitas brand `ink-navy` (`#0B1D48`) + teks putih (`#FFFFFF`) & kuning (`#FCD133`). |

---

## 10. M2 Definition of Done Checklist

- [x] Target user, core problem, feature list, and strict MVP boundary (in-scope vs. out-of-scope) are documented.
- [x] Interaction, state, and non-functional requirements (accessibility, performance, min/target Android SDK) are specified.
- [x] All journeys in [user-flows.md](./user-flows.md) and screens in [screen-inventory.md](./screen-inventory.md) trace cleanly to this brief.
