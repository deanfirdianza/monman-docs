# `monman` Entity Relationship Diagram (ERD) — Strict 3NF

- **Product:** `monman`
- **Status:** `Revised (Normalized to 3NF)`
- **Source Coverage:** 31 screens + bottom sheets (`FIX-01`..`FAMILY-02b`) in [project/src/types/monman.ts](../../project/src/types/monman.ts), [project/src/state/useMonmanStore.tsx](../../project/src/state/useMonmanStore.tsx), [product-brief.md](./product-brief.md), [user-flows.md](./user-flows.md), and [screen-inventory.md](./screen-inventory.md)
- **Target Runtime:** Backend RDBMS (PostgreSQL) + Local Offline-First Cache (Android Room / SQLite)

---

## 1. Domain Overview (11 Tabel Inti — 3NF)

Seluruh skema dinormalisasi ke **Third Normal Form (3NF)** menjadi **11 tabel inti**:

1. **Identity, Auth & Settings (4):** `USERS`, `USER_SETTINGS`, `USER_OAUTH_ACCOUNTS`, `PASSWORD_RESET_TOKENS`
2. **Wallets & Family Membership (2):** `WALLETS`, `WALLET_MEMBERS` *(menggabungkan anggota aktif & undangan via `status = 'MEMBER' | 'INVITED'`)*
3. **Categories, Ledger & Internal Transfers (3):** `CATEGORIES`, `TRANSACTIONS`, `WALLET_TRANSFERS` *(1:1 FK ke `TRANSACTIONS` tanpa duplikasi nominal/detail transaksi)*
4. **Budgets (2):** `BUDGETS`, `BUDGET_WALLETS`

---

## 2. Entity Relationship Diagram (Mermaid)

```mermaid
erDiagram
    USERS {
        uuid id PK
        varchar full_name
        varchar email UK
        varchar password_hash "nullable for OAuth"
        varchar avatar_url "nullable"
        varchar pin_hash "nullable"
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    USER_SETTINGS {
        uuid user_id PK, FK
        varchar language "id | en"
        varchar hand_preference "LEFT | RIGHT"
        varchar preferred_keypad_mode "ONE_HAND | TWO_HAND"
        char default_currency "IDR"
        varchar theme_mode "LIGHT | DARK | SYSTEM"
        boolean bill_reminder_enabled
        boolean push_notification_enabled
        boolean biometric_enabled
        timestamptz updated_at
    }

    USER_OAUTH_ACCOUNTS {
        uuid id PK
        uuid user_id FK
        varchar provider "GOOGLE"
        varchar provider_user_id UK
        varchar provider_email
        timestamptz created_at
    }

    PASSWORD_RESET_TOKENS {
        uuid id PK
        uuid user_id FK
        varchar token_hash UK
        timestamptz expires_at "TTL 15 menit"
        timestamptz used_at
        timestamptz created_at
    }

    WALLETS {
        uuid id PK
        varchar name
        varchar type "PERSONAL | FAMILY"
        varchar wallet_category "BANK_ACCOUNT | E_MONEY | CASH | CREDIT_CARD | INVESTMENT"
        varchar icon
        varchar color_theme "NAVY | YELLOW | BLUE | WHITE | LAVENDER"
        varchar account_digits "nullable"
        bigint initial_balance "IDR"
        char currency "IDR"
        bigint monthly_target "nullable, IDR"
        varchar join_code UK "nullable, QR FAM-8821"
        timestamptz archived_at "NULL = aktif"
        timestamptz created_at
        timestamptz updated_at
    }

    WALLET_MEMBERS {
        uuid id PK
        uuid wallet_id FK
        uuid user_id FK "nullable saat INVITED non-user"
        varchar invited_email "nullable, eksklusif dgn user_id"
        uuid invited_by_user_id FK "nullable utk OWNER"
        varchar role "OWNER | CO_OWNER | MEMBER"
        varchar status "MEMBER | INVITED"
        boolean is_default "per-user default"
        boolean include_in_home_balance "HOME-01b"
        timestamptz created_at
        timestamptz joined_at "nullable saat INVITED"
    }

    CATEGORIES {
        varchar id PK "slug e.g. makan, kopi, gaji"
        varchar parent_id FK "nullable, group rollup"
        varchar label
        varchar type "EXPENSE | INCOME"
        varchar icon_name
        varchar color_hex
        varchar bg_hex
        boolean is_system
        smallint sort_order
    }

    TRANSACTIONS {
        uuid id PK
        uuid wallet_id FK "nullable utk TRANSFER"
        varchar category_id FK "nullable utk TRANSFER"
        uuid recorded_by_user_id FK "atribusi pencatat"
        varchar entry_type "CASHFLOW | TRANSFER"
        varchar title
        bigint amount "IDR > 0"
        varchar note "nullable"
        timestamptz occurred_at "editable via TX-03b"
        varchar sync_status "SYNCED | PENDING_SYNC | FAILED"
        uuid client_temp_id UK "offline idempotency"
        timestamptz created_at
        timestamptz updated_at
    }

    WALLET_TRANSFERS {
        uuid transaction_id PK, FK
        uuid from_wallet_id FK
        uuid to_wallet_id FK
        varchar reference_code UK "e.g. TRF-20261212-001"
        varchar status "COMPLETED | PENDING | FAILED"
    }

    BUDGETS {
        uuid id PK
        uuid created_by_user_id FK
        varchar category_id FK
        varchar name
        bigint limit_amount "IDR > 0"
        varchar period_type "MONTHLY"
        boolean show_on_home
        timestamptz created_at
        timestamptz updated_at
    }

    BUDGET_WALLETS {
        uuid budget_id PK, FK
        uuid wallet_id PK, FK
    }

    USERS ||--|| USER_SETTINGS : "configures"
    USERS ||--o{ USER_OAUTH_ACCOUNTS : "links"
    USERS ||--o{ PASSWORD_RESET_TOKENS : "requests"
    USERS ||--o{ WALLET_MEMBERS : "participates_in"
    USERS ||--o{ WALLET_MEMBERS : "invites"
    WALLETS ||--|{ WALLET_MEMBERS : "has_members"
    CATEGORIES |o--o{ CATEGORIES : "groups"
    WALLETS ||--o{ TRANSACTIONS : "contains"
    CATEGORIES ||--o{ TRANSACTIONS : "classifies"
    USERS ||--o{ TRANSACTIONS : "records"
    TRANSACTIONS ||--o| WALLET_TRANSFERS : "has_transfer_detail"
    WALLETS ||--o{ WALLET_TRANSFERS : "transfers_from"
    WALLETS ||--o{ WALLET_TRANSFERS : "transfers_to"
    USERS ||--o{ BUDGETS : "creates"
    CATEGORIES ||--o{ BUDGETS : "tracks"
    BUDGETS ||--|{ BUDGET_WALLETS : "monitors"
    WALLETS ||--o{ BUDGET_WALLETS : "linked_to"
```

