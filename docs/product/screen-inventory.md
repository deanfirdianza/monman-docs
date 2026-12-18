# `monman` Screen Inventory

- **Product:** `monman`
- **Milestone:** `M2`
- **Status:** `Approved (Reconciled with Fix Design)`
- **Workflow Reference:** [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md) (Phase 1) · [milestones.md](../../workpath/milestones.md#m2--product-definition--visual-reference)
- **Related Docs:** [product-brief.md](./product-brief.md) · [user-flows.md](./user-flows.md) · [screen-spec.md](./screen-spec.md)

> **Scope Rule:** Only list screens that trace to an approved journey in [user-flows.md](./user-flows.md) and fall inside the strict MVP boundary of [product-brief.md](./product-brief.md).

---

## 1. Master Screen Inventory (In-Scope MVP)

| Screen ID | Screen Name | Purpose | Entry Triggers | Exit Triggers | Mapped User Flow(s) | Priority | Design Status (`Fix Design`) | Compose Status (M4/M5) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `FIX-01` | Splash & Welcome | Layar sambutan brand `monman` dengan akses daftar atau masuk. | App launch (unauthenticated) | Tap `Mulai Sekarang` (`AUTH-01`) / `Sudah Punya Akun` (`AUTH-02`) | `FLOW-01` | `MVP` | `Done (BA7LR)` | `Not Started` |
| `AUTH-01` | Register / Buat Akun | Pendaftaran akun baru pengguna `monman`. | Tap `Mulai Sekarang` di `FIX-01` | Submit berhasil (`FIX-02`) / link ke `AUTH-02` | `FLOW-01` | `MVP` | `Done (A9pLZK)` | `Not Started` |
| `AUTH-02` | Login / Masuk Akun | Masuk kembali ke akun existing `monman`. | Tap `Sudah Punya Akun` di `FIX-01` | Submit berhasil (`FIX-02`) / link ke `AUTH-01` | `FLOW-01` | `MVP` | `Done (V33H7)` | `Not Started` |
| `FIX-02` | Home (One-Hand) | Ringkasan total saldo, quick actions, anggaran bulan ini, & transaksi terbaru. | Login/Register sukses atau tab `Home` | Tap `Dompet`, `Lihat Semua Transaksi` (`TX-01`), `+` (`CATAT-01a`), tab lain | `FLOW-01`, `FLOW-02` | `MVP` | `Done (u47Ut)` | `Not Started` |
| `TX-01` | Semua Transaksi | Riwayat lengkap seluruh transaksi lintas dompet dengan filter & pencarian. | Tap `Lihat Semua Transaksi` di `FIX-02` | Back ke `FIX-02` / tap item transaksi | `FLOW-02` | `MVP` | `Done (D5QpN)` | `Not Started` |
| `FIX-03` | Dompet Saya (One-Hand) | Ringkasan kesehatan dompet (`Sehat`/`Over Budget`) & daftar seluruh kantong pribadi/keluarga. | Tab `Dompet` atau tile `Dompet` di `FIX-02` | Tap card dompet (`WALLET-02`) / tap `+ Tambah Kantong Baru` (`WALLET-03`) | `FLOW-03` | `MVP` | `Done (DBsVj)` | `Not Started` |
| `WALLET-02` | Detail Dompet | Rincian satu dompet + daftar transaksi dompet tsb dengan filter `Minggu Ini`, `Bulan Ini`, `Tahun Ini` & atribusi anggota. | Tap salah satu card dompet di `FIX-03` | Back ke `FIX-03` / tap `Undang Anggota` (`FAMILY-01`) / tap `+ Catat` (`CATAT-01a`) | `FLOW-03`, `FLOW-04` | `MVP` | `Done (N6gQw)` | `Not Started` |
| `FAMILY-01` | Kelola & Undang Anggota (Shared Wallet) | Mengundang pasangan/keluarga ke dompet bersama & mengelola daftar anggota aktif/pending. | Tap `Anggota / Undang` di `WALLET-02` atau menu di `FIX-10` | Kirim/bagikan undangan / Back | `FLOW-04` | `MVP` | `Done (jbJwr)` | `Not Started` |
| `FAMILY-02` | Terima Undangan Dompet Keluarga | Konfirmasi bergabung ke dompet bersama bagi pengguna yang diundang. | Buka link/kode undangan shared wallet | Tap `Gabung Dompet` (`WALLET-02`) / Tolak (`FIX-02`) | `FLOW-04` | `MVP` | `Done (QbAfY)` | `Not Started` |
| `FIX-04` | Empty State (Riwayat Kosong) | Tampilan saat dompet atau riwayat transaksi masih kosong. | Buka dompet/riwayat dengan 0 transaksi | Tap `+ Catat Transaksi Pertama` (`CATAT-01a`) / Back | `FLOW-ERR-01` | `MVP` | `Done (AOxPp)` | `Not Started` |
| `CATAT-01a` | Catat 1/3 — Nominal (Satu Tangan) | Input nominal ergonomis dengan offset thumb keypad satu tangan. | Tap FAB `+` di Bottom Nav | Tap lanjut `→` (`CATAT-02`) / toggle `Dua tangan` (`CATAT-01b`) / Close | `FLOW-02` | `MVP` | `Done (MO3Kc)` | `Not Started` |
| `CATAT-01b` | Catat 1/3 — Nominal (Dua Tangan) | Varian full-width keypad untuk pengetikan dua tangan. | Toggle `Dua tangan` di `CATAT-01a` | Tap lanjut `→` (`CATAT-02`) / toggle `Satu tangan` (`CATAT-01a`) | `FLOW-02` | `MVP` | `Done (XAQur)` | `Not Started` |
| `CATAT-02` | Catat 2/3 — Pilih Kategori | Konfirmasi tebakan kategori otomatis atau pilih kategori pengeluaran/pemasukan. | Lanjut dari `CATAT-01a/b` | Pilih kategori / lanjut (`CATAT-03`) / Back | `FLOW-02` | `MVP` | `Done (lHs2n)` | `Not Started` |
| `CATAT-03` | Catat 3/3 — Sumber Dana & Simpan | Pilih dompet sumber dana (pribadi atau `Dompet Keluarga · BERSAMA`) & simpan. | Lanjut dari `CATAT-02` | Tap `Simpan Transaksi` (`FIX-11` / `FIX-12`) / Back | `FLOW-02`, `FLOW-04` | `MVP` | `Done (nuvP4)` | `Not Started` |
| `FIX-09` | Laporan Keuangan & Analitik | Analitik periode (`Minggu/Bulan/Tahun`) dengan Pie/Donut Chart kategori, Line Chart tren tanggal boros, & Insight Card. | Tab `Laporan` di Bottom Nav | Switch filter periode/dompet / pindah tab | `FLOW-05` | `MVP` | `Done (z1RAEU)` | `Not Started` |
| `FIX-10` | Pengaturan (One-Hand) | Profil akun, kelola keluarga & kantong, keamanan PIN, ekspor, bantuan, logout. | Tab `Akun` di Bottom Nav | Buka sub-menu (`FAMILY-01`, `FIX-03`) / `Keluar Akun` (`FIX-01`) | `FLOW-04`, `FLOW-01` | `MVP` | `Done (yR7Tf)` | `Not Started` |

---

## 2. Modals, Bottom Sheets & Dialogs Inventory

| Overlay ID | Overlay Name | Type | Parent Screen ID(s) | Trigger | Dismiss / Exit Behavior | Mapped Flow(s) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `BUDGET-01` | Tambah / Atur Anggaran | `BottomSheet / Screen` | `WALLET-02`, `FIX-02` | Tap `+ Tambah Anggaran` | Simpan anggaran (Pribadi putih / Shared `ink-navy` + toggle `Tampilkan di Home`) | `FLOW-03`, `FLOW-04` |
| `WALLET-03` | Tambah / Edit Kantong Baru | `BottomSheet / Screen` | `FIX-03` | Tap `+ Tambah Kantong Baru` | Simpan kantong baru (nama, jenis, ikon + pop-up picker, warna card) → refresh `FIX-03` | `FLOW-03`, `FLOW-04` |
| `FIX-11` | Transaksi Berhasil Disimpan | `BottomSheet` | `CATAT-03`, `FIX-02`, `WALLET-02` | Simpan transaksi berhasil (online) | Tap CTA / ketuk area atas untuk kembali ke layar asal | `FLOW-02` |
| `FIX-12` | Koneksi Terputus (Offline Sync) | `BottomSheet` | `CATAT-03`, `FIX-02` | Simpan transaksi saat perangkat offline | Transaksi disimpan di antrean lokal; tap `Sinkronkan` atau tutup sheet | `FLOW-ERR-01` |

---

## 3. Flow-to-Screen Traceability Matrix

| Flow ID | Flow Name | Required Screen / Overlay IDs | Coverage Complete? |
| :--- | :--- | :--- | :--- |
| `FLOW-01` | Onboarding & Autentikasi | `FIX-01`, `AUTH-01`, `AUTH-02`, `FIX-02` | `Yes (after Batch 1)` |
| `FLOW-02` | Catat Transaksi Cepat & Riwayat | `CATAT-01a`, `CATAT-01b`, `CATAT-02`, `CATAT-03`, `FIX-11`, `FIX-02`, `TX-01` | `Yes (after Batch 1)` |
| `FLOW-03` | Kelola Dompet & Detail per Periode | `FIX-03`, `WALLET-02`, `WALLET-03` | `Yes (after Batch 2)` |
| `FLOW-04` | Shared Family Wallet | `WALLET-02`, `WALLET-03`, `FAMILY-01`, `FAMILY-02`, `CATAT-03`, `FIX-10` | `Yes (after Batch 2)` |
| `FLOW-05` | Laporan Keuangan & Analitik Grafik | `FIX-09` | `Yes (after Batch 3)` |
| `FLOW-ERR-01` | Empty State & Offline Recovery | `FIX-04`, `FIX-12` | `Yes` |

---

## 4. Excluded / Deferred Screens (Out-of-Scope)

| Candidate Screen | Reason Excluded | Reference |
| :--- | :--- | :--- |
| **Bayar QR Scanner & Payment Flow** | Deferred ke Post-MVP; tombol `Bayar QR` di `FIX-02 Home` hanya sebagai penanda roadmap (*"Segera Hadir"*). | [product-brief.md](./product-brief.md#42-out-of-scope-explicitly-deferred--visual-roadmap-markers-only) |
| **Transfer Bank / E-Wallet Flow** | Deferred ke Post-MVP; tombol `Transfer` di `FIX-02 Home` hanya sebagai penanda roadmap (*"Segera Hadir"*). | [product-brief.md](./product-brief.md#42-out-of-scope-explicitly-deferred--visual-roadmap-markers-only) |

---

## 5. M2 Definition of Done Checklist

- [x] Every in-scope MVP screen has a unique ID, purpose, entry trigger, and exit trigger.
- [x] Every screen traces to at least one journey in [user-flows.md](./user-flows.md).
- [x] All listed screens fit strictly within the MVP boundary defined in [product-brief.md](./product-brief.md).
