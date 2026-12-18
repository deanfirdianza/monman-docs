# `monman` Android UI/UX Reconciliation Audit (`android/` vs `/project` & PenDev `I3SuO`)

- **Tanggal Audit:** 17 Desember 2026
- **Sumber Desain Acuan (1:1):**
  - Prototype Interaktif `/project/` ([App.tsx](../../project/src/App.tsx), [tokens.ts](../../project/src/theme/tokens.ts), [mockData.ts](../../project/src/data/mockData.ts), [useMonmanStore.tsx](../../project/src/state/useMonmanStore.tsx))
  - Canvas PenDev `I3SuO` & Mascot Vector `I3oSd` ([MonmanLogo.tsx](../../project/src/components/ui/MonmanLogo.tsx))
- **Prinsip Implementasi:** Aplikasi Android (`android/`) dibangun **100% Native Jetpack Compose 1:1** mengikuti setiap layar, bottom sheet, modal, tipografi, ilustrasi, ikon, warna, copywriting, transisi, dan data demo di `/project` **tanpa** UI konfigurasi API URL, banner error server, atau tombol "Mode Offline Lokal".

---

## 1. Elemen Non-Desain (API / Sync Mocking) yang Dihapus dari UI Android

| Lokasi Sebelumnya di `android/` | Temuan Ketidaksesuaian | Rekonsiliasi 1:1 dengan `/project` & PenDev |
| :--- | :--- | :--- |
| `MainActivity.kt` & `MonmanApplication.kt` | Menjalankan `SyncScheduler` / `Retrofit` saat startup dan menampilkan snackbar gagal koneksi server | Dihapus dari alur runtime UI; state aplikasi dijalankan murni oleh `MonmanStore` 1:1 seperti `useMonmanStore.tsx` |
| `AuthScreens.kt` | Menggabungkan Login & Register dalam 1 kartu + tombol `"Mulai Mode Offline Lokal (Tanpa Server)"` + pesan error koneksi backend | Diganti dengan 7 layar Auth terpisah mulai dari `FIX-01` (Splash Welcome dengan maskot berkedip), `AUTH-01`, `AUTH-02` (+ sheet Google `AUTH-02b`), `AUTH-03`, `AUTH-03b`, `AUTH-04`, `AUTH-04b` |
| `HomeScreen.kt` | Menampilkan `SyncStatusPill`, banner kuning `"Sedang Offline"`, dan tombol quick action `Sync` | Diganti 1:1 dengan header pill `monman` + `"Halo, Dejan"`, kartu Navy `Total Saldo Utama` (dengan gear `HOME-01b`), dan 3 quick action (`Scan QR`, `Transfer`, `Dompet`) |
| `ReportsAndSettingsScreens.kt` | Menampilkan kartu `"Koneksi Backend API (Laravel Go)"`, input URL server, dan tombol `Sync Sekarang` | Diganti 1:1 dengan layar `FIX-10` (`Pengaturan`): kartu profil `"Keluarga Dejan"`, grup menu (`Kelola Dompet & Keluarga`, `Arsip Dompet` badge `2 Arsip`, `Pengingat Tagihan`, `Keamanan & PIN`, `Ekspor Laporan`, `Pusat Bantuan`), tombol `Keluar Akun` (`SET-03`), serta footer maskot `monman · v1.0` |

---

## 2. Rekonsiliasi Aset, Tipografi, Maskot & Ikonografi (Diekspor dari `/project` ke `android/`)

