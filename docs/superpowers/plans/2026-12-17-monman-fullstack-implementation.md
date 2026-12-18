# `monman` Full-Stack Implementation Plan (Laravel Go Backend → Offline-First Android → Web Port)

> **For agentic workers:** REQUIRED SUB-SKILL: Use `superpowers:executing-plans` (user chose Native execution, focusing on Backend + Android first). Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build `monman` end-to-end from the Strict 3NF ERD (`11` core tables): an official **Laravel Go (`go.laravel.com`) + VPS PostgreSQL 16.15** backend API with idempotent delta sync, a native **Kotlin + Jetpack Compose** Android app (`android/`) with **Room + WorkManager offline-first local storage & sync**, and a subsequent web port (`project/`).

**Architecture:** Strict 3NF PostgreSQL on VPS (`43.157.209.24:5432/monman`, credentials in gitignored `backend/.env`) is the server source of truth; wallet balances and budget realizations are computed via SQL views (`v_wallet_balances`) to prevent balance drift. Android operates strictly **offline-first**: all UI reads stream from local Room `Flow`s, all writes commit locally first with `sync_status = PENDING_SYNC` + UUID `client_temp_id` + `sync_outbox` queue, and `WorkManager` pushes/pulls deltas automatically when connectivity returns (or manually via `FIX-12`).

**Tech Stack:**
- **Backend (`backend/`):** Go `1.25.3`, **Official Laravel Go (`go.laravel.com`, scaffolded via `laravel new backend --go`)**, forward-only migrations, `database/sql` / Laravel Go `model` + PostgreSQL 16.15 (VPS), Bearer Token/JWT Auth, `google/uuid`, Go `testing` + `httptest`.
- **Android (`android/`):** Existing Gradle `AGP 9.5.3` + Kotlin `2.2.10` + Compose BOM `2026.02.01` (`minSdk = 26`, `compileSdk = 37`, `targetSdk = 37`, `namespace = com.example.monman`), Navigation Compose, Room (SQLite) + KSP, WorkManager, Retrofit 2 + OkHttp 4 + Kotlinx Serialization, DataStore, BiometricPrompt, ZXing QR, JUnit + Compose UI Test.
- **Web (`project/` — Deferred until Backend + Android done):** React `19`, TypeScript `5.7`, Vite `6`, Tailwind CSS `4`.

**Spec:**
- [docs/product/erd.md](../../product/erd.md) — Canonical 11-table Strict 3NF schema, constraints, indexes, and business rules (`BR-01`..`BR-05`)
- [docs/product/product-brief.md](../../product/product-brief.md) — MVP scope, NFRs (`minSdk 26`, `targetSdk 35`, Light Mode)
- [docs/product/user-flows.md](../../product/user-flows.md) & [docs/product/screen-inventory.md](../../product/screen-inventory.md) — Flows & screens (`FIX-01`..`FAMILY-02b`)
- [docs/product/design-tokens.md](../../product/design-tokens.md) — 1:1 Compose & Web design tokens
- [workpath/milestones.md](../../../workpath/milestones.md) & [workpath/mcp-toolchain.md](../../../workpath/mcp-toolchain.md) — M1–M5 gates & verification rules

---

## Global Constraints

- **Workspace Layer Separation:** Never add `monman`-specific code, copy, or tokens inside `workpath/`. Keep backend in `backend/`, Android app in `android/`, web app in `project/`, and specs in `docs/product/`.
- **Database & Secrets Hygiene:** Use VPS PostgreSQL (`43.157.209.24:5432/monman`) via gitignored `backend/.env`. Never commit live credentials to Git; keep placeholders in `backend/.env.example`.
- **Strict 3NF Schema:** Exactly 11 core domain tables (`users`, `user_settings`, `user_oauth_accounts`, `password_reset_tokens`, `wallets`, `wallet_members`, `categories`, `transactions`, `wallet_transfers`, `budgets`, `budget_wallets`) plus technical sync metadata where required (`sync_idempotency_keys` on server; `sync_outbox` on Android Room). Never add cached `wallets.balance`, `wallets.is_archived`, `wallets.owner_id`, `transactions.type`, or `budgets.scope`.
- **Money & Currency:** All monetary amounts are integer `BIGINT` (`Long` in Kotlin, `int64` in Go) in `IDR` (`> 0` for `transactions.amount` and `budgets.limit_amount`). Never use floating-point for currency.
- **Android SDK & UX Floors:** `minSdk = 26`, `compileSdk = 37`, `targetSdk = 37` (matching existing `android/app/build.gradle.kts` & installed SDK `android-37.0`), Light Mode MVP (`#FAF7F2` canvas, `#0B1D48` `ink-navy`, `#1D6BFF` `brand-blue`, `#FCD133` `brand-yellow`), minimum `48dp x 48dp` touch targets, edge-to-edge system insets.
- **Offline-First Guarantee:** Android MUST allow creating transactions, transfers, wallets, and budgets with zero network connectivity (including when PostgreSQL or the Go API is down), persist locally in Room, surface `FIX-12` / pending badge, and reconcile cleanly upon reconnect without duplicate records.
- **Evidence-Based Verification:** Never mark a build, migration, test, or emulator launch complete without running the command and inspecting exit code `0` and output.

## Review Focus

1. **Duplicate Transaction on Flaky Network Retry:** Pushing the same offline `TRANSACTIONS` payload twice with the same `client_temp_id` (e.g., timeout after server commit) must return the existing server record idempotently (`200 OK`) and never double-deduct wallet balance. *(Pinned in Task 6 & Task 9)*
2. **Wallet Balance Drift & Self-Transfer Guard:** Concurrent/offline family wallet expenses, incomes, and internal transfers must always produce identical balances in PostgreSQL `v_wallet_balances` and Android Room `v_local_wallet_balances`; self-transfer (`from_wallet_id == to_wallet_id`) must fail with `422`. *(Pinned in Task 2, Task 5, & Task 8)*
3. **Budget 3NF Business Rules (`BR-01` & `BR-02`):** Linking a wallet to two budgets sharing the same `category_id`, or mixing `PERSONAL` and `FAMILY` wallets (or >1 `FAMILY` wallet) in one budget, must be rejected atomically at DB/service layer with `422`. *(Pinned in Task 2 & Task 5)*
4. **Shared Wallet Authorization & `WALLET_MEMBERS` 3NF Check:** A user who is not an active `status = 'MEMBER'` of a wallet cannot record transactions, read history, or transfer from/to it (`403`); when an `INVITED` email registers/joins, `user_id` is populated and `invited_email` is cleared to `NULL` atomically. *(Pinned in Task 4 & Task 5)*
5. **Archived Wallet Protection & Offline Conflict (`BR-03`):** Deleting a wallet with transaction history must be blocked (`ON DELETE RESTRICT`) and redirected to archive (`archived_at = NOW()`); if an offline Android client pushes a transaction to a wallet that another family member archived on the server, `/sync/push` must return a structured `CONFLICT` status without crashing the rest of the sync batch. *(Pinned in Task 4, Task 6, & Task 9)*