---

## 3. Audit Normalisasi (1NF → 2NF → 3NF)

Perubahan utama yang diterapkan agar seluruh entitas memenuhi **3NF** (tidak ada *repeating groups*, tidak ada *partial dependency*, tidak ada *transitive dependency*, dan tidak ada kolom turunan/duplikat):

| Issue Sebelumnya | Jenis Pelanggaran | Solusi 3NF |
| :--- | :--- | :--- |
| Tabel `WALLET_INVITATIONS` terpisah dari `WALLET_MEMBERS` | Over-fragmentasi & duplikasi relasi `(wallet_id, user/email, role)` | Dihapus; digabung ke `WALLET_MEMBERS` dengan kolom static `status` (`'MEMBER' \| 'INVITED'`). Kode QR/gabung (`FAM-8821`) dipindah ke `WALLETS.join_code`. |
| `WALLET_TRANSFERS` menyimpan `amount`, `admin_fee`, `note`, `transferred_at`, `initiated_by_user_id`, `sync_status`, `client_temp_id` | Redundansi data ledger terhadap `TRANSACTIONS` | `WALLET_TRANSFERS` dijadikan tabel detail 1:1 dengan `transaction_id (PK, FK -> TRANSACTIONS.id)` dan hanya menyimpan `from_wallet_id`, `to_wallet_id`, `reference_code`, dan `status`. Semua data nominal, catatan, waktu, & pencatat bersumber tunggal di `TRANSACTIONS`. |
| `BUDGET_WALLETS.category_id` pada PK `(budget_id, wallet_id)` | **Pelanggaran 2NF** (*partial dependency*: `budget_id -> category_id`) | Kolom `category_id` dihapus dari `BUDGET_WALLETS`; aturan *"1 dompet maks. 1 anggaran per kategori"* ditegakkan via trigger/service layer. |
| `WALLETS.balance` (cached) berdampingan dengan `initial_balance` | Kolom turunan (*derived attribute*) rentan *update anomaly* | Dihapus dari tabel dasar; saldo berjalan dihitung dari `initial_balance` + agregasi `TRANSACTIONS` & `WALLET_TRANSFERS` (bisa pakai SQL View / Materialized View untuk optimasi baca). |
| `WALLETS.is_archived` berdampingan dengan `archived_at` | **Pelanggaran 3NF** (`archived_at -> is_archived`) | `is_archived` dihapus; status arsip ditentukan tunggal dari `archived_at IS NOT NULL`. |
| `WALLETS.owner_id` berdampingan dengan `WALLET_MEMBERS (role = 'OWNER')` | Redundansi kepemilikan (*update anomaly*) | `owner_id` dihapus dari `WALLETS`; kepemilikan bersumber tunggal di `WALLET_MEMBERS` (`role = 'OWNER'`). |
| `TRANSACTIONS.type` (`EXPENSE`/`INCOME`) berdampingan dengan `CATEGORIES.type` | **Pelanggaran 3NF** (*transitive dependency*: `tx.id -> category_id -> categories.type`) | Diganti menjadi `entry_type` (`'CASHFLOW' \| 'TRANSFER'`). Untuk `CASHFLOW`, sifat `EXPENSE`/`INCOME` diambil langsung dari `CATEGORIES.type`. |
| `BUDGETS.scope` (`personal`/`family`) berdampingan dengan `WALLETS.type` | **Pelanggaran 3NF** (duplikasi tipe dompet di anggaran) | `scope` dihapus dari `BUDGETS`; cakupan pribadi/keluarga diturunkan dari `WALLETS.type` melalui `BUDGET_WALLETS`. |
| `USERS.avatar_initials`, `avatar_bg_color`, `avatar_text_color` | Atribut turunan dari `full_name` & pasangan warna UI (`bg -> text`) | Dihapus; diganti `avatar_url` (nullable), sedangkan inisial & warna fallback dihitung di sisi UI. |
| Preferensi aplikasi (`preferred_keypad_mode`, bahasa, tangan kiri/kanan, notifikasi, tema) bercampur di `USERS` | Pemisahan concern identitas/kredensial vs konfigurasi preferensi user | Dipisah ke tabel `USER_SETTINGS` (1:1 via `user_id PK, FK -> USERS.id`) agar tabel `USERS` tetap ramping khusus identitas & autentikasi. |