| Kategori Aset | Sumber di `/project` | Kondisi Sebelumnya di `android/` | Hasil Ekspor di `android/app/src/main/res/` & Compose |
| :--- | :--- | :--- | :--- |
| **Tipografi Wordmark (`Fredoka`)** | Google Fonts `Fredoka` (`600`, `700`) — `.font-wordmark` | Menggunakan `FontFamily.SansSerif` bawaan sistem | `res/font/fredoka_semibold.ttf`, `res/font/fredoka_bold.ttf` → `FredokaFontFamily` |
| **Tipografi UI/Body (`Inter`)** | Google Fonts `Inter` (`400`, `500`, `600`, `700`, `800`) | Menggunakan `FontFamily.SansSerif` bawaan sistem | `res/font/inter_regular.ttf`, `inter_medium.ttf`, `inter_semibold.ttf`, `inter_bold.ttf`, `inter_extrabold.ttf` → `InterFontFamily` |
| **Tipografi Display (`Plus Jakarta Sans`)** | Google Fonts `Plus Jakarta Sans` (`500`, `600`, `700`) | Tidak tersedia | `res/font/plus_jakarta_sans_semibold.ttf`, `plus_jakarta_sans_bold.ttf` → `PlusJakartaSansFontFamily` |
| **Ilustrasi Empty, Success & Offline** | `project/public/assets/{empty-wallet-art.png,success-art.png,offline-art.png}` | Tidak diekspor (hanya memakai ikon Material biasa) | Diekspor ke `res/drawable-nodpi/{empty_wallet_art.png,success_art.png,offline_art.png}` |
| **Maskot & Logo (`MonmanMascot`, `MonmanWordmark`, `GoogleMark`)** | SVG path asli PenDev `I3oSd` di `MonmanLogo.tsx` (`happy`, `wink`, `sleepy`, `celebrate` + animasi kedip & mengambang) + 4-warna `GoogleMark` | Hanya teks biasa tanpa maskot SVG | Diporting 1:1 ke `ui/components/MonmanLogo.kt` menggunakan Compose `Canvas` / `PathParser` dengan animasi bobbing & wink |
| **Ikon Kategori & Dompet (`CategoryIcon`)** | 35 mapping ikon Lucide di `CategoryIcon.tsx` (19 kategori sistem + 16 ikon dompet/custom) | Hanya sebagian ikon generik | Diporting lengkap 35 key 1:1 di `ui/components/CategoryIcon.kt` |

---

## 3. Rekonsiliasi Komponen Global & Shell Navigasi

| Komponen Global | Ketidaksesuaian Sebelumnya | Spesifikasi 1:1 yang Diimplementasikan |
| :--- | :--- | :--- |
| **Bottom Navigation (`MonmanBottomNav`)** | Memakai `NavigationBar` Material3 standar dengan FAB melayang di pojok kanan bawah | Bar putih tinggi kompak dengan border atas `#E2E8F0`/80%, 2 tab kiri (`Home`, `Dompet`), **tombol `+` bulat `#1D6BFF` (`52dp`) terangkat `-20dp` tepat di tengah dengan ring `4dp` `#FAF7F2` & shadow biru**, 2 tab kanan (`Laporan`, `Akun` ikon Gear), serta indikator garis biru (`16dp × 4dp`) di bawah tab aktif |
| **Bottom Sheet (`MonmanBottomSheet`)** | Memakai dialog/alert standar Material3 | Backdrop `#0B1D48` opacity 45%, surface `#FAF7F2` dengan sudut atas `28dp`, drag handle `44dp × 5dp` `#CBD5E1`, header judul + subjudul + tombol tutup bulat `32dp` putih |
| **Floating Top Toast** | Memakai `Snackbar` di bagian bawah | Pill melayang di bagian atas layar (`#0B1D48`, teks putih `12sp` SemiBold, shadow, auto-dismiss `2400ms`) persis `App.tsx` |
| **Transisi Antar Layar** | Perpindahan instan tanpa arah | Animasi transisi `push` (slide kanan → kiri), `pop` (slide kiri → kanan), dan `tab` (fade halus) + dukungan tombol Back fisik Android (`BackHandler`) |

---

## 4. Matriks Rekonsiliasi Seluruh Layar (`31 ScreenId`) & Overlay (`16 Sheet/Modal`)

