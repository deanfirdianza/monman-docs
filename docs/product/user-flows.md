# `monman` User Flows

- **Product:** `monman`
- **Milestone:** `M2`
- **Status:** `Approved (Reconciled with Fix Design)`
- **Workflow Reference:** [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md) (Phase 1) · [milestones.md](../../workpath/milestones.md#m2--product-definition--visual-reference)
- **Related Docs:** [product-brief.md](./product-brief.md) · [screen-inventory.md](./screen-inventory.md)

---

## 1. User Flow Index

| Flow ID | Flow Name | Category | Entry Trigger | Terminal / Success State | Screens Touched | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `FLOW-01` | Onboarding & Autentikasi (Register / Login) | `Onboarding` | App launch (`FIX-01`) | Masuk ke `FIX-02 Home` (atau `FIX-04` jika baru) | `FIX-01`, `AUTH-01`, `AUTH-02`, `FIX-02` | `Approved` |
| `FLOW-02` | Catat Transaksi Cepat (3-Step One-Hand Keypad) | `Primary` | Tap tombol `+` di Bottom Nav | Transaksi tersimpan & `FIX-11 Success Sheet` tampil | `CATAT-01a`, `CATAT-01b`, `CATAT-02`, `CATAT-03`, `FIX-11`, `TX-01` | `Approved` |
| `FLOW-03` | Kelola Dompet & Detail Transaksi per Periode | `Primary` | Tap tab `Dompet` / tile `Dompet` | Melihat detail transaksi dompet per periode / dompet baru dibuat | `FIX-03`, `WALLET-02`, `WALLET-03` | `Approved` |
| `FLOW-04` | Shared Family Wallet (Undang & Transaksi Bersama) | `Primary` | Tap `Undang Anggota` di Detail Dompet / Settings | Anggota bergabung & transaksi 2+ user tercatat di dompet bersama | `WALLET-02`, `FAMILY-01`, `FAMILY-02`, `FIX-10` | `Approved` |
| `FLOW-05` | Laporan Keuangan, Grafik & Insight Keborosan | `Returning` | Tap tab `Laporan` di Bottom Nav | Melihat Pie Chart kategori, Line Chart tanggal boros, & Insight Card | `FIX-09` | `Approved` |
| `FLOW-ERR-01` | Empty State & Offline Sync Recovery | `Error-Recovery` | Kantong belum punya transaksi / koneksi internet putus | Menampilkan ajakan catat pertama (`FIX-04`) atau simpan lokal (`FIX-12`) | `FIX-04`, `FIX-12` | `Approved` |

---

## 2. Detailed Flow Specifications

### `FLOW-01` — Onboarding & Autentikasi (Register / Login)

- **Category:** `Onboarding`
- **Mapped MVP Feature(s):** `FEAT-01`, `FEAT-02`
- **Goal:** Pengguna baru membuat akun `monman` atau pengguna lama masuk kembali ke akunnya.
- **Preconditions:** Aplikasi dibuka dalam kondisi belum login.
- **Entry Point:** App launch → `FIX-01 Splash & Welcome`.
- **Exit / Terminal State:** Pengguna berada di `FIX-02 Home (One-Hand)` dalam keadaan terautentikasi.

| Step | Screen / Overlay ID | User Action | System Response | UI State / Transition | Next Step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | `FIX-01` | Tap `Mulai Sekarang` (user baru) atau `Sudah Punya Akun` (user lama). | Navigasi ke layar Register (`AUTH-01`) atau Login (`AUTH-02`). | Slide transition | `2a` / `2b` |
| `2a` | `AUTH-01` | Isi Nama Lengkap, Email, Password, lalu tap `Buat Akun`. | Validasi input & buat profil + kantong utama default. | Loading → Authenticated | `3` |
| `2b` | `AUTH-02` | Isi Email & Password, lalu tap `Masuk`. | Verifikasi kredensial & muat data dompet pengguna. | Loading → Authenticated | `3` |
| `3` | `FIX-02` | Melihat ringkasan saldo, anggaran, & transaksi terbaru. | Render dashboard Home dengan sapaan nama pengguna. | Populated / Empty state | `End` |

---

### `FLOW-02` — Catat Transaksi Cepat (3-Step One-Hand Keypad)

- **Category:** `Primary`
- **Mapped MVP Feature(s):** `FEAT-02`, `FEAT-05`
- **Goal:** Mencatat pengeluaran atau pemasukan harian dalam 3 langkah ergonomis menggunakan satu tangan (atau dua tangan), serta melihat daftar lengkap transaksi.
- **Preconditions:** Pengguna sudah login dan memiliki minimal 1 dompet aktif.
- **Entry Point:** Tap FAB `+` di Bottom Nav, atau tombol `+ Catat` di dalam Detail Dompet.
- **Exit / Terminal State:** Transaksi tercatat ke dompet tujuan, saldo diperbarui, dan `FIX-11 Success Sheet` muncul.

| Step | Screen / Overlay ID | User Action | System Response | UI State / Transition | Next Step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | `CATAT-01a` / `CATAT-01b` | Pilih `Uang keluar`/`Uang masuk`, ketik nominal (bisa switch `Satu tangan` ↔ `Dua tangan`), tap lanjut `→`. | Format nominal IDR otomatis & tampilkan tebakan kategori awal. | Step `1 / 3` → `2 / 3` | `2` |
| `2` | `CATAT-02` | Konfirmasi tebakan kategori atau ketuk chip kategori lain (`Belanja`, `Makan`, `Transport`, dll.). | Simpan pilihan kategori & lanjut ke pemilihan sumber dana. | Step `2 / 3` → `3 / 3` | `3` |
| `3` | `CATAT-03` | Pilih dompet pribadi atau `Dompet Keluarga (BERSAMA)`, lalu tap `Simpan Transaksi`. | Simpan transaksi (dengan atribusi user aktif) & potong/tambah saldo dompet. | Menyimpan → Sheet muncul | `4` |
| `4` | `FIX-11` | Lihat konfirmasi berhasil, ketuk area atas / tombol tutup. | Kembali ke `FIX-02 Home` / `WALLET-02` dengan daftar transaksi terbaru; pengguna juga dapat tap `Lihat Semua Transaksi` → `TX-01`. | Dismiss sheet | `End` |

---

### `FLOW-03` — Kelola Dompet & Detail Transaksi per Periode

- **Category:** `Primary`
- **Mapped MVP Feature(s):** `FEAT-03`
- **Goal:** Memantau kondisi kesehatan seluruh kantong (`Sehat` vs `Over Budget`), menambah kantong baru, dan memeriksa riwayat transaksi spesifik per kantong berdasarkan periode `Minggu Ini`, `Bulan Ini`, dan `Tahun Ini`.
- **Preconditions:** Pengguna berada di aplikasi dalam kondisi login.
- **Entry Point:** Tap menu `Dompet` di Bottom Nav atau tile `Dompet` di `FIX-02 Home`.
- **Exit / Terminal State:** Detail transaksi dompet per periode tampil akurat atau kantong baru berhasil ditambahkan.

| Step | Screen / Overlay ID | User Action | System Response | UI State / Transition | Next Step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | `FIX-03` | Lihat `Dompet Summary Card` (total saldo + label `Dompet Sehat` / `Over Budget`) & daftar kantong. | Menampilkan seluruh kantong pribadi & bersama. | Populated list | `2a` / `2b` |
| `2a` | `WALLET-03` | Tap `+ Tambah Kantong Baru`, isi nama kantong, tipe (`Pribadi` / `Keluarga Bersama`), & batas budget, lalu simpan. | Kantong baru ditambahkan ke daftar `FIX-03`. | Sheet/screen dismiss → updated list | `End` |
| `2b` | `WALLET-02` | Tap salah satu card kantong (mis. `Dompet Keluarga` atau `Belanja Bulanan`). | Membuka halaman **Detail Dompet** berisi ringkasan saldo/budget kantong & daftar transaksinya. | Push screen | `3` |
| `3` | `WALLET-02` | Tap chip filter periode: **`Minggu Ini`**, **`Bulan Ini`**, atau **`Tahun Ini`**. | Menyaring daftar transaksi dan ringkasan keluar/masuk khusus dompet tersebut sesuai periode. | Filter state active | `End` |

---

### `FLOW-04` — Shared Family Wallet (Undang & Transaksi Bersama)

- **Category:** `Primary`
- **Mapped MVP Feature(s):** `FEAT-04`, `FEAT-07`
- **Goal:** Mengundang pasangan/anggota keluarga ke dalam satu dompet agar transaksi dari 2+ pengguna tercatat secara transparan di dalam satu kantong yang sama.
- **Preconditions:** Pengguna memiliki dompet bertipe bersama (atau mengubah dompet menjadi *Shared Family Wallet*).
- **Entry Point:** Tap tombol `Anggota / Undang` pada `WALLET-02 Detail Dompet`, atau menu `Kelola Keluarga` di `FIX-10 Settings`.
- **Exit / Terminal State:** Anggota baru tergabung di dompet bersama, dan transaksi dari kedua user tampil dengan penanda nama/avatar pencatat.

| Step | Screen / Overlay ID | User Action | System Response | UI State / Transition | Next Step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | `WALLET-02` / `FIX-10` | Tap tombol `Undang` / `Anggota Dompet`. | Membuka `FAMILY-01 Kelola & Undang Anggota`. | Open screen/sheet | `2` |
| `2` | `FAMILY-01` | Masukkan email pasangan atau bagikan link/kode undangan dompet, lalu kirim. | Mencatat status undangan `Menunggu Konfirmasi` & menghasilkan link/kode gabung. | Invite sent state | `3` |
| `3` | `FAMILY-02` | *(User ke-2)* Membuka link/kode undangan dan mengetuk `Gabung ke Dompet Keluarga`. | Menambahkan User ke-2 sebagai `Member` aktif pada dompet tersebut. | Joined → Redirect to `WALLET-02` | `4` |
| `4` | `WALLET-02` | Kedua user mencatat transaksi ke dompet bersama lewat `CATAT-03`. | Setiap baris transaksi di `WALLET-02` menampilkan nominal, kategori, waktu, dan **badge nama/avatar pencatat** (mis. *Achmad* vs *Nisa*). | Real-time shared feed | `End` |

---

### `FLOW-05` — Laporan Keuangan, Grafik & Insight Keborosan

- **Category:** `Returning`
- **Mapped MVP Feature(s):** `FEAT-06`
- **Goal:** Mengetahui secara visual kategori pengeluaran mana yang paling besar dan pada tanggal berapa pengeluaran paling boros terjadi.
- **Preconditions:** Terdapat data transaksi pada periode terpilih.
- **Entry Point:** Tap tab `Laporan` di Bottom Nav.
- **Exit / Terminal State:** Pengguna mendapatkan ringkasan visual & teks insight keborosan per periode/dompet.

| Step | Screen / Overlay ID | User Action | System Response | UI State / Transition | Next Step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | `FIX-09` | Buka tab `Laporan` dan pilih periode (`Minggu Ini` / `Bulan Ini` / `Tahun Ini`) serta filter dompet. | Menghitung agregat pemasukan, pengeluaran, distribusi kategori, dan tren harian. | Chart & cards rendered | `2` |
| `2` | `FIX-09` | Baca **Auto-Insight Card**, **Pie/Donut Chart** (proporsi kategori), dan **Line Chart** (puncak tanggal pengeluaran). | Menampilkan highlight kategori terboros (mis. *Makan & Minum 38%*) dan titik puncak tanggal paling boros (mis. *12 Des · Rp 420rb*). | Interactive period/chart inspection | `End` |

---

### `FLOW-ERR-01` — Empty State & Offline Sync Recovery

- **Category:** `Error-Recovery`
- **Mapped MVP Feature(s):** `FEAT-03`, `FEAT-05`, `FEAT-07`
- **Goal:** Menangani kondisi dompet baru yang belum memiliki transaksi dan menjaga transaksi tetap tersimpan saat perangkat kehilangan koneksi internet.
- **Preconditions:** Dompet memiliki `0` transaksi, atau perangkat sedang offline saat menyimpan transaksi di `CATAT-03`.
- **Entry Point:** Buka riwayat dompet kosong (`FIX-04`) atau simpan transaksi tanpa jaringan (`FIX-12`).
- **Exit / Terminal State:** Pengguna diarahkan mencatat transaksi pertama atau transaksi tersimpan aman di antrean lokal.

| Step | Screen / Overlay ID | User Action / Condition | System Response | UI State / Transition | Next Step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1a` | `FIX-04` | Membuka kantong/riwayat yang belum memiliki transaksi. | Menampilkan ilustrasi & pesan `Dompet Masih Kosong` + CTA `+ Catat Transaksi Pertama`. | Empty state → tap CTA opens `CATAT-01a` | `End` |
| `1b` | `FIX-12` | Menyimpan transaksi di `CATAT-03` saat perangkat offline. | Menyimpan transaksi secara lokal & menampilkan `FIX-12 Offline Sheet` (`Sinkronkan Sekarang` / lanjut pakai aplikasi). | Offline queued → auto-sync when online | `End` |

---

## 3. M2 Definition of Done Checklist

- [x] Primary, onboarding/initial, returning-user, and error/recovery journeys are documented step by step.
- [x] Every screen referenced here is registered in [screen-inventory.md](./screen-inventory.md).
- [x] Every flow maps cleanly to in-scope MVP features in [product-brief.md](./product-brief.md).
