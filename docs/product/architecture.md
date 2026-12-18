# `monman` Architecture (Laravel Go Backend + Offline-First Android)

- **Product:** `monman`
- **Milestone:** `M4` (Implemented — Backend + Android Core App)
- **Status:** `Implemented`
- **Related Docs:** [erd.md](./erd.md) · [design-tokens.md](./design-tokens.md) · [product-brief.md](./product-brief.md)

---

## 1. System Architecture

1. **Backend (`backend/` — Official Laravel Go `go.laravel.com` + VPS PostgreSQL 16.15):**
   - Strict 3NF schema (11 core tables + `api_tokens` + `sync_idempotency_keys`), derived SQL View `v_wallet_balances`, and PostgreSQL trigger `trg_budget_wallets_rules` (`BR-01` & `BR-02`).
   - Stateless Bearer token authentication (`handlers/apitokens` + `auth.Via(apitokens.User)`).
   - Idempotent Offline Sync API: `POST /api/v1/sync/push` (per-operation savepoints + `op_id`/`client_temp_id` deduplication) and `GET /api/v1/sync/pull?since=<RFC3339>` (delta sync including Shared Family Wallet partner transactions).
2. **Android (`android/` — Native Kotlin + Jetpack Compose + Room Offline-First):**
   - `minSdk = 26`, `compileSdk = 37`, `targetSdk = 37`, `namespace = com.example.monman`.
   - **Local-First Source of Truth:** All Compose UI reads stream reactively from Room (`Flow<...>`).
   - **Zero-Data-Loss Offline Writes:** Recording cashflows, transfers, wallets, or budgets writes atomically to Room + `sync_outbox` first with `sync_status = PENDING_SYNC` and UUID `client_temp_id`.
   - **Local Derived Balance View:** `@DatabaseView("v_local_wallet_balances")` mirrors PostgreSQL `v_wallet_balances` 1:1 so offline wallet balances never drift.
   - **Automatic & Manual Sync:** `ConnectivityObserver` + `WorkManager` (`SyncWorker` with `NetworkType.CONNECTED` and exponential backoff) automatically syncs when connectivity returns; `FIX-12 Offline Sheet` and `FIX-10 Settings` provide manual sync triggers.

---

## 2. Package Layout (`android/app/src/main/java/com/example/monman/`)

```text
com.example.monman/
├── MonmanApplication.kt           # AppContainer (manual DI), auto-sync connectivity listener
├── MainActivity.kt                # Edge-to-edge MonmanRootApp + One-Hand Bottom Nav & + FAB
├── ui/
│   ├── theme/                     # Color.kt, Type.kt, Theme.kt (1:1 design-tokens.md)
│   ├── components/                # MonmanBrandPill, MonmanCard, SyncStatusPill, formatIdr
│   └── screens/                   # AuthScreens, HomeScreen, CatatScreen (1/2-hand + FIX-11/12), WalletsScreen, ReportsAndSettingsScreens
├── core/
│   ├── database/                  # Entities.kt (10 Room entities + LocalWalletBalanceView), Daos.kt, MonmanDatabase.kt (19 pre-seeded categories)
│   ├── network/                   # ApiDtos.kt, MonmanApi.kt (Retrofit), SessionStore.kt (DataStore)
│   └── sync/                      # ConnectivityObserver.kt, SyncEngine.kt, SyncWorker, SyncScheduler
└── data/
    └── MonmanRepository.kt        # Offline-first read/write coordinator
```