### A. Auth & Onboarding (7 Layar + 1 Bottom Sheet)
1. **`FIX-01` (`SplashWelcomeScreen`):** Pill `monman`, `MonmanMascot` ukuran `176dp` dengan animasi kedip otomatis, headline `"a simple money\nmanagement app"`, CTA `"Mulai Sekarang"` (`AUTH-01`) & `"Sudah Punya Akun"` (`AUTH-02`).
2. **`AUTH-01` (`RegisterScreen`):** Header Back + `MonmanWordmark`, form Nama Panggilan, Email, Kata Sandi (toggle mata), tombol `"Daftar & Mulai Catat"`, tombol `"Daftar dengan Google"` (membuka picker akun), link `"Masuk di sini"`.
3. **`AUTH-02` (`LoginScreen`) + `AUTH-02b` (Google Account Picker Sheet):** Form Email & Kata Sandi (prefilled `dejan@monman.id` / `••••••••`), link `"Lupa kata sandi?"` (`AUTH-03`), `"Masuk ke monman"`, `"Masuk dengan Google"` → membuka bottom sheet `AUTH-02b` berisi `dejan.keluarga@gmail.com`, `ajeng.putri@gmail.com`, dan `"Gunakan akun Google lain"`.
4. **`AUTH-03` (`ForgotPasswordScreen`):** Kartu ikon amplop biru `#EEF4FF`, input Email Terdaftar, CTA `"Kirim Tautan Reset"` → `AUTH-03b`.
5. **`AUTH-03b` (`ForgotEmailSentScreen`):** Ikon hijau `MailCheck`, konfirmasi email tujuan, kartu kuning tips folder Spam/Promosi, CTA `"Buka Link Reset (Simulasi)"` (`AUTH-04`), tombol countdown 45 detik `"Kirim Ulang Email"`.
6. **`AUTH-04` (`NewPasswordScreen`):** Input Kata Sandi Baru & Konfirmasi Kata Sandi Baru dengan toggle show/hide, indikator validasi live `"Minimal 8 karakter kombinasi huruf/angka"`, CTA `"Simpan Kata Sandi Baru"` → `AUTH-04b`.
7. **`AUTH-04b` (`ResetSuccessScreen`):** Ikon centang hijau `#ECFDF5`, `"Kata Sandi Berhasil Diubah!"`, CTA `"Masuk Sekarang"` → `AUTH-02`.

### B. Home & Riwayat Transaksi (5 Layar + 6 Bottom Sheet)
8. **`FIX-02` (`HomeScreen`) + `HOME-01b` (Sheet Atur Total Saldo Utama):**
   - Header `MonmanWordmark` + `"Halo, Dejan"`.
   - Kartu Navy `#0B1D48` `Total Saldo Utama` dengan badge kuning `"+12% dari bulan kemarin"`, info jumlah dompet utama, dan tombol Gear yang membuka **`HOME-01b`** (checklist multi-dompet dengan tombol `"Simpan Pilihan"`).
   - 3 Quick Action tiles: `Scan QR` (kuning `#FCD133` → `FAMILY-01b` scan), `Transfer` (biru muda `#EEF4FF` → `TRANSFER-01`), `Dompet` (putih → `DOMPET-V2`).
   - Carousel horizontal `Anggaran Bulan Ini` (kartu berselang-seling Putih & Navy lebar `235dp`, tap → `ANGGARAN-03`, header `"+ Tambah Anggaran"` → `ANGGARAN-02`).
   - Daftar `Transaksi Terbaru` (3 transaksi teratas `TransactionRow` flat dengan pill dompet & pencatat `Anda`/`Ajeng`, tap → `TX-02`, `"Lihat Semua Transaksi"` → `TX-01`).