---

## Subsystem Map & File Structure

```text
monman/
├── backend/                               # Subsystem 1: Goravel (Go 1.25 + PostgreSQL 17)
│   ├── app/
│   │   ├── models/                        # 11 3NF GORM models + SyncIdempotencyKey
│   │   ├── http/
│   │   │   ├── controllers/               # auth, settings, wallet, family, transaction, transfer, budget, report, sync
│   │   │   ├── middleware/                # jwt_auth.go, wallet_member_guard.go
│   │   │   └── requests/                  # Goravel FormRequest validators
│   │   └── services/                      # wallet_balance, budget_rules (BR-01/02), sync_engine, report_analytics
│   ├── database/
│   │   ├── migrations/                    # 11 tables + CHECK constraints + indexes + BR-01 trigger + v_wallet_balances
│   │   └── seeders/                       # 19 system categories (14 expense + 5 income from mockData.ts)
│   ├── routes/api.go                      # /api/v1/* routes
│   └── tests/feature/                     # Go integration tests against test Postgres DB
├── android-app/                           # Subsystem 2: Native Kotlin + Jetpack Compose + Room Offline-First
│   ├── gradle/libs.versions.toml          # Centralized Compose, Room, Hilt, Retrofit, WorkManager, Rive, Lottie versions
│   ├── app/src/main/java/com/monman/app/
│   │   ├── core/
│   │   │   ├── designsystem/              # Color.kt, Type.kt, Shape.kt, Spacing.kt, Theme.kt (1:1 design-tokens.md)
│   │   │   ├── ui/                        # MonmanCard, PrimaryButton, OneHandKeypad, BottomNav, OfflineBadge
│   │   │   ├── database/                  # MonmanDatabase.kt, entities/ (11 + SyncOutboxEntity), dao/, views/
│   │   │   ├── network/                   # MonmanApi.kt, AuthInterceptor.kt, TokenAuthenticator.kt, dto/
│   │   │   ├── sync/                      # SyncEngine.kt, SyncWorker.kt, ConnectivityObserver.kt
│   │   │   ├── security/                  # SecureTokenStore.kt, BiometricHelper.kt
│   │   │   ├── navigation/                # MonmanRoutes.kt, MonmanNavHost.kt
│   │   │   └── animation/                 # RiveMascot.kt, LottieFeedback.kt
│   │   └── feature/                       # auth, home, catat, transactions, wallets, transfer, budgets, reports, family, settings
│   └── maestro/                           # E2E YAML flows (onboarding, catat-offline-sync, family-wallet, reports)
└── project/                               # Subsystem 3: Existing React 19 + Vite Web App Port
    └── src/
        ├── api/                           # client.ts, auth.ts, wallets.ts, transactions.ts, budgets.ts, reports.ts, sync.ts
        ├── storage/                       # offlineQueue.ts (IndexedDB / localStorage fallback)
        └── state/useMonmanStore.tsx       # Refactored from in-memory mock to live API + optimistic local cache
```

---

## Phase 0 — Environment, Android SDK & MCP Readiness (Gate M1)

### Task 1: Configure Local Toolchain, PostgreSQL 17, Android SDK & MCP Connections

**Files:**
- Modify: `~/.zshrc` (user shell profile — export `ANDROID_HOME` & `PATH`)
- Create: `docs/product/m1-verification-log.md` (record observed M1 evidence)

**Interfaces:**
- Produces: Active PostgreSQL 17 databases (`monman_dev`, `monman_test`), working `adb` + `ANDROID_HOME` + API 35 platform + AVD, `maestro` CLI, `goravel` CLI, and connected Android MCP (`android-cli-plugin` + `mobile-mcp`).

- [ ] **Step 1: Export `ANDROID_HOME` and SDK tools in `~/.zshrc`**

Add to `~/.zshrc` and reload (`source ~/.zshrc`):
```bash
export ANDROID_HOME="$HOME/Library/Android/sdk"
export PATH="$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator:$PATH"
```

- [ ] **Step 2: Install missing Android SDK components (API 35 + Command-line Tools)**

In Android Studio (`2026.2`) → **Settings > Languages & Frameworks > Android SDK**:
1. **SDK Platforms:** Install **Android 15.0 ("VanillaIceCream") — API Level 35** (matches `targetSdk = 35` in `product-brief.md`).
2. **SDK Tools:** Install **Android SDK Command-line Tools (latest)**.
3. Verify: `sdkmanager --list_installed` shows `platforms;android-35`, `platform-tools`, and `build-tools;35.x` or `36.0.0`.

- [ ] **Step 3: Install Maestro CLI and Goravel Installer, and start PostgreSQL 17**

Run:
```bash
brew services start postgresql@17
createdb monman_dev
createdb monman_test
go install github.com/goravel/installer/goravel@latest
curl -Ls "https://get.maestro.mobile.dev" | bash
```
Verify:
```bash
psql -d monman_dev -c "SELECT version();"
adb version
maestro --version
goravel --version
```
Expected: All 4 commands exit `0` with version output.

- [ ] **Step 4: Connect Android MCPs & verify existing MCPs**

1. Install **Android CLI** plugin in Antigravity (`antigravity-plugins-official/plugin/android-cli-plugin`).
2. Register `mobile-mcp` (`npx -y @mobilenext/mobile-mcp@latest`) in Antigravity MCP config and/or **Android Studio > Settings > Tools > AI > MCP Servers**.
3. Point `postgres` MCP connection string to `monman_dev` (optional dev inspection).
4. Boot `Medium_Phone` AVD and run `adb devices` — Expected: `emulator-5554 device`.
5. Record all observed outputs in `docs/product/m1-verification-log.md`.

- [ ] **Step 5: Commit M1 verification log**

```bash
git add docs/product/m1-verification-log.md
git commit -m "chore(m1): record verified local toolchain, SDK, and MCP setup"
```

---

## Phase 1 — Backend API (`backend/` — Goravel + PostgreSQL 17)

### Task 2: Goravel Scaffold, PostgreSQL Driver, 11-Table 3NF Migrations, Views, Trigger & Seeder