---

## 4. Data Dictionary & Constraints

### 4.1 Identity, Auth & User Settings

#### `USERS`
| Column | Type | Key / Constraint | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identifier unik pengguna. |
| `full_name` | `VARCHAR(120)` | `NOT NULL` | Nama lengkap pengguna (`AUTH-01`, sapaan `FIX-02`, atribusi transaksi). |
| `email` | `VARCHAR(255)` | `UNIQUE, NOT NULL` | Email terdaftar (case-insensitive unique index). |
| `password_hash` | `VARCHAR(255)` | `NULLABLE` | Hash sandi (Argon2/Bcrypt); `NULL` jika daftar murni via Google OAuth. |
| `avatar_url` | `VARCHAR(500)` | `NULLABLE` | URL foto profil opsional (inisial diturunkan dari `full_name` di UI). |
| `pin_hash` | `VARCHAR(255)` | `NULLABLE` | Hash PIN keamanan (`FIX-10`). |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | Waktu registrasi. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Waktu pembaruan terakhir. |
| `deleted_at` | `TIMESTAMPTZ` | `NULLABLE` | Soft delete akun agar histori pencatat di dompet bersama tetap utuh. |

#### `USER_SETTINGS`
Menyimpan seluruh preferensi aplikasi per pengguna secara terpisah (relasi 1:1 dengan `USERS`).

| Column | Type | Key / Constraint | Description |
| :--- | :--- | :--- | :--- |
| `user_id` | `UUID` | `PK, FK -> USERS.id ON DELETE CASCADE` | Pemilik pengaturan (1:1 dengan `USERS`). |
| `language` | `VARCHAR(10)` | `NOT NULL, DEFAULT 'id'` | Preferensi bahasa antarmuka (`id`, `en`). |
| `hand_preference` | `VARCHAR(10)` | `NOT NULL, DEFAULT 'RIGHT'` | Preferensi tangan dominan (`LEFT` / `RIGHT`) untuk posisi offset keypad satu tangan (`CATAT-01a`) & kontrol *thumb-zone*. |
| `preferred_keypad_mode` | `VARCHAR(16)` | `NOT NULL, DEFAULT 'ONE_HAND'` | Mode keypad default (`ONE_HAND` / `TWO_HAND`) pada `CATAT-01a/b`. |
| `default_currency` | `CHAR(3)` | `NOT NULL, DEFAULT 'IDR'` | Mata uang default untuk pembuatan dompet baru & ringkasan laporan. |
| `theme_mode` | `VARCHAR(16)` | `NOT NULL, DEFAULT 'LIGHT'` | Preferensi tema (`LIGHT`, `DARK`, `SYSTEM`; MVP default `LIGHT`). |
| `bill_reminder_enabled` | `BOOLEAN` | `NOT NULL, DEFAULT true` | Toggle fitur *Pengingat Tagihan* (`FIX-10`). |
| `push_notification_enabled` | `BOOLEAN` | `NOT NULL, DEFAULT true` | Toggle notifikasi aktivitas transaksi dompet keluarga & anggaran. |
| `biometric_enabled` | `BOOLEAN` | `NOT NULL, DEFAULT false` | Toggle autentikasi biometrik (sidik jari/wajah) pada *Keamanan & PIN* (`FIX-10`). |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Waktu perubahan pengaturan terakhir. |

