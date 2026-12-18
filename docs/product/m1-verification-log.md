# `monman` Toolchain, Backend & Android Verification Log

- **Date:** `2026-12-17`
- **Branch:** `feat/android-mcp-workpath`

## Verified Toolchain & Infrastructure

| Component | Version / Target | Status |
| :--- | :--- | :--- |
| **Laravel CLI** | `0.5.5` (`~/.laravel/bin/laravel`) | Verified |
| **Laravel for Go** | `go.laravel.com v0.4.0` on Go `1.27.0 darwin/arm64` | Verified |
| **VPS PostgreSQL** | PostgreSQL `16.15` (`43.157.209.24:5432/monman`, creds in gitignored `backend/.env`) | Verified (`7` migrations + `19` categories + `v_wallet_balances` view) |
| **Android Studio** | `2026.2` + bundled JBR JDK (with `jlink`) | Verified |
| **Android CLI** | `1.1.17205650` (`~/.local/bin/android`) + `Medium_Phone_API_37.0` AVD | Verified |
| **Android Gradle** | AGP `9.5.3` + Kotlin `2.2.10` + Compose BOM `2026.02.01` + Room `2.7.2` (KSP) + WorkManager `2.10.0` | Verified |
| **MCP & Plugins** | `Android CLI`, `Context7`, `mobile-mcp`, `penpot`, `pencil`, `chrome-devtools-mcp`, `postgres` | Verified |