**Files:**
- Create: `backend/` (via `goravel new backend`)
- Modify: `backend/config/app.go`, `backend/config/database.go`, `backend/config/auth.go`, `backend/.env.example`
- Create: `backend/database/migrations/20261217000001_create_users_and_auth_tables.go`
- Create: `backend/database/migrations/20261217000002_create_wallets_and_members_tables.go`
- Create: `backend/database/migrations/20261217000003_create_categories_transactions_transfers_tables.go`
- Create: `backend/database/migrations/20261217000004_create_budgets_and_views_and_triggers.go`
- Create: `backend/database/migrations/20261217000005_create_sync_idempotency_keys_table.go`
- Create: `backend/database/seeders/category_seeder.go`
- Test: `backend/tests/feature/schema_constraints_test.go`

**Interfaces:**
- Produces: PostgreSQL 17 schema matching `docs/product/erd.md` 1:1 (all 11 tables, all `CHECK` constraints, all partial unique indexes, `v_wallet_balances` view, `trg_budget_wallets_br01` trigger enforcing `BR-01` & `BR-02`, `sync_idempotency_keys` table, and 19 seeded categories).

- [ ] **Step 1: Scaffold Goravel project and install Postgres driver**

Run from repo root:
```bash
goravel new backend
cd backend
go get github.com/goravel/postgres github.com/google/uuid
go mod tidy
go run . artisan jwt:secret
```
Configure `config/database.go` default connection to `postgres` (`DB_DATABASE=monman_dev`) and register `&postgres.ServiceProvider{}` in `config/app.go`.

- [ ] **Step 2: Write failing schema constraint & view integration test**

Create `backend/tests/feature/schema_constraints_test.go` asserting against `monman_test`:
- `TestWalletMembers3NFCheckConstraint`: inserting row with both `user_id` AND `invited_email` fails with Postgres CHECK violation; inserting `status='MEMBER'` with `user_id=NULL` fails.
- `TestTransactionEntryTypeCheckConstraint`: `CASHFLOW` with `wallet_id=NULL` fails; `TRANSFER` with `wallet_id!=NULL` fails; `amount <= 0` fails.
- `TestWalletTransferSelfTransferConstraint`: `from_wallet_id == to_wallet_id` fails.
- `TestBudgetBR01AndBR02Trigger`: inserting two `budget_wallets` rows for the same `(wallet_id, category_id)` raises exception; mixing `PERSONAL` + `FAMILY` wallets in one budget raises exception.
- `TestWalletBalanceViewCalculation`: `v_wallet_balances` returns exact `initial_balance + income - expense + transfer_in - transfer_out`.
- `TestCategorySeederIdempotent`: running `CategorySeeder` twice leaves exactly `19` categories (`14` `EXPENSE` + `5` `INCOME` matching `project/src/data/mockData.ts`).

- [ ] **Step 3: Run schema test to verify it fails before migrations**

Run: `cd backend && go test ./tests/feature -run Test -v`
Expected: FAIL (relations do not exist).

- [ ] **Step 4: Author the 5 migrations and `CategorySeeder`**

Implement migrations using exact column names, types (`UUID`, `BIGINT`, `TIMESTAMPTZ`), foreign keys (`ON DELETE RESTRICT` on `transactions.wallet_id`, `wallet_transfers.from_wallet_id/to_wallet_id`), partial unique indexes (`uq_wm_wallet_user`, `uq_wm_wallet_invited_email`, `uq_wm_one_owner_per_wallet`, `uq_wm_default_wallet_per_user`), `CHECK` constraints, `v_wallet_balances` SQL View, and PostgreSQL trigger function `fn_enforce_budget_wallet_rules()` (`BR-01` + `BR-02`) from `docs/product/erd.md`.
Implement `CategorySeeder` with all 19 slugs (`makan`, `groceries`, `kopi`, `transport`, `tagihan`, `snack`, `sewa`, `kesehatan`, `pendidikan`, `purchase`, `amenities`, `hiburan`, `donasi`, `lainnya_out`, `gaji`, `bonus`, `investasi`, `hadiah`, `lainnya_in`) and `parent_id = 'makan'` for `kopi` & `snack`.

- [ ] **Step 5: Run migrations, seeder, and schema tests**

Run:
```bash
cd backend
go run . artisan migrate
go run . artisan db:seed --seeder=CategorySeeder
go test ./tests/feature -run "TestWalletMembers|TestTransactionEntryType|TestWalletTransfer|TestBudgetBR01|TestWalletBalanceView|TestCategorySeeder" -v
```
Expected: All 6 tests PASS.

- [ ] **Step 6: Commit**

```bash
git add backend/
git commit -m "feat(backend): scaffold Goravel with 11-table 3NF Postgres migrations, views, and category seeder"
```

---

### Task 3: Identity, JWT Auth, Google OAuth, Password Reset & User Settings API

**Files:**
- Create: `backend/app/models/user.go`, `user_setting.go`, `user_oauth_account.go`, `password_reset_token.go`
- Create: `backend/app/http/controllers/auth_controller.go`, `user_settings_controller.go`
- Create: `backend/app/http/middleware/jwt_auth.go`
- Create: `backend/app/http/requests/auth_requests.go`, `settings_requests.go`
- Modify: `backend/routes/api.go`
- Test: `backend/tests/feature/auth_and_settings_test.go`

**Interfaces:**
- Consumes: Task 2 tables (`users`, `user_settings`, `user_oauth_accounts`, `password_reset_tokens`, `wallets`, `wallet_members`).
- Produces:
  - `POST /api/v1/auth/register` → creates `USER` + default `USER_SETTINGS` + default personal `WALLET` (`Tunai`) + `OWNER` membership, returns `{ access_token, refresh_token, user, settings }` (`201`)
  - `POST /api/v1/auth/login` → verifies bcrypt/argon2 hash, returns JWT pair (`200`)
  - `POST /api/v1/auth/google` → verifies Google ID token, upserts `USER_OAUTH_ACCOUNTS` (`200`)
  - `POST /api/v1/auth/refresh` & `POST /api/v1/auth/logout`
  - `POST /api/v1/auth/forgot-password` (15-min TTL token, 45-sec resend cooldown) & `POST /api/v1/auth/reset-password`
  - `GET /api/v1/me`, `PATCH /api/v1/me` (profile & PIN hash), `GET /api/v1/me/settings`, `PATCH /api/v1/me/settings`

- [ ] **Step 1: Write failing feature tests for Auth & Settings**

In `backend/tests/feature/auth_and_settings_test.go`:
- `TestRegisterCreatesUserSettingsAndDefaultWallet` (also checks case-insensitive duplicate email returns `409`).
- `TestLoginAndAuthenticatedMeEndpoint` (invalid password returns `401`; valid JWT returns `200`).
- `TestForgotAndResetPasswordTTLAndCooldown` (request within 45s returns `429`; expired >15m token returns `400`; valid token resets password and marks `used_at`).
- `TestUpdateUserSettings` (`hand_preference = LEFT`, `preferred_keypad_mode = TWO_HAND`, `biometric_enabled = true` persisted and returned).