#### `USER_OAUTH_ACCOUNTS`
| Column | Type | Key / Constraint | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identifier unik tautan OAuth. |
| `user_id` | `UUID` | `FK -> USERS.id, NOT NULL` | Akun `monman` terkait. |
| `provider` | `VARCHAR(32)` | `NOT NULL` | Penyedia OAuth (`GOOGLE`) — `AUTH-02b`. |
| `provider_user_id` | `VARCHAR(255)` | `NOT NULL` | Subject ID (`sub`) penyedia. `UNIQUE(provider, provider_user_id)`. |
| `provider_email` | `VARCHAR(255)` | `NOT NULL` | Email pada akun penyedia OAuth (bisa berbeda dari `USERS.email`). |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | Waktu penautan akun. |

#### `PASSWORD_RESET_TOKENS`
| Column | Type | Key / Constraint | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identifier unik token reset. |
| `user_id` | `UUID` | `FK -> USERS.id, NOT NULL` | Akun target reset sandi (`AUTH-03`..`AUTH-04b`). |
| `token_hash` | `VARCHAR(255)` | `UNIQUE, NOT NULL` | Hash token tautan reset. |
| `expires_at` | `TIMESTAMPTZ` | `NOT NULL` | Batas berlaku token (**15 menit**). |
| `used_at` | `TIMESTAMPTZ` | `NULLABLE` | Diisi saat kata sandi selesai diubah (`NULL` = belum dipakai). |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | Waktu permintaan (dipakai juga untuk cooldown kirim ulang 45 detik). |

---

### 4.2 Wallets & Family Membership

#### `WALLETS`
| Column | Type | Key / Constraint | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identifier unik dompet. |
| `name` | `VARCHAR(100)` | `NOT NULL` | Nama dompet (`Dompet Keluarga 1 · Rumah`, `BCA Utama`, `GoPay`, dll.). |
| `type` | `VARCHAR(16)` | `NOT NULL` | `PERSONAL` atau `FAMILY`. |
| `wallet_category` | `VARCHAR(24)` | `NOT NULL` | `BANK_ACCOUNT`, `E_MONEY`, `CASH`, `CREDIT_CARD`, atau `INVESTMENT`. |
| `icon` | `VARCHAR(32)` | `NOT NULL` | Key ikon (`bank`, `ewallet`, `cash`, `card`, `invest`, `family`, `plane`, dll.). |
| `color_theme` | `VARCHAR(16)` | `NOT NULL, DEFAULT 'WHITE'` | Tema warna kartu (`NAVY`, `YELLOW`, `BLUE`, `WHITE`, `LAVENDER`). |
| `account_digits` | `VARCHAR(20)` | `NULLABLE` | 4 digit belakang rekening/kartu (`•••• 8219`). |
| `initial_balance` | `BIGINT` | `NOT NULL, DEFAULT 0` | Saldo awal saat dompet dibuat (`WALLET-03`) dalam IDR. |
| `currency` | `CHAR(3)` | `NOT NULL, DEFAULT 'IDR'` | Kode mata uang ISO 4217. |
| `monthly_target` | `BIGINT` | `NULLABLE` | Target pengeluaran bulanan dompet untuk progress bar `WALLET-02`. |
| `join_code` | `VARCHAR(32)` | `UNIQUE, NULLABLE` | Kode gabung / payload QR (`FAM-8821`) untuk `FAMILY-01b`; `NULL` jika `type = 'PERSONAL'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULLABLE` | `NULL` = dompet aktif; terisi = terarsip di `SET-02` (`WALLET-04c`). |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | Waktu pembuatan dompet. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Waktu pembaruan terakhir. |

#### `WALLET_MEMBERS`
Menggabungkan keanggotaan aktif, undangan tertunda (*Pending*), dan preferensi dompet per pengguna dalam satu tabel.

| Column | Type | Key / Constraint | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identifier unik keanggotaan / undangan. |
| `wallet_id` | `UUID` | `FK -> WALLETS.id, NOT NULL` | Dompet terkait. |
| `user_id` | `UUID` | `FK -> USERS.id, NULLABLE` | Diisi jika anggota/penerima undangan sudah punya akun `monman`. |
| `invited_email` | `VARCHAR(255)` | `NULLABLE` | Diisi **hanya** saat `status = 'INVITED'` untuk email yang belum terdaftar di `USERS` (dibersihkan ke `NULL` begitu `user_id` terhubung, mencegah duplikasi dengan `USERS.email`). |
| `invited_by_user_id` | `UUID` | `FK -> USERS.id, NULLABLE` | Pengundang (`NULL` untuk `OWNER` pembuat dompet). |
| `role` | `VARCHAR(16)` | `NOT NULL` | `OWNER`, `CO_OWNER`, atau `MEMBER`. |
| `status` | `VARCHAR(16)` | `NOT NULL` | Static value: **`MEMBER`** (anggota aktif) atau **`INVITED`** (menunggu konfirmasi di `FAMILY-01f` / `FAMILY-02`). |
| `is_default` | `BOOLEAN` | `NOT NULL, DEFAULT false` | Dompet default pilihan user saat `CATAT-03` (maks. 1 per `user_id`). |
| `include_in_home_balance` | `BOOLEAN` | `NOT NULL, DEFAULT true` | Pilihan dompet pada kartu *Total Saldo Utama* di `FIX-02` (`HOME-01b`). |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | Waktu dibuat / undangan dikirim. |
| `joined_at` | `TIMESTAMPTZ` | `NULLABLE` | Waktu bergabung (`NULL` selama `status = 'INVITED'`). |