9. **`FIX-04` (`EmptyStateScreen`):** Header `monman` + `"Halo, Dejan"`, kotak kuning `224dp` berisi ilustrasi `empty_wallet_art.png`, judul `"Dompetmu masih sepi, nih!"`, CTA `"Tambah Transaksi Pertama"` (`CATAT-01`) & `"Kembali ke Demo Data"`.
10. **`TX-01` (`AllTransactionsScreen`) + `TX-01b` (Filter Transaksi Sheet):** Search bar dengan tombol clear, tombol Sliders membuka **`TX-01b`** (`Semua` / `Pengeluaran` / `Pemasukan` + `"Reset"` / `"Terapkan Filter"`), chip filter dompet horizontal, bar ringkasan `Masuk` (hijau) & `Keluar` (merah), daftar transaksi dikelompokkan per tanggal (`HARI INI · 17 DES`, `KEMARIN · 16 DES`, dst.).
11. **`TX-02` (`TransactionDetailScreen`) + `TX-02b` (Hapus Sheet) + `TX-02c` (Bagikan Bukti Sheet):** Header Back + `"Detail Transaksi"` + tombol Share (`TX-02c`: kartu pratinjau struk monman + `"Salin Teks"` & `"Kirim Gambar / WA"`), kartu hero Navy dengan nominal bertanda `+/-`, kartu rincian (`Kategori Sistem`, `Dompet Sumber`, `Dicatat Oleh`, `Waktu Transaksi`, `Catatan`), kartu link anggaran terkait (`ANGGARAN-03`), footer `"Hapus"` (`TX-02b`) & `"Edit Transaksi"` (`TX-03`).
12. **`TX-03` (`EditTransactionScreen`) + `TX-03a` (Kategori Sheet) + `TX-03b` (Kalender Des 2026 & Jam WIB Sheet) + `TX-03c` (Dompet Sheet):** Toggle `Pengeluaran`/`Pemasukan`, input nominal besar `24sp`, input judul, pemilih kategori (`TX-03a` dengan sub-kategori `Makan & Minum` → `Kopi` & `Jajanan / Snack`), pemilih tanggal & waktu (`TX-03b` grid kalender Desember 2026 + chip jam WIB), pemilih dompet (`TX-03c`), input catatan, footer `"Batal"` & `"Simpan Perubahan"`.

### C. Quick Record 3-Langkah & Hasil Simpan (1 Layar Multi-Step + 3 Overlay)
13. **`CATAT-01` (`QuickRecordScreen`) + `CATAT-03b` (Catatan Sheet) + `FIX-11` (Success Overlay) + `FIX-12` (Offline Saved Overlay):**
    - Header pill progres `• 1 / 3 · NOMINAL`, `• 2 / 3 · KATEGORI`, `• 3 / 3 · SUMBER DANA` + tombol tutup `X`.
    - **Step 1:** Segmented toggle `Uang keluar` (merah) / `Uang masuk` (hijau), display `RUPIAH (IDR)` `36sp`, pill kuning tebakan kategori otomatis, panel bawah putih dengan toggle `"Satu tangan"` / `"Penuh"` (mode satu tangan menggeser grid ke sisi kanan jempol), **grid keypad 4×4** (`1 2 3 +1rb`, `4 5 6 +5rb`, `7 8 9 +10rb`, `000 0 ⌫ +50rb`), baris `"Hapus semua"` & `"+100rb"`, tombol bulat Back & pill `"Lanjut ke Kategori →"`.
    - **Step 2:** Kartu ringkasan Navy di atas + sheet kategori putih dengan pill `Terakhir dipakai`, grid kategori utama, chip sub-kategori `Makan & Minum` (`Utama`, `Kopi`, `Jajanan / Snack`), tombol `+ Buat Baru`, dan CTA `"Pilih Dompet Sumber →"`.
    - **Step 3:** Kartu ringkasan Navy (dengan chip kategori) + sheet pemilih dompet sumber (radio card), pill `"+ Tambah catatan"` (membuka **`CATAT-03b`** dengan chip cepat `"Makan siang kantor"`, `"Belanja bulanan"`, `"Titipan keluarga"`, `"Bayar patungan"`), toggle demo `"Online"` / `" Test Offline"`, dan CTA `"Simpan Transaksi ✓"`.
    - **Overlay `FIX-11` & `FIX-12`:** Backdrop penuh `#0B1D48` dengan sheet putih berilustrasi `success_art.png` (`FIX-11`: `"Transaksi Tersimpan!"`) atau `offline_art.png` (`FIX-12`: `"Tersimpan di HP Kamu"` + badge `"MENUNGGU KONEKSI INTERNET"`), tombol `"Selesai"` & `"Catat Lagi"`.

