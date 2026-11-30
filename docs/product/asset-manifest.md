# `monman` Asset Manifest

- **Product:** `monman`
- **Milestone:** `M4`
- **Status:** `Template (Pending)`
- **Workflow Reference:** [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md) (Phase 5) · [milestones.md](../../workpath/milestones.md#m4--vertical-slice--animation-proof)
- **Visual Reference Library:** [reference/README.md](../../reference/README.md) · [reference-protocol.md](../../workpath/reference-protocol.md)
- **Related Docs:** [animation-spec.md](./animation-spec.md) · [design-tokens.md](./design-tokens.md)

> **Zero-Budget & Licence Rule:** Never bundle third-party inspiration files from [reference/README.md](../../reference/README.md) into `android-app/` or `assets/`. Every production asset listed below must be original or explicitly licensed for mobile/Android distribution, with source, licence terms, and attribution obligations verified before release.

---

## 1. Rive Assets Registry (`.riv`)

| Asset ID | File Path | Artboard | State Machine | Inputs | Triggers / Events | Default State | Source / Author | Licence & Plan Notes | Android Runtime Verified |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<ASSET-RIV-01>` | `assets/rive/<name>.riv` | `<ArtboardName>` | `<StateMachineName>` | `<input: type>` | `<trigger / event>` | `<Idle>` | `<Original / Author & URL>` | `<Licence / Rive plan & splash/attribution terms>` | `Pending (rive-android v__)` |

### Rive Runtime & Expected State Notes

- **Android Dependency:** `app.rive:rive-android:<version>`
- **State Behavior Summary:** See detailed contracts in [animation-spec.md](./animation-spec.md#3-rive-state-machine-contracts).

---

## 2. Lottie / dotLottie Assets Registry (`.json` / `.lottie`)

| Asset ID | File Path | Intended Use / Screen | Format (`json` / `lottie`) | Source URL / Author | Licence & Attribution | Tested Android Renderer & Version | Verification Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<ASSET-LOT-01>` | `assets/lottie/<name>.json` | `<Loading / Success / Empty>` | `json` | `<TBD>` | `<TBD>` | `<com.airbnb.android:lottie-compose:__>` | `Pending` |

---

## 3. Static Illustrations & SVGs / VectorDrawables

| Asset ID | Source SVG Path (`assets/svg/...`) | Android Drawable (`res/drawable/...`) | Intended Use | Source / Author | Licence & Attribution | Conversion / Inkscape Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<ASSET-SVG-01>` | `assets/svg/<name>.svg` | `<ic_... / ill_...>` | `<TBD>` | `<Original / URL>` | `<TBD>` | `<Converted to VectorDrawable; verified no unsupported gradients/filters>` |

---

## 4. Iconography Registry

| Asset ID / Family | Scope | Format | Source URL / Author | Licence & Attribution | Grid / Stroke Spec | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<ASSET-ICO-01>` | `<Navigation / Actions / Status>` | `<VectorDrawable / Material Icons>` | `<TBD>` | `<Apache 2.0 / MIT / Original>` | `<24dp / __dp stroke>` | `<Consistent single family>` |

---

## 5. Typography & Font Files Registry

| Font ID | Font Family | Weights / Styles Included | File Path (`assets/fonts/...` or `res/font/...`) | Source URL | Licence & Attribution | Compose `FontFamily` Mapping |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<ASSET-FNT-01>` | `<FontName>` | `<Regular, Medium, SemiBold, Bold>` | `<res/font/...>` | `<TBD>` | `<OFL-1.1 / Apache 2.0 / etc.>` | `<MonmanFontFamily>` |

---

## 6. Third-Party Attribution & Compliance Summary

| Asset ID | Attribution Required? | Required Credit Text / Notice Location | Plan / Export Restrictions Checked? |
| :--- | :--- | :--- | :--- |
| `<ASSET-RIV-01>` | `<Yes / No>` | `<TBD>` | `Pending` |
| `<ASSET-LOT-01>` | `<Yes / No>` | `<TBD>` | `Pending` |

---

## 7. M4 / M5 Definition of Done Checklist

- [ ] Every `.riv`, `.json`/`.lottie`, `.svg`/VectorDrawable, icon family, and font file used in `monman` is registered above.
- [ ] Every Rive asset includes artboard, state machine, inputs, triggers/events, and default state matching [animation-spec.md](./animation-spec.md).
- [ ] Zero files from [reference/README.md](../../reference/README.md) are copied into `assets/` or `android-app/`.
- [ ] Zero unverified licences or missing attribution notes remain (M4/M5 gate).