> **Check Constraint (3NF Guard):**
> `CHECK ((user_id IS NOT NULL AND invited_email IS NULL) OR (user_id IS NULL AND invited_email IS NOT NULL AND status = 'INVITED'))`
> dan `CHECK (status IN ('MEMBER', 'INVITED'))`.

---

### 4.3 Categories, Ledger & Internal Transfers

#### `CATEGORIES`
| Column | Type | Key / Constraint | Description |
| :--- | :--- | :--- | :--- |
| `id` | `VARCHAR(40)` | `PK` | Slug unik (`makan`, `groceries`, `kopi`, `transport`, `tagihan`, `gaji`, dll.). |
| `parent_id` | `VARCHAR(40)` | `FK -> CATEGORIES.id, NULLABLE` | Kategori induk untuk rollup analitik/anggaran (mis. `kopi` & `snack` → `makan`). |
| `label` | `VARCHAR(60)` | `NOT NULL` | Label kategori pada UI. |
| `type` | `VARCHAR(16)` | `NOT NULL` | `EXPENSE` atau `INCOME` (sumber tunggal tipe arus kas). |
| `icon_name` | `VARCHAR(40)` | `NOT NULL` | Nama ikon Lucide / VectorDrawable. |
| `color_hex` | `VARCHAR(9)` | `NOT NULL` | Warna ikon/accent. |
| `bg_hex` | `VARCHAR(9)` | `NOT NULL` | Warna latar badge. |
| `is_system` | `BOOLEAN` | `NOT NULL, DEFAULT true` | Menandai kategori bawaan sistem (`TX-02`). |
| `sort_order` | `SMALLINT` | `NOT NULL, DEFAULT 0` | Urutan tampilan grid `CATAT-02`. |

#### `TRANSACTIONS`
Tabel buku besar utama untuk transaksi arus kas (`CASHFLOW`) maupun transfer internal (`TRANSFER`).

| Column | Type | Key / Constraint | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identifier unik transaksi. |
| `wallet_id` | `UUID` | `FK -> WALLETS.id, NULLABLE` | Wajib terisi jika `entry_type = 'CASHFLOW'`; **`NULL` jika `entry_type = 'TRANSFER'`** (karena dompet asal & tujuan ada di `WALLET_TRANSFERS`). |
| `category_id` | `VARCHAR(40)` | `FK -> CATEGORIES.id, NULLABLE` | Wajib terisi jika `entry_type = 'CASHFLOW'` (menentukan `EXPENSE`/`INCOME`); **`NULL` jika `entry_type = 'TRANSFER'`**. |
| `recorded_by_user_id` | `UUID` | `FK -> USERS.id, NOT NULL` | User pencatat transaksi / inisiator transfer (atribusi *Dejan*, *Ajeng*, *Ibu*, *Adik*). |
| `entry_type` | `VARCHAR(16)` | `NOT NULL` | `CASHFLOW` (pemasukan/pengeluaran via `CATEGORIES.type`) atau `TRANSFER` (memiliki baris 1:1 di `WALLET_TRANSFERS`). |
| `title` | `VARCHAR(120)` | `NOT NULL` | Judul transaksi (`Kopi Kenangan`, `Transfer Antar Dompet`, dll.). |
| `amount` | `BIGINT` | `NOT NULL, CHECK (amount > 0)` | Nominal transaksi / transfer dalam IDR. |
| `note` | `VARCHAR(255)` | `NULLABLE` | Catatan transaksi atau transfer (`CATAT-03b`, `TRANSFER-01`). |
| `occurred_at` | `TIMESTAMPTZ` | `NOT NULL` | Tanggal & jam transaksi/transfer (editable via `TX-03b`). |
| `sync_status` | `VARCHAR(16)` | `NOT NULL, DEFAULT 'SYNCED'` | `SYNCED`, `PENDING_SYNC`, atau `FAILED` (`FIX-12`). |
| `client_temp_id` | `UUID` | `UNIQUE, NULLABLE` | Kunci idempotensi retry sinkronisasi offline mobile. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | Waktu record dibuat. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Waktu pembaruan terakhir. |

> **Check Constraint:**
> `CHECK ((entry_type = 'CASHFLOW' AND wallet_id IS NOT NULL AND category_id IS NOT NULL) OR (entry_type = 'TRANSFER' AND wallet_id IS NULL AND category_id IS NULL))`