### D. Transfer Antar Dompet (2 Layar + 2 Bottom Sheet)
14. **`TRANSFER-01` (`TransferFormScreen`) + Wallet Picker Sheet + `TRANSFER-02` (Konfirmasi Transfer Sheet):** Kartu Navy `NOMINAL TRANSFER` dengan input angka & chip cepat (`+100rb`, `+500rb`, `+1jt`, `Semua`), kartu `DARI DOMPET (SUMBER)` & `KE DOMPET TUJUAN` dengan tombol bulat mengambang `ArrowUpDown` untuk menukar dompet, kartu `CATATAN TRANSFER (OPSIONAL)`, pill info `"Bebas biaya admin · Tidak dihitung sebagai pengeluaran anggaran"`, serta bottom sheet konfirmasi **`TRANSFER-02`**.
15. **`TRANSFER-03` (`TransferSuccessScreen`):** Ikon centang hijau `#10B981`, judul `"Transfer Berhasil Dicatat!"`, nominal besar `26sp`, kartu ringkasan `Dari Dompet` → `Ke Dompet`, `Waktu`, `Dampak Anggaran: Netral (Bukan Pengeluaran)`, tombol `"Lihat Dompet"` & `"Kembali ke Home"`.

### E. Dompet & Anggaran (8 Layar + 4 Modal/Sheet)
16. **`DOMPET-V2` (`WalletListScreen`):** Header `"Dompet & Kantong"` + tombol `"Riwayat"` (`TX-01`), kartu kuning `#FCD133` `Total Semua Dompet` (menampilkan jumlah `Dompet Keluarga` & `Kantong Pribadi`), kartu `Anggaran Saya` (indikator `• Sehat • Warning • Over Budget` → `ANGGARAN-01`), daftar kartu dompet **expandable** (klik kartu membuka panel aksi `Default` / `Jadikan Default`, `"Lihat Detail Dompet"` → `WALLET-02`, `"Setting"` → `WALLET-04`), dan tombol kuning `"+ Tambah Dompet Baru"` (`WALLET-03`).
17. **`WALLET-02` (`WalletDetailScreen`) + `WALLET-02b` (Filter Sheet):** Kartu hero warna dinamis sesuai dompet (`navy`/`blue`/`yellow`/`lavender`/`white`), tombol `"Catat di Sini"`, `"Transfer"`, dan `"Pengaturan"` (khusus dompet keluarga menampilkan kartu anggota aktif → `FAMILY-01`), search bar + filter **`WALLET-02b`**, serta riwayat transaksi dompet tersebut.
18. **`WALLET-03` (`AddWalletScreen`) + `WALLET-03c` (Centered Icon Picker Modal):** Input Nama Dompet + tombol ikon `46dp` (membuka modal tengah **`WALLET-03c`** berisi 12 pilihan ikon), 5 chip `Kategori Dompet` (`Rekening Bank`, `E-Wallet`, `Tunai / Cash`, `Kartu Kredit`, `Tabungan / Invest`), kartu radio `Jenis Dompet` (`Dompet Pribadi` putih vs `Dompet Keluarga` navy), input `Saldo Awal`, 5 swatch `Warna Card` (`navy`, `white`, `blue`, `yellow`, `lavender`), tombol `"Simpan Dompet"`.
19. **`WALLET-04` (`WalletSettingsScreen`) + Kategori Sheet + Icon Modal + `WALLET-04c` (Arsipkan Dompet Sheet):** Edit Nama & Ikon, Kategori Dompet (bottom sheet 2 kolom), Warna Card, link `"Kelola & Undang Anggota"` (untuk dompet keluarga), tombol merah `"Hapus Dompet Ini"` yang membuka **`WALLET-04c`** (`"Arsipkan Dompet Ini?"` — menjelaskan transaksi tetap aman dan bisa dipulihkan di Arsip Dompet).
20. **`ANGGARAN-01` (`BudgetListScreen`):** Header Back + `"Anggaran Bulanan"` + tombol kuning `"+ Baru"` (`ANGGARAN-02`), seksi `ANGGARAN PRIBADI` (kartu putih) dan `ANGGARAN DOMPET KELUARGA` (kartu navy dikelompokkan per dompet keluarga), progress bar dengan warna status (`Sehat` / `Warning` / `Over`), tap kartu → `ANGGARAN-03`.
21. **`ANGGARAN-02` (`AddBudgetScreen`):** Toggle `Anggaran Pribadi` vs `Dompet Keluarga` (navy), chip kategori pengeluaran, input Nama Anggaran, input Batas Anggaran Bulanan + chip `+500rb`/`+1jt`/`+2jt`, pemilih dompet sumber (multi-checkbox untuk Pribadi, single-select untuk Keluarga), CTA `"Buat Anggaran"`.
22. **`ANGGARAN-03` (`BudgetDetailScreen`) + `ANGGARAN-03c` (Hapus Anggaran Sheet):** Kartu hero Navy progress anggaran, daftar `Transaksi Terkait Bulan Ini` (termasuk pencocokan sub-kategori `kopi` & `snack` ke anggaran `makan`), footer `"Hapus"` (`ANGGARAN-03c`) & `"Edit Anggaran"` (`ANGGARAN-03b`).
23. **`ANGGARAN-03b` (`EditBudgetScreen`):** Form edit Nama Anggaran, Batas Anggaran Bulanan, dan Dompet Sumber Terhubung + `"Batal"` / `"Simpan Perubahan"`.