- [ ] **Step 2: Run test to verify failure**

Run: `cd backend && go test ./tests/feature -run "TestRegister|TestLogin|TestForgot|TestUpdateUserSettings" -v`
Expected: FAIL (404 / routes not registered).

- [ ] **Step 3: Implement models, JWT middleware, Auth & Settings controllers, and routes**

Ensure `Register` runs inside a single DB transaction creating `users`, `user_settings`, default `wallets`, and `wallet_members (role='OWNER', status='MEMBER', is_default=true)` and also links any pending `wallet_members` rows matching `lower(invited_email) = lower(user.email)` cleanly if desired (keeping `status='INVITED'` until accepted on `FAMILY-02`, clearing `invited_email` when `user_id` is linked).

- [ ] **Step 4: Run tests to verify pass**

Run: `cd backend && go test ./tests/feature -run "TestRegister|TestLogin|TestForgot|TestUpdateUserSettings" -v`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add backend/
git commit -m "feat(backend): implement JWT auth, password reset, and user settings API"
```

---

### Task 4: Wallets, Family Membership, Invite/QR Join & Archive API (`BR-03`, `BR-04`)

**Files:**
- Create: `backend/app/models/wallet.go`, `wallet_member.go`
- Create: `backend/app/services/wallet_service.go`, `family_service.go`
- Create: `backend/app/http/middleware/wallet_member_guard.go`
- Create: `backend/app/http/controllers/wallet_controller.go`, `family_controller.go`
- Modify: `backend/routes/api.go`
- Test: `backend/tests/feature/wallets_and_family_test.go`

**Interfaces:**
- Consumes: Task 3 JWT auth middleware & user context; Task 2 `v_wallet_balances` view.
- Produces:
  - `GET /api/v1/wallets` (query `archived=false|true`, returns computed `current_balance` from `v_wallet_balances` + member list + `is_default` + `include_in_home_balance`)
  - `POST /api/v1/wallets` (auto-generates unique `join_code` like `FAM-XXXX` when `type=FAMILY`, sets `OWNER` in `wallet_members`)
  - `GET /api/v1/wallets/{id}`, `PATCH /api/v1/wallets/{id}`
  - `PATCH /api/v1/wallets/{id}/preferences` (`is_default` atomically unsets previous default per `BR-04`; `include_in_home_balance`)
  - `POST /api/v1/wallets/{id}/archive` & `POST /api/v1/wallets/{id}/restore` (`BR-03`)
  - `DELETE /api/v1/wallets/{id}` (hard delete allowed ONLY when 0 transactions & 0 transfers; otherwise `409 Conflict` directing client to archive)
  - `GET /api/v1/wallets/{id}/members`, `POST /api/v1/wallets/{id}/invitations` (email invite), `POST /api/v1/wallets/join-by-code` (QR `FAM-XXXX`), `POST /api/v1/invitations/{memberId}/accept`, `PATCH /api/v1/wallets/{id}/members/{memberId}/role`, `DELETE /api/v1/wallets/{id}/members/{memberId}`

- [ ] **Step 1: Write failing feature tests covering Wallets, Family & Review Focus #4/#5**

In `backend/tests/feature/wallets_and_family_test.go`:
- `TestCreatePersonalAndFamilyWalletGeneratesJoinCode`
- `TestSetDefaultWalletEnforcesSingleDefaultPerUser` (`BR-04`)
- `TestInviteNonRegisteredEmailThenJoinClearsInvitedEmail` *(Review Focus #4)*
- `TestNonMemberCannotAccessWalletReturns403` *(Review Focus #4)*
- `TestDeleteWalletWithHistoryBlockedAndArchiveWorks` *(Review Focus #5 / `BR-03`)*

- [ ] **Step 2: Run test to verify failure**

Run: `cd backend && go test ./tests/feature -run "TestCreatePersonal|TestSetDefault|TestInviteNonRegistered|TestNonMember|TestDeleteWallet" -v`
Expected: FAIL.

- [ ] **Step 3: Implement `WalletMemberGuard`, `WalletService`, `FamilyService`, and controllers**

Enforce role checks (`OWNER` / `CO_OWNER` for invite/archive/role changes; `OWNER` cannot be removed without transfer). Always query `v_wallet_balances` when returning wallet payloads.

- [ ] **Step 4: Run tests to verify pass**

Run: `cd backend && go test ./tests/feature -run "TestCreatePersonal|TestSetDefault|TestInviteNonRegistered|TestNonMember|TestDeleteWallet" -v`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add backend/
git commit -m "feat(backend): add wallets, archive rules, and shared family membership/QR API"
```

---

### Task 5: Ledger Cashflow Transactions, Internal Transfers & Budgets API (`BR-01`, `BR-02`, `BR-05`)

**Files:**
- Create: `backend/app/models/category.go`, `transaction.go`, `wallet_transfer.go`, `budget.go`, `budget_wallet.go`
- Create: `backend/app/services/transaction_service.go`, `transfer_service.go`, `budget_service.go`
- Create: `backend/app/http/controllers/category_controller.go`, `transaction_controller.go`, `transfer_controller.go`, `budget_controller.go`
- Modify: `backend/routes/api.go`
- Test: `backend/tests/feature/ledger_and_budgets_test.go`

**Interfaces:**
- Consumes: Task 4 `WalletMemberGuard` & wallet balances.
- Produces:
  - `GET /api/v1/categories`
  - `GET /api/v1/transactions` (filters: `wallet_id`, `category_id`, `entry_type`, `period=week|month|year`, `from`, `to`, `q`, `recorded_by_user_id`, cursor/page pagination)
  - `POST /api/v1/transactions` (idempotent on `client_temp_id`, rejects archived wallet with `409`, verifies active `WALLET_MEMBERS`)
  - `GET /api/v1/transactions/{id}`, `PATCH /api/v1/transactions/{id}`, `DELETE /api/v1/transactions/{id}`
  - `POST /api/v1/transfers` (atomic DB tx: inserts `TRANSACTIONS (entry_type='TRANSFER')` + `WALLET_TRANSFERS (reference_code='TRF-YYYYMMDD-NNN')`, validates user is member of both wallets and `from_wallet_id != to_wallet_id`)
  - `GET /api/v1/budgets` (returns computed `spent` & `remaining` for current month via `BR-05`), `POST /api/v1/budgets`, `PATCH /api/v1/budgets/{id}`, `DELETE /api/v1/budgets/{id}`