#### `WALLET_TRANSFERS`
Tabel ekstensi 1:1 dari `TRANSACTIONS` khusus untuk detail transfer antar dompet (`TRANSFER-01`, `TRANSFER-02`, `TRANSFER-03`). Tidak menduplikasi `amount`, `note`, `occurred_at`, maupun `recorded_by_user_id`.

| Column | Type | Key / Constraint | Description |
| :--- | :--- | :--- | :--- |
| `transaction_id` | `UUID` | `PK, FK -> TRANSACTIONS.id ON DELETE CASCADE` | Relasi 1:1 ke transaksi induk (`TRANSACTIONS.entry_type = 'TRANSFER'`). |
| `from_wallet_id` | `UUID` | `FK -> WALLETS.id, NOT NULL` | Dompet asal dana. `CHECK (from_wallet_id <> to_wallet_id)`. |
| `to_wallet_id` | `UUID` | `FK -> WALLETS.id, NOT NULL` | Dompet tujuan dana. |
| `reference_code` | `VARCHAR(40)` | `UNIQUE, NOT NULL` | Kode referensi bukti transfer internal (mis. `TRF-20261212-001`). |
| `status` | `VARCHAR(16)` | `NOT NULL, DEFAULT 'COMPLETED'` | Status eksekusi transfer (`COMPLETED`, `PENDING`, `FAILED`). |

---

### 4.4 Budgets

#### `BUDGETS`
| Column | Type | Key / Constraint | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identifier unik anggaran. |
| `created_by_user_id` | `UUID` | `FK -> USERS.id, NOT NULL` | Pembuat anggaran. |
| `category_id` | `VARCHAR(40)` | `FK -> CATEGORIES.id, NOT NULL` | Kategori pengeluaran yang dipantau (`CATEGORIES.type = 'EXPENSE'`). |
| `name` | `VARCHAR(100)` | `NOT NULL` | Nama anggaran (`Makan & Minum`, `Belanja Keluarga`, dll.). |
| `limit_amount` | `BIGINT` | `NOT NULL, CHECK (limit_amount > 0)` | Batas pengeluaran per periode dalam IDR. |
| `period_type` | `VARCHAR(16)` | `NOT NULL, DEFAULT 'MONTHLY'` | Siklus reset anggaran (`MONTHLY`). |
| `show_on_home` | `BOOLEAN` | `NOT NULL, DEFAULT true` | Menentukan visibilitas di carousel anggaran `FIX-02`. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | Waktu pembuatan anggaran. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Waktu pembaruan terakhir. |

#### `BUDGET_WALLETS`
| Column | Type | Key / Constraint | Description |
| :--- | :--- | :--- | :--- |
| `budget_id` | `UUID` | `PK, FK -> BUDGETS.id ON DELETE CASCADE` | Anggaran terkait. |
| `wallet_id` | `UUID` | `PK, FK -> WALLETS.id ON DELETE CASCADE` | Dompet sumber dana yang dipantau. |

---

## 5. Business Rules, Derived Views & Indexes

### 5.1 Business Rules
- **`BR-01` (1 Dompet Maks. 1 Anggaran per Kategori — `ANGGARAN-02`):** Ditegakkan melalui trigger / validasi transaksional saat insert ke `BUDGET_WALLETS` (memeriksa tidak ada baris lain pada `wallet_id` yang sama yang terhubung ke `BUDGETS` dengan `category_id` sama) tanpa melanggar 2NF/3NF.
- **`BR-02` (Homogenitas Tipe Dompet pada Anggaran):** Semua `wallet_id` yang terhubung ke satu `budget_id` harus bertipe sama (`PERSONAL` 1..N dompet, atau `FAMILY` tepat 1 dompet).
- **`BR-03` (Arsip Dompet — `WALLET-04c` & `SET-02`):** Dompet dengan histori transaksi (`TRANSACTIONS` atau `WALLET_TRANSFERS`) dilindungi `ON DELETE RESTRICT` dan diarsipkan dengan mengisi `WALLETS.archived_at = NOW()`.
- **`BR-04` (1 Owner & 1 Default Wallet):**
  - Setiap dompet memiliki tepat 1 anggota `role = 'OWNER'` & `status = 'MEMBER'`.
  - Setiap user memiliki maksimal 1 dompet dengan `is_default = true`.
- **`BR-05` (Perhitungan Saldo & Realisasi Anggaran):**
  - **Saldo Dompet** dihitung dari `WALLETS.initial_balance + SUM(INCOME) - SUM(EXPENSE) + SUM(TRANSFER IN) - SUM(TRANSFER OUT)` (disediakan lewat SQL View `v_wallet_balances`).
  - **Terpakai Anggaran (`spent`)** dihitung dari `SUM(TRANSACTIONS.amount)` untuk `entry_type = 'CASHFLOW'`, `CATEGORIES.type = 'EXPENSE'`, pada bulan berjalan di dompet yang terdaftar pada `BUDGET_WALLETS`.

### 5.2 Recommended Indexes