### F. Laporan & Analitik (1 Layar Lengkap + 2 Bottom Sheet)
24. **`FIX-09` (`AnalyticsScreen`) + `FIX-09d` (Pilih Dompet Sheet) + `FIX-09f` (Detail Kategori Sheet):**
    - 3 pill periode (`Bulan Ini (Des)`, `Nov 2026`, `3 Bulan Terakhir`).
    - 3 chip cakupan (`Semua Gabungan`, `Dompet Keluarga`, `Dompet Pribadi`).
    - Dropdown pemilih dompet spesifik (**`FIX-09d`**) & chip filter anggota (`Semua`, `Dejan`, `Ajeng`, `Ibu`, `Adik`) saat cakupan `Dompet Keluarga` atau `Dompet Pribadi` aktif.
    - 2 kartu ringkasan `PEMASUKAN` (hijau) & `PENGELUARAN` (merah) + badge persentase perubahan.
    - Kartu kuning `#FFFBEB` `Insight Analisa` dengan ikon `Lightbulb`.
    - Kartu `Perbandingan Pemasukan vs Pengeluaran Anggota` (`FIX-09b`) dengan dual horizontal bar hijau/merah saat filter anggota `Semua`.
    - Kartu `Pengeluaran per Kategori` dengan **Canvas Donut Chart** interaktif (`Total Keluar` di tengah) + legenda persentase; tap irisan/baris membuka **`FIX-09f`** (`Detail Kategori` + tombol `"Lihat Semua di Riwayat"` → `TX-01`).
    - Kartu `Tren Pengeluaran Harian` dengan **Canvas Area & Line Chart** (`1 Des`..`30 Des` dan titik puncak merah di `12 Des`).

