# `monman` Asset Manifest

- **Product:** `monman`
- **Milestone:** `M4 / M5`
- **Status:** `Verified & Bundled (1:1 Prototype Export)`
- **Workflow Reference:** [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md) (Phase 5) · [milestones.md](../../workpath/milestones.md#m4--vertical-slice--animation-proof)
- **Visual Reference Library:** [reference/README.md](../../reference/README.md) · [reference-protocol.md](../../workpath/reference-protocol.md)
- **Related Docs:** [android-ui-reconciliation.md](./android-ui-reconciliation.md) · [animation-spec.md](./animation-spec.md) · [design-tokens.md](./design-tokens.md)

> **Zero-Budget & Licence Rule:** Zero files from [reference/README.md](../../reference/README.md) are copied into `android/`. All bundled assets below are original `monman` PenDev (`I3SuO` / `I3oSd`) exports from `/project` or SIL Open Font License 1.1 / Apache 2.0 open-source assets.

---

## 1. Static Illustrations & Vector Paths (`res/drawable-nodpi/` & Compose `PathParser`)

| Asset ID | Source Path (`/project`) | Android Resource / Compose File | Intended Use | Source / Author | Licence & Attribution | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ASSET-IMG-01` | `project/public/assets/empty-wallet-art.png` | `res/drawable-nodpi/empty_wallet_art.png` | `FIX-04` Empty State (`Dompetmu masih sepi, nih!`) | Original `monman` PenDev (`I3SuO`) | First-party (`monman`) | `drawable-nodpi` preserves crisp original resolution |
| `ASSET-IMG-02` | `project/public/assets/success-art.png` | `res/drawable-nodpi/success_art.png` | `FIX-11` Quick Record Online Saved Sheet | Original `monman` PenDev (`I3SuO`) | First-party (`monman`) | `drawable-nodpi` PNG |
| `ASSET-IMG-03` | `project/public/assets/offline-art.png` | `res/drawable-nodpi/offline_art.png` | `FIX-12` Quick Record Offline Saved Sheet | Original `monman` PenDev (`I3SuO`) | First-party (`monman`) | `drawable-nodpi` PNG |
| `ASSET-SVG-01` | `project/src/components/ui/MonmanLogo.tsx` (`I3oSd`) | `ui/components/MonmanLogo.kt` (`MonmanMascot`) | `FIX-01` Splash Welcome & `FIX-10` Footer Mascot | Original `monman` PenDev (`I3oSd`) | First-party (`monman`) | Exact SVG `viewBox 0 0 180 115` rendered with `PathParser` + Compose bobbing & wink keyframes |
| `ASSET-SVG-02` | `project/src/screens/AuthScreens.tsx` (`GoogleMark`) | `ui/components/MonmanLogo.kt` (`GoogleMark`) | `AUTH-01`, `AUTH-02`, `AUTH-02b` Google Sign-In | Official Google Identity Brand Guidelines | Google Brand Guidelines (Sign-In button mark) | Exact 4-path (`#4285F4`, `#34A853`, `#FBBC05`, `#EA4335`) `24x24` vector |

---

## 2. Iconography Registry

| Asset ID / Family | Scope | Format | Source / Author | Licence & Attribution | Grid / Stroke Spec | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ASSET-ICO-01` | 35 Category & Wallet Icons (`CategoryIcon.kt`) + UI Action Icons | Compose `ImageVector` (`material-icons-extended` Rounded/Outlined mapped 1:1 to Lucide keys) | AndroidX Material Icons / Google | Apache License 2.0 | `24dp` grid | Covers all 19 system categories + 16 wallet/picker keys (`Utensils`, `Carrot`, `Coffee`, `Car`, `Receipt`, `Cookie`, `Home`, `HeartPulse`, `GraduationCap`, `ShoppingCart`, `Bath`, `Film`, `HeartHandshake`, `MoreHorizontal`, `Wallet`, `Gift`, `TrendingUp`, `Sparkles`, `ArrowDownLeft`, `bank`, `landmark`, `ewallet`, `smartphone`, `cash`, `card`, `invest`, `family`, `bag`, `home`, `food`, `car`, `heart`, `travel`, `gift`, `plane`, `sparkle`) |

---

## 3. Typography & Font Files Registry (`android/app/src/main/res/font/`)

| Font ID | Font Family | Weights Included | File Paths (`res/font/`) | Source URL | Licence | Compose `FontFamily` Mapping |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ASSET-FNT-01` | `Fredoka` | `SemiBold (600)`, `Bold (700)` | `res/font/fredoka_semibold.ttf`, `res/font/fredoka_bold.ttf` | Google Fonts (`Fredoka`) | SIL Open Font License 1.1 (`OFL-1.1`) | `FredokaFontFamily` (`MonmanWordmark` & QR emblem `"m"`) |
| `ASSET-FNT-02` | `Inter` | `Regular (400)`, `Medium (500)`, `SemiBold (600)`, `Bold (700)`, `ExtraBold (800)` | `res/font/inter_regular.ttf`, `inter_medium.ttf`, `inter_semibold.ttf`, `inter_bold.ttf`, `inter_extrabold.ttf` | Google Fonts (`Inter`) | SIL Open Font License 1.1 (`OFL-1.1`) | `InterFontFamily` (Primary UI, body, labels, & tabular numbers) |
| `ASSET-FNT-03` | `Plus Jakarta Sans` | `Medium (500)`, `SemiBold (600)`, `Bold (700)` | `res/font/plus_jakarta_sans_medium.ttf`, `plus_jakarta_sans_semibold.ttf`, `plus_jakarta_sans_bold.ttf` | Google Fonts (`Plus Jakarta Sans`) | SIL Open Font License 1.1 (`OFL-1.1`) | `PlusJakartaSansFontFamily` (Display headlines) |

---

## 4. M4 / M5 Definition of Done Checklist

- [x] Every illustration, vector mascot, icon family, and font file used in `monman` Android is registered above.
- [x] Zero files from [reference/README.md](../../reference/README.md) are copied into `android/`.
- [x] Zero unverified licences or missing attribution notes remain.