```sql
-- 1. Uniqueness anggota & undangan per dompet
CREATE UNIQUE INDEX uq_wm_wallet_user
  ON wallet_members (wallet_id, user_id) WHERE user_id IS NOT NULL;
CREATE UNIQUE INDEX uq_wm_wallet_invited_email
  ON wallet_members (wallet_id, lower(invited_email)) WHERE invited_email IS NOT NULL;
CREATE UNIQUE INDEX uq_wm_one_owner_per_wallet
  ON wallet_members (wallet_id) WHERE role = 'OWNER';
CREATE UNIQUE INDEX uq_wm_default_wallet_per_user
  ON wallet_members (user_id) WHERE is_default = true AND status = 'MEMBER';

-- 2. Query riwayat transaksi, detail dompet, & analitik (WALLET-02, TX-01, FIX-09)
CREATE INDEX idx_tx_wallet_occurred
  ON transactions (wallet_id, occurred_at DESC) WHERE entry_type = 'CASHFLOW';
CREATE INDEX idx_tx_wallet_cat_occurred
  ON transactions (wallet_id, category_id, occurred_at DESC) WHERE entry_type = 'CASHFLOW';
CREATE INDEX idx_tx_recorder_occurred
  ON transactions (recorded_by_user_id, occurred_at DESC);

-- 3. Query mutasi transfer masuk/keluar per dompet (v_wallet_balances, TRANSFER-03)
CREATE INDEX idx_transfers_from_wallet ON wallet_transfers (from_wallet_id);
CREATE INDEX idx_transfers_to_wallet ON wallet_transfers (to_wallet_id);
```

---

## 6. Screen-to-Entity Traceability Matrix

| Screen / Overlay ID | Feature Area | Entities Touched |
| :--- | :--- | :--- |
| `AUTH-01`, `AUTH-02`, `AUTH-02b` | Register, Login, Google OAuth | `USERS`, `USER_OAUTH_ACCOUNTS` |
| `AUTH-03`, `AUTH-03b`, `AUTH-04`, `AUTH-04b` | Lupa & Reset Kata Sandi | `USERS`, `PASSWORD_RESET_TOKENS` |
| `FIX-02`, `HOME-01b` | Home & Atur Total Saldo Utama | `USERS`, `WALLETS`, `WALLET_MEMBERS`, `BUDGETS`, `TRANSACTIONS`, `WALLET_TRANSFERS` |
| `TX-01`, `TX-01b`, `TX-02`, `TX-02b/c`, `TX-03`, `TX-03a/b/c` | Riwayat, Detail, Edit, Hapus, & Bukti | `TRANSACTIONS`, `WALLETS`, `CATEGORIES`, `USERS`, `BUDGETS` |
| `CATAT-01`, `CATAT-03b`, `FIX-11`, `FIX-12` | Catat Cepat 3-Step & Offline Sync | `TRANSACTIONS`, `WALLETS`, `WALLET_MEMBERS`, `CATEGORIES`, `BUDGETS`, `USER_SETTINGS` |
| `TRANSFER-01`, `TRANSFER-02`, `TRANSFER-03` | Transfer Internal Antar Dompet | `TRANSACTIONS`, `WALLET_TRANSFERS`, `WALLETS`, `USERS` |
| `DOMPET-V2`, `WALLET-02`, `WALLET-02b`, `WALLET-03`, `WALLET-04`, `WALLET-04c` | Multi-Kantong, Detail, Setting & Arsip | `WALLETS`, `WALLET_MEMBERS`, `TRANSACTIONS`, `WALLET_TRANSFERS`, `CATEGORIES`, `BUDGETS` |
| `ANGGARAN-01`, `ANGGARAN-02`, `ANGGARAN-03`, `ANGGARAN-03b/c` | CRUD Anggaran Pribadi & Keluarga | `BUDGETS`, `BUDGET_WALLETS`, `WALLETS`, `CATEGORIES`, `TRANSACTIONS` |
| `FIX-09`, `FIX-09d`, `FIX-09f` | Laporan Analitik, Donut/Line Chart & Per-Anggota | `TRANSACTIONS`, `WALLETS`, `WALLET_MEMBERS`, `CATEGORIES`, `USERS` |
| `FIX-10`, `SET-02`, `SET-03` | Pengaturan, Arsip Dompet & Logout | `USERS`, `USER_SETTINGS`, `WALLETS`, `WALLET_MEMBERS` |
| `FAMILY-00`, `FAMILY-01`, `FAMILY-01b/d/e/f`, `FAMILY-02`, `FAMILY-02b` | Shared Family Wallet, Role, Invite & QR | `WALLETS` (`join_code`), `WALLET_MEMBERS` (`status`), `USERS`, `TRANSACTIONS` |
| `SET-04`, `SET-04b`, `ML-NOTIF-01c` | Aktivasi Kode & Mode Admin / Debug Entitlements | `FEATURES`, `ACTIVATION_CODES`, `ACTIVATION_CODE_FEATURES`, `CODE_REDEMPTIONS`, `USER_FEATURE_ENTITLEMENTS` |