### G. Pengaturan, Arsip & Keluarga (7 Layar + 3 Bottom Sheet)
25. **`FIX-10` (`SettingsScreen`) + `SET-03` (Konfirmasi Keluar Sheet):** Header `"Pengaturan"`, kartu profil `"Keluarga Dejan · dejan@monman.id"`, daftar menu (`Kelola Dompet & Keluarga` → `FAMILY-00`, `Arsip Dompet` dengan badge `2 Arsip` → `SET-02`, `Pengingat Tagihan`, `Keamanan & PIN`, `Ekspor Laporan`, `Pusat Bantuan`), tombol merah `"Keluar Akun"` (**`SET-03`**), serta footer `MonmanMascot` + `monman · v1.0`.
26. **`SET-02` (`ArchivedWalletsScreen`):** Banner biru penjelasan arsip, daftar dompet yang diarsipkan (`Tabungan Liburan Bali`, `Dompet Tunai Lama`) beserta saldo akhir & jumlah transaksi, tombol `"Pulihkan Dompet"` (mengembalikan dompet ke daftar aktif), dan empty state jika tidak ada arsip.
27. **`FAMILY-00` (`FamilyWalletListScreen`):** Daftar seluruh dompet keluarga aktif dengan badge jumlah anggota & preview nama anggota, tap kartu → `FAMILY-01`, serta CTA `"+ Buat Dompet Keluarga Baru"` (`WALLET-03` dengan default tipe `family`).
28. **`FAMILY-01` (`FamilySettingsScreen`) + `FAMILY-01e` (Kelola Peran Anggota Sheet):** Kartu hero Navy dompet keluarga, daftar anggota aktif (tap anggota non-Admin membuka **`FAMILY-01e`** untuk ubah peran `Anggota (Catat & Lihat)` / `Lihat Saja (View Only)` atau `"Keluarkan dari Dompet Keluarga"`), kartu `Undang Anggota Baru` (input email + `"Undang"`), box kode `monman.app/join/FAM-8821` (tombol salin), dan tombol `"Tampilkan / Scan QR Gabung Keluarga"` (`FAMILY-01b`).
29. **`FAMILY-01b` (`FamilyQrScreen` — Mode `Show QR` & `Scan QR`) + `FAMILY-01d` (Pilih QR dari Galeri Sheet):**
    - **Mode `Show QR` (Light `#FAF7F2`):** Segmented switch `Show QR` / `Scan QR`, kartu putih menampilkan QR matriks `#0B1D48` dengan emblem tengah `"m"` kuning (`Fredoka Bold`), tombol salin `"Kode Gabung: FAM-8821"`, dan CTA `"Bagikan QR / Link"`.
    - **Mode `Scan QR` (Dark `#0B1D48`):** Segmented switch gelap, bingkai viewfinder kamera dengan sudut kuning `#FCD133` dan **animasi garis laser kuning naik-turun**, input manual `"PUNYA KODE GABUNG MANUAL?"` + tombol `"Gabung"`, serta footer `"Pilih dari Galeri"` (**`FAMILY-01d`** 6 tile galeri dengan deteksi QR) & `"Simulasi Scan Berhasil"` → `FAMILY-02`.
30. **`FAMILY-02` (`InviteAcceptScreen`):** Header `MonmanWordmark`, kartu undangan dengan avatar `AD` ↔ ikon `UserCheck`, badge `"UNDANGAN DOMPET KELUARGA"`, judul `"Dejan mengundangmu bergabung"`, detail `"Dompet Keluarga (Belanja)"`, CTA `"Gabung ke Dompet Keluarga"` (`FAMILY-02b`) & `"Tolak Undangan"`.
31. **`FAMILY-02b` (`FamilyJoinedScreen`):** Header `"Gabung Berhasil"` + `MonmanWordmark`, kartu perayaan ikon `PartyPopper` kuning `"Berhasil Bergabung!"`, CTA `"Buka Dompet Keluarga"` (tab `Dompet`) & `"Kembali ke Home"` (tab `Home`).