- [ ] **Step 1: Write failing tests covering Ledger, Transfers & Budgets (Review Focus #2, #3, #4)**

In `backend/tests/feature/ledger_and_budgets_test.go`:
- `TestCashflowAndTransferUpdateComputedBalancesAccurately` *(Review Focus #2)*
- `TestTransferSameWalletReturns422AndUnauthorizedWalletReturns403` *(Review Focus #2 & #4)*
- `TestBudgetRejectsDuplicateWalletCategoryAndMixedScope` *(Review Focus #3 / `BR-01` & `BR-02`)*
- `TestBudgetSpentComputesFromMonthlyCashflowExpenses` *(BR-05)*

- [ ] **Step 2: Run test to verify failure**

Run: `cd backend && go test ./tests/feature -run "TestCashflowAndTransfer|TestTransferSameWallet|TestBudgetRejects|TestBudgetSpent" -v`
Expected: FAIL.

- [ ] **Step 3: Implement Category, Transaction, Transfer & Budget services and controllers**

Keep transfer creation strictly transactional (`facades.Orm().Transaction(...)`). Generate `reference_code` deterministically (`TRF-YYYYMMDD-XXXXXX`).

- [ ] **Step 4: Run tests to verify pass**

Run: `cd backend && go test ./tests/feature -run "TestCashflowAndTransfer|TestTransferSameWallet|TestBudgetRejects|TestBudgetSpent" -v`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add backend/
git commit -m "feat(backend): implement transactions, atomic transfers, and 3NF budgets API"
```

---

### Task 6: Analytics Reports & Offline-First Delta Sync Engine API

**Files:**
- Create: `backend/app/models/sync_idempotency_key.go`
- Create: `backend/app/services/report_service.go`, `sync_service.go`
- Create: `backend/app/http/controllers/report_controller.go`, `sync_controller.go`
- Modify: `backend/routes/api.go`
- Test: `backend/tests/feature/sync_and_reports_test.go`

**Interfaces:**
- Consumes: Tasks 3–5 services and `v_wallet_balances`.
- Produces:
  - `GET /api/v1/reports/summary?period=week|month|year&wallet_id=<optional>` → `{ total_income, total_expense, net_cashflow, category_breakdown[], daily_trend[], peak_spending_day, per_member_breakdown[], auto_insight_text }` (powers `FIX-09`, `FIX-09d`, `FIX-09f`)
  - `POST /api/v1/sync/push` → accepts `{ device_id, operations: [{ op_id, client_temp_id, entity, action, payload, client_updated_at }] }`, returns `{ server_time, results: [{ op_id, status: "SYNCED"|"CONFLICT"|"REJECTED", server_id, reason? }] }`
  - `GET /api/v1/sync/pull?since=<RFC3339>` → returns `{ server_time, user_settings, categories, wallets, wallet_members, transactions, wallet_transfers, budgets, budget_wallets }` updated since cursor for all wallets the user is an active `MEMBER` of.

- [ ] **Step 1: Write failing tests covering Offline Sync Idempotency, Conflicts & Reports (Review Focus #1 & #5)**

In `backend/tests/feature/sync_and_reports_test.go`:
- `TestSyncPushIdempotentOnDuplicateClientTempId` *(Review Focus #1)*: pushing the same offline `CREATE` transaction twice returns `SYNCED` with the exact same `server_id` and creates only 1 row in `transactions`.
- `TestSyncPushReturnsConflictForArchivedWalletWithoutFailingBatch` *(Review Focus #5)*: batch of 2 operations (1 valid wallet, 1 archived wallet) returns `SYNCED` for item 1 and `CONFLICT` for item 2.
- `TestSyncPullReturnsPartnerFamilyWalletTransactionsSinceCursor`: User B creates a transaction in shared wallet → User A calls `/sync/pull?since=...` and receives User B's transaction with attribution.
- `TestReportsSummaryComputesDonutLinePeakAndInsight`: returns accurate category percentages, peak date, and per-member totals.

- [ ] **Step 2: Run test to verify failure**

Run: `cd backend && go test ./tests/feature -run "TestSyncPush|TestSyncPull|TestReportsSummary" -v`
Expected: FAIL.

- [ ] **Step 3: Implement `SyncService`, `ReportService`, and controllers**

In `SyncService.Push`, process each operation in its own savepoint/transaction so one `CONFLICT`/`REJECTED` item never rolls back valid sibling operations. Record processed `op_id`/`client_temp_id` in `sync_idempotency_keys`.

- [ ] **Step 4: Run full backend test suite**

Run: `cd backend && go test ./... -v`
Expected: All backend tests PASS with exit code `0`.

- [ ] **Step 5: Commit**

```bash
git add backend/
git commit -m "feat(backend): add idempotent offline sync push/pull engine and analytics report API"
```

---

## Phase 2 — Native Android App (`android-app/` — Kotlin + Jetpack Compose + Room Offline-First)

### Task 7: Android Compose Project Scaffold, Hilt DI & 1:1 Design System (`M3` Gate)

**Files:**
- Create: `android-app/settings.gradle.kts`, `build.gradle.kts`, `gradle/libs.versions.toml`, `app/build.gradle.kts`
- Create: `android-app/app/src/main/java/com/monman/app/MonmanApplication.kt`, `MainActivity.kt`
- Create: `android-app/app/src/main/java/com/monman/app/core/designsystem/Color.kt`, `Type.kt`, `Shape.kt`, `Spacing.kt`, `Theme.kt`
- Create: `android-app/app/src/main/java/com/monman/app/core/ui/MonmanBrandPill.kt`, `MonmanCard.kt`, `MonmanButton.kt`, `StatusPill.kt`
- Create: `android-app/app/src/main/res/font/inter_*.ttf`, `fredoka_bold.ttf` (SIL OFL — logged in `docs/product/asset-manifest.md`)
- Test: `android-app/app/src/test/java/com/monman/app/core/designsystem/DesignTokenParityTest.kt`

**Interfaces:**
- Produces: Compiling Kotlin + Compose project (`minSdk = 26`, `targetSdk = 35`), `MonmanTheme`, `MonmanColors`, `MonmanTypography`, `MonmanSpacing`, and base components matching `docs/product/design-tokens.md` 1:1.

- [ ] **Step 1: Initialize Gradle Kotlin DSL project & `libs.versions.toml`**

Configure AGP, Kotlin, KSP, Hilt, Compose BOM, Navigation Compose, Room, WorkManager, Retrofit, OkHttp, Kotlinx Serialization, DataStore, Rive Android, Lottie Compose, and Compose UI Test. Set `minSdk = 26`, `targetSdk = 35`, `compileSdk = 35`.

- [ ] **Step 2: Write unit test asserting exact hex parity with `design-tokens.md`**

In `DesignTokenParityTest.kt`, assert `BrandBlue == Color(0xFF1D6BFF)`, `InkNavy == Color(0xFF0B1D48)`, `BrandYellow == Color(0xFFFCD133)`, `SurfaceWarm == Color(0xFFFAF7F2)`, `SemanticSuccess == Color(0xFF10B981)`, `SemanticError == Color(0xFFEF4444)`, and spacing grid `4dp/8dp/12dp/16dp/20dp/24dp`.

- [ ] **Step 3: Implement `core/designsystem/*` and base `core/ui/*` components**

Enforce `48dp` minimum touch targets on buttons/chips and `1dp` `#E2E8F0` card borders on `#FFFFFF` over `#FAF7F2` canvas. Enable edge-to-edge light system bars in `MainActivity`.

- [ ] **Step 4: Build APK, run unit test & verify launch on emulator**

Run:
```bash
cd android-app
./gradlew testDebugUnitTest assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n com.monman.app/.MainActivity
adb exec-out screencap -p > /tmp/m3-design-system.png
```
Expected: Tests & build exit `0`, app renders with zero Logcat crash traces.

- [ ] **Step 5: Commit**

```bash
git add android-app/ docs/product/asset-manifest.md
git commit -m "feat(android): scaffold Compose app with Hilt and 1:1 design system tokens"
```

---

### Task 8: Offline-First Local Database (Room 11 Entities + Outbox + Local Balance View)

**Files:**
- Create: `android-app/app/src/main/java/com/monman/app/core/database/MonmanDatabase.kt`
- Create: `android-app/app/src/main/java/com/monman/app/core/database/entity/` (11 ERD entities + `SyncOutboxEntity.kt`)
- Create: `android-app/app/src/main/java/com/monman/app/core/database/view/LocalWalletBalanceView.kt`
- Create: `android-app/app/src/main/java/com/monman/app/core/database/dao/WalletDao.kt`, `TransactionDao.kt`, `BudgetDao.kt`, `SyncOutboxDao.kt`, `UserDao.kt`
- Create: `android-app/app/src/main/java/com/monman/app/core/security/SecureTokenStore.kt`
- Test: `android-app/app/src/androidTest/java/com/monman/app/core/database/MonmanDatabaseTest.kt`

**Interfaces:**
- Consumes: Task 7 Hilt module.
- Produces: `MonmanDatabase` (Room SQLite with `@DatabaseView` `v_local_wallet_balances` mirroring server `v_wallet_balances`), `SyncOutboxDao` (`enqueue`, `getPendingBatch`, `markSynced`, `markFailed`, `observePendingCount`), and offline-safe DAOs exposing `Flow<...>` streams.

- [ ] **Step 1: Write instrumented Room DB test (Review Focus #2)**

In `MonmanDatabaseTest.kt` (using `Room.inMemoryDatabaseBuilder`):
- `localWalletBalanceViewMatchesServerFormula`: seeds wallet (`initialBalance = 1_000_000`), income (`+500_000`), expense (`-150_000`), outgoing transfer (`-200_000`), incoming transfer (`+50_000`) → asserts computed balance equals `1_200_000`.
- `offlineTransactionWritesToLedgerAndOutboxAtomically`: asserts both `transactions` (`sync_status = "PENDING_SYNC"`, non-null `client_temp_id`) and `sync_outbox` row exist in one `@Transaction`.
- `systemCategoriesSeededLocallyOnFirstCreate`: asserts all 19 categories exist offline even before first API call.

- [ ] **Step 2: Implement Room entities, `@DatabaseView`, DAOs, and `DatabaseModule`**

Mirror the 11 ERD tables faithfully. Add Room `Callback.onCreate` pre-populating the 19 system categories so a newly opened offline device can immediately record transactions.

- [ ] **Step 3: Run instrumented Room tests on emulator**

Run: `cd android-app && ./gradlew connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.monman.app.core.database.MonmanDatabaseTest`
Expected: All 3 tests PASS.

- [ ] **Step 4: Commit**

```bash
git add android-app/
git commit -m "feat(android): add Room 3NF offline-first database, outbox queue, and local balance view"
```

---

### Task 9: Network Layer & Offline-First Background Sync Engine (Retrofit + WorkManager)

**Files:**
- Create: `android-app/app/src/main/java/com/monman/app/core/network/MonmanApi.kt`, `AuthInterceptor.kt`, `TokenAuthenticator.kt`, `dto/SyncDtos.kt`
- Create: `android-app/app/src/main/java/com/monman/app/core/sync/ConnectivityObserver.kt`, `SyncEngine.kt`, `SyncWorker.kt`, `SyncScheduler.kt`
- Create: `android-app/app/src/main/java/com/monman/app/data/repository/OfflineFirstTransactionRepository.kt`, `OfflineFirstWalletRepository.kt`, `OfflineFirstBudgetRepository.kt`
- Test: `android-app/app/src/test/java/com/monman/app/core/sync/SyncEngineTest.kt`

**Interfaces:**
- Consumes: Task 6 `/api/v1/sync/push` & `/api/v1/sync/pull` contracts; Task 8 Room DAOs & `SecureTokenStore`.
- Produces:
  - `SyncEngine.syncNow(): SyncResult` (pushes `sync_outbox` batch → updates local `sync_status` & reconciles server IDs → pulls delta since `lastSyncCursor` → upserts into Room)
  - `SyncScheduler.enqueueImmediateSync()` & `SyncScheduler.schedulePeriodicSync()` (WorkManager `NetworkType.CONNECTED` + exponential backoff)
  - `OfflineFirst*Repository` (local Room write returns immediately with `SavedOffline` / `Synced` result; never blocks UI on network failure).

- [ ] **Step 1: Write unit tests for `SyncEngine` offline fallback, retry idempotency & conflict handling (Review Focus #1 & #5)**

In `SyncEngineTest.kt` (using MockWebServer / fake API + fake DAOs):
- `whenApiUnreachable_recordsRemainPendingSyncAndRetryCountIncrements` (no crash, returns `SyncResult.Offline`).
- `whenPushReturnsSynced_marksTransactionSyncedAndClearsOutbox` (same `client_temp_id` never duplicated).
- `whenPushReturnsConflictForArchivedWallet_marksItemFailedAndContinuesRemainingBatch` *(Review Focus #5)*.
- `whenPullReturnsPartnerTransactions_upsertsIntoLocalRoomAndAdvancesCursor`.

- [ ] **Step 2: Run unit test to verify failure**

Run: `cd android-app && ./gradlew testDebugUnitTest --tests "com.monman.app.core.sync.SyncEngineTest"`
Expected: FAIL.

- [ ] **Step 3: Implement Retrofit API, `SyncEngine`, `SyncWorker` (`@HiltWorker`), and Offline-First Repositories**

Configure `WorkManager` with `HiltWorkerFactory` in `MonmanApplication`. Observe `ConnectivityObserver` so transitioning `Offline → Online` automatically calls `SyncScheduler.enqueueImmediateSync()`.

- [ ] **Step 4: Run unit tests to verify pass**

Run: `cd android-app && ./gradlew testDebugUnitTest --tests "com.monman.app.core.sync.SyncEngineTest"`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add android-app/
git commit -m "feat(android): implement offline-first SyncEngine, WorkManager auto-sync, and repositories"
```

---

### Task 10: Core Vertical Slice + Rive & Lottie Animation Proof (`M4` Gate)

**Files:**
- Create: `android-app/app/src/main/java/com/monman/app/core/navigation/MonmanRoutes.kt`, `MonmanNavHost.kt`
- Create: `android-app/app/src/main/java/com/monman/app/core/animation/RiveMascot.kt`, `LottieFeedback.kt`
- Create: `android-app/app/src/main/java/com/monman/app/feature/auth/` (`SplashScreen`, `LoginScreen`, `RegisterScreen`, `AuthViewModel`)
- Create: `android-app/app/src/main/java/com/monman/app/feature/home/` (`HomeScreen` `FIX-02`, `HomeBalanceSheet` `HOME-01b`, `HomeViewModel`)
- Create: `android-app/app/src/main/java/com/monman/app/feature/catat/` (`CatatFlowScreen` `CATAT-01a/b`, `CATAT-02`, `CATAT-03`, `SuccessSheet` `FIX-11`, `OfflineSyncSheet` `FIX-12`, `CatatViewModel`)
- Modify: `docs/product/architecture.md`, `docs/product/animation-spec.md`, `docs/product/asset-manifest.md`
- Test: `android-app/app/src/androidTest/java/com/monman/app/feature/catat/CatatOfflineFlowUiTest.kt`

**Interfaces:**
- Consumes: Tasks 7–9 Theme, Repositories, `SyncEngine`.
- Produces: Working end-to-end vertical slice (`FIX-01` → `AUTH-01/02` → `FIX-02 Home` → `+ Catat 3-Step One-Hand/Two-Hand` → `FIX-11 Success` when online / `FIX-12 Offline Sheet` when backend unreachable) + verified Rive `.riv` state machine & Lottie feedback asset.

- [ ] **Step 1: Write Compose UI Test for 3-Step One-Hand Catat & Offline Sheet**

In `CatatOfflineFlowUiTest.kt`:
- Enter `25000` on One-Hand keypad (`CATAT-01a`), toggle Two-Hand (`CATAT-01b`) and back, select `Kopi` (`CATAT-02`), select default wallet (`CATAT-03`), tap `Simpan Transaksi` while simulated offline → assert `FIX-12` ("Tersimpan di Perangkat / Menunggu Sinkronisasi") appears and Home balance immediately reflects `-Rp 25.000` with pending sync badge.

- [ ] **Step 2: Implement Auth, Home (`FIX-02`), 3-Step Catat (`CATAT-01..03`), `FIX-11`/`FIX-12`, and Rive/Lottie wrappers**

Respect `USER_SETTINGS.hand_preference` (`LEFT` / `RIGHT`) and `preferred_keypad_mode` (`ONE_HAND` / `TWO_HAND`). Verify `rive-android` and `lottie-compose` render cleanly with zero Logcat warnings on API 35/37 emulator.

- [ ] **Step 3: Run Compose UI test & capture emulator proof**

Run:
```bash
cd android-app
./gradlew assembleDebug connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.monman.app.feature.catat.CatatOfflineFlowUiTest
```
Expected: PASS; record screenshots for M4 gate.

- [ ] **Step 4: Commit**

```bash
git add android-app/ docs/product/
git commit -m "feat(android): implement M4 vertical slice (Auth, Home, 3-step Catat, Offline Sync, Rive/Lottie)"
```

---

### Task 11: Complete Remaining MVP Screens (Wallets, Transfers, Budgets, Reports, Family & Settings)

**Files:**
- Create: `android-app/app/src/main/java/com/monman/app/feature/transactions/` (`TX-01`, `TX-02`, `TX-03` edit/delete/receipt)
- Create: `android-app/app/src/main/java/com/monman/app/feature/wallets/` (`DOMPET-V2`/`FIX-03`, `WALLET-02` period filters, `WALLET-03` create, `WALLET-04` settings & archive, `FIX-04` empty state)
- Create: `android-app/app/src/main/java/com/monman/app/feature/transfer/` (`TRANSFER-01`, `TRANSFER-03` receipt)
- Create: `android-app/app/src/main/java/com/monman/app/feature/budgets/` (`ANGGARAN-01`, `ANGGARAN-02`, `ANGGARAN-03`, `ANGGARAN-03b`)
- Create: `android-app/app/src/main/java/com/monman/app/feature/reports/` (`FIX-09` Donut Chart, Line Chart, Peak Day, Auto-Insight, Per-Member breakdown)
- Create: `android-app/app/src/main/java/com/monman/app/feature/family/` (`FAMILY-00`, `FAMILY-01`, `FAMILY-01b` QR generate/scan, `FAMILY-02`, `FAMILY-02b`)
- Create: `android-app/app/src/main/java/com/monman/app/feature/settings/` (`FIX-10`, `SET-02` archived wallets, PIN/Biometric, manual "Sinkronkan Sekarang" + pending count)
- Test: `android-app/app/src/androidTest/java/com/monman/app/feature/MvpScreensSmokeUiTest.kt`

**Interfaces:**
- Consumes: Tasks 7–10 Navigation, Repositories, `SyncEngine`, and Backend APIs.
- Produces: All 31 screens + bottom sheets listed in `docs/product/erd.md` §6 and `docs/product/screen-inventory.md`, with offline-first Room backing and live Goravel sync.

- [ ] **Step 1: Implement Wallets, Transactions History/Edit, and Internal Transfers**

Wire `WALLET-02` period chips (`Minggu Ini`, `Bulan Ini`, `Tahun Ini`), member attribution badges, and archive/restore (`SET-02`).

- [ ] **Step 2: Implement Budgets (`ANGGARAN-01..03b`) and Reports Analytics (`FIX-09`)**

Enforce client-side hints for `BR-01` & `BR-02` before submit. Compute Reports locally from Room when offline, enriched with server data when synced.

- [ ] **Step 3: Implement Shared Family Wallet (`FAMILY-00..02b` + QR) and Settings (`FIX-10`)**

Use ZXing for QR display (`FAM-XXXX`) and CameraX + ML Kit for QR scanning. Add manual Sync status indicator and Biometric/PIN lock toggle.

- [ ] **Step 4: Run unit + Compose UI tests**

Run: `cd android-app && ./gradlew testDebugUnitTest connectedDebugAndroidTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add android-app/
git commit -m "feat(android): complete all MVP screens for wallets, transfers, budgets, reports, family, and settings"
```

---

### Task 12: Maestro E2E Flows, Real Offline-Reconnect Test & M5 Visual QA

**Files:**
- Create: `android-app/maestro/01-auth-and-home.yaml`
- Create: `android-app/maestro/02-catat-offline-and-sync.yaml`
- Create: `android-app/maestro/03-wallet-transfer-budget.yaml`
- Create: `android-app/maestro/04-family-and-reports.yaml`
- Modify: `docs/product/qa-checklist.md`

**Interfaces:**
- Consumes: Running Goravel backend (`http://10.0.2.2:8080` from Android Emulator) + installed debug APK.
- Produces: Signed-off M5 QA report with passing Maestro E2E results and Penpot/Design vs. Emulator visual parity evidence.

- [ ] **Step 1: Write Maestro E2E flows including true offline→online sync verification**

In `02-catat-offline-and-sync.yaml` + test script:
1. Disable emulator network (`adb shell svc wifi disable && adb shell svc data disable`), record a transaction via `CATAT-01..03`, assert `FIX-12` Offline Sheet appears and balance updates locally.
2. Re-enable network (`adb shell svc wifi enable && adb shell svc data enable`), wait for WorkManager sync, verify via `psql -d monman_dev` (or `GET /api/v1/transactions`) that the exact transaction landed in PostgreSQL with matching `client_temp_id` and zero duplicates.

- [ ] **Step 2: Execute full M5 verification suite**

Run:
```bash
cd android-app
./gradlew assembleDebug testDebugUnitTest connectedDebugAndroidTest
maestro test maestro/
```
Expected: All unit, instrumented, and Maestro flows exit `0`.

- [ ] **Step 3: Capture side-by-side visual QA screenshots & update `docs/product/qa-checklist.md`**

Use `mobile-mcp` / `adb exec-out screencap` to compare key screens against `Character Sheets.pen` / Penpot and log any deliberate deviations.

- [ ] **Step 4: Commit**

```bash
git add android-app/maestro/ docs/product/qa-checklist.md
git commit -m "test(android): add Maestro E2E suite, offline-sync verification, and M5 QA sign-off"
```

---

## Phase 3 — Web Port (`project/` — React 19 + Vite Connected to Live Goravel API)

### Task 13: Web API Client, JWT Session & Browser Offline Queue (`project/`)

**Files:**
- Create: `project/src/api/client.ts` (Fetch wrapper, Bearer JWT + auto-refresh, `VITE_API_BASE_URL`)
- Create: `project/src/api/monmanApi.ts` (typed endpoints for Auth, Settings, Wallets, Family, Transactions, Transfers, Budgets, Reports, Sync)
- Create: `project/src/storage/offlineQueue.ts` (IndexedDB / localStorage cache + pending outbox queue mirroring Android `client_temp_id` idempotency)
- Create: `project/.env.example` (`VITE_API_BASE_URL=http://localhost:8080/api/v1`)
- Modify: `backend/config/cors.go` (allow Vite dev origin `http://localhost:5173` and production web domain)
- Test: `project/src/api/__tests__/offlineQueue.test.ts` (add `vitest` devDependency)

**Interfaces:**
- Consumes: Phase 1 Goravel `/api/v1/*` APIs.
- Produces: Typed `monmanApi` client and `offlineQueue` that automatically buffers writes when `navigator.onLine === false` or API returns network error, and flushes via `POST /api/v1/sync/push` on `window` `online` event.

- [ ] **Step 1: Add Vitest & write failing tests for `offlineQueue` and API error handling**

Test: queuing a transaction offline stores it with UUID `client_temp_id`; flushing on reconnect calls `/api/v1/sync/push` and clears synced items; duplicate flush is idempotent.

- [ ] **Step 2: Configure Goravel CORS and implement `client.ts`, `monmanApi.ts`, and `offlineQueue.ts`**

Ensure snake_case (Go JSON) ↔ camelCase (TypeScript `monman.ts`) mappers are centralized in `monmanApi.ts` so UI screens stay clean.

- [ ] **Step 3: Run unit tests & TypeScript build**

Run: `cd project && npm test && npm run build`
Expected: PASS and `vite build` exits `0`.

- [ ] **Step 4: Commit**

```bash
git add project/ backend/config/cors.go
git commit -m "feat(web): add typed Goravel API client and browser offline sync queue"
```

---

### Task 14: Wire `useMonmanStore.tsx` to Live Backend, Responsive Web Layout & Production Verification

**Files:**
- Modify: `project/src/state/useMonmanStore.tsx` (replace `INITIAL_*` mockData mutations with `monmanApi` + `offlineQueue` + periodic/focus sync pull)
- Modify: `project/src/App.tsx` (responsive desktop/mobile web shell + PWA manifest optional + online/offline banner synced with real `navigator.onLine` + API health)
- Modify: `project/nginx.conf`, `project/docker-compose.yml` (add reverse-proxy `/api/` → Goravel backend service)
- Test: Browser E2E verification via `chrome-devtools-mcp`

**Interfaces:**
- Consumes: Task 13 `monmanApi` & `offlineQueue`, Phase 1 running Goravel API.
- Produces: Production-ready Web app sharing the exact same PostgreSQL database and user accounts as the Android app (transactions logged on Android appear on Web and vice-versa).

- [ ] **Step 1: Refactor `useMonmanStore.tsx` to hydrate from `/api/v1/sync/pull` + live mutations**

Keep optimistic UI updates so web feels as instant as Android. Remove hardcoded demo state (keep an optional `VITE_DEMO_MODE=true` flag only if needed for static preview).

- [ ] **Step 2: Add responsive layout wrapper & Nginx `/api/` proxy**

Make the mobile-first frame adapt cleanly on mobile browsers (full-viewport edge-to-edge) and desktop browsers (centered clean app shell or wide analytics view). Update `project/nginx.conf` to proxy `/api/` to the Goravel backend.

- [ ] **Step 3: Verify Cross-Platform Sync (Android ↔ Backend ↔ Web) via Chrome DevTools MCP**

1. Start Goravel backend (`go run .`) and Web dev server (`cd project && npm run dev`).
2. Login on Web with the same account used in Task 12 Android E2E.
3. Verify transactions created on Android appear on Web with accurate wallet balance (`v_wallet_balances`) and category donut chart.
4. Create a transaction on Web → trigger sync on Android Emulator → verify it appears on Android.
5. Run `cd project && npm run build` — Expected: exit `0`.

- [ ] **Step 4: Commit**

```bash
git add project/
git commit -m "feat(web): connect monman web port to live Goravel API with offline queue and cross-platform sync"
```