---

## Domain Tambahan: Aktivasi Kode & Feature Entitlements (v1.1)

Dirancang agar pengguna bisa membuka fitur masa depan (`future feature`) tanpa top-up/pembayaran cukup dengan menukarkan kode aktivasi. Untuk tahap awal, fitur pertama yang dibuka adalah **`admin_debug_mode`** (menampilkan panel simulasi/mocking notifikasi di halaman Deteksi Notifikasi `ML-NOTIF-01c`).

```mermaid
erDiagram
    USERS ||--o{ CODE_REDEMPTIONS : redeems
    USERS ||--o{ USER_FEATURE_ENTITLEMENTS : owns
    USERS ||--o{ ACTIVATION_CODES : creates

    ACTIVATION_CODES ||--o{ ACTIVATION_CODE_FEATURES : grants
    FEATURES ||--o{ ACTIVATION_CODE_FEATURES : included_in

    ACTIVATION_CODES ||--o{ CODE_REDEMPTIONS : logged_in
    ACTIVATION_CODES ||--o{ USER_FEATURE_ENTITLEMENTS : unlocked_by
    FEATURES ||--o{ USER_FEATURE_ENTITLEMENTS : entitles

    FEATURES {
        varchar(64) key PK "Contoh: admin_debug_mode, ai_insights"
        varchar(120) name "Label yang tampil di UI"
        text description "Ringkasan fungsi fitur"
        varchar(32) category "ADMIN | DEBUG | BETA | PREMIUM"
        boolean is_active "Toggle global fitur"
        timestamptz created_at
    }

    ACTIVATION_CODES {
        uuid id PK
        varchar(64) code UK "Uppercase normalized, mis. ADMIN-DEBUG-2026"
        varchar(255) description "Catatan internal kode"
        int max_redemptions "NULL = unlimited"
        int used_count "Default 0, atomic increment"
        int grant_duration_days "NULL = permanen"
        timestamptz expires_at "NULL = tidak kedaluwarsa"
        boolean is_active "Default true"
        uuid created_by FK "Nullable -> USERS.id"
        timestamptz created_at
    }

    ACTIVATION_CODE_FEATURES {
        uuid code_id PK,FK "-> ACTIVATION_CODES.id"
        varchar(64) feature_key PK,FK "-> FEATURES.key"
    }

    CODE_REDEMPTIONS {
        uuid id PK
        uuid code_id FK "-> ACTIVATION_CODES.id"
        uuid user_id FK "-> USERS.id"
        timestamptz redeemed_at
        varchar(45) client_ip "Nullable, untuk audit"
    }

    USER_FEATURE_ENTITLEMENTS {
        uuid id PK
        uuid user_id FK "-> USERS.id"
        varchar(64) feature_key FK "-> FEATURES.key"
        uuid source_code_id FK "Nullable -> ACTIVATION_CODES.id"
        timestamptz granted_at
        timestamptz expires_at "NULL = permanen"
        timestamptz revoked_at "Nullable (nonaktif manual)"
    }
```

### Aturan Bisnis & Constraint Penting
1. **Unik & Idempoten**:
   - `CODE_REDEMPTIONS`: `UNIQUE (code_id, user_id)` mencegah 1 user menukarkan kode yang sama berkali-kali.
   - `USER_FEATURE_ENTITLEMENTS`: `UNIQUE (user_id, feature_key)` memastikan runtime cek akses fitur cukup 1 lookup cepat.
2. **Transaksi Redeem (`POST /api/v1/activation-codes/redeem`)**:
   - Normalisasi input `code = strings.ToUpper(strings.TrimSpace(input))`.
   - Validasi di dalam transaksi DB: `is_active = true`, `(expires_at IS NULL OR expires_at > NOW())`, `(max_redemptions IS NULL OR used_count < max_redemptions)`, dan user belum pernah redeem kode tersebut.
   - `used_count` di-increment secara atomik, catat row di `CODE_REDEMPTIONS`, lalu `UPSERT` semua `feature_key` dari `ACTIVATION_CODE_FEATURES` ke `USER_FEATURE_ENTITLEMENTS` (dengan `revoked_at = NULL`).
3. **Revoke / Nonaktifkan (`DELETE /api/v1/me/entitlements/{featureKey}`)**:
   - Mengisi `revoked_at = NOW()` tanpa menghapus histori `CODE_REDEMPTIONS`.
   - Di Android, UI membaca daftar entitlement aktif dari `GET /me` atau `GET /me/entitlements` (disimpan lokal di Room/DataStore agar tetap konsisten saat offline).
4. **Seed Awal**:
   - `FEATURES`: `('admin_debug_mode', 'Mode Admin & Debug', 'Akses panel simulasi notifikasi & alat pengujian internal.', 'ADMIN', true)`
   - 1 kode admin dev/testing di-generate lewat seeder/CLI (jangan di-hardcode di build release).

