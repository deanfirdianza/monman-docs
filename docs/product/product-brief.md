# `monman` Product Brief

- **Product:** `monman`
- **Milestone:** `M2`
- **Status:** `Template (Pending)`
- **Workflow Reference:** [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md) (Phase 1) · [milestones.md](../../workpath/milestones.md#m2--product-definition--visual-reference)

> **Template Rule:** Complete and freeze this brief during **M2** before designing production screens in Penpot. Keep scope strict; do not implement unapproved features or screens.

---

## 1. Product Overview & Vision

- **Product Name:** `monman`
- **One-Line Summary:** `<TBD — concise summary of what monman does and for whom>`
- **Core Problem Statement:** `<TBD — specific problem experienced by the target user>`
- **Primary Value Proposition:** `<TBD — key outcome or benefit delivered by the MVP>`

---

## 2. Target User & Primary Problem

| Persona / Segment | Context & Goals | Primary Pain Points | Success Metric / Outcome |
| :--- | :--- | :--- | :--- |
| `<Primary User Persona>` | `<TBD>` | `<TBD>` | `<TBD>` |
| `<Secondary Persona (if in scope)>` | `<TBD>` | `<TBD>` | `<TBD>` |

---

## 3. Main User Journeys

Detailed step-by-step journeys live in [user-flows.md](./user-flows.md). Summarize the core MVP journeys below:

| Flow ID | Journey Name | Category | Summary | Link |
| :--- | :--- | :--- | :--- | :--- |
| `<FLOW-01>` | `<Primary User Journey>` | `Primary` | `<TBD>` | [user-flows.md](./user-flows.md) |
| `<FLOW-02>` | `<Onboarding / Initial Flow>` | `Onboarding` | `<TBD>` | [user-flows.md](./user-flows.md) |
| `<FLOW-03>` | `<Returning User Flow>` | `Returning` | `<TBD>` | [user-flows.md](./user-flows.md) |
| `<FLOW-ERR-01>` | `<Error / Recovery Flow>` | `Error-Recovery` | `<TBD>` | [user-flows.md](./user-flows.md) |

---

## 4. Feature List & Strict MVP Boundary

### 4.1 In-Scope (MVP)

| Feature ID | Feature Name | Description | Mapped Flow(s) | Priority |
| :--- | :--- | :--- | :--- | :--- |
| `<FEAT-01>` | `<TBD>` | `<TBD>` | `<FLOW-01>` | `Must-Have` |
| `<FEAT-02>` | `<TBD>` | `<TBD>` | `<FLOW-02>` | `Must-Have` |

### 4.2 Out-of-Scope (Explicitly Deferred)

| Item | Reason Excluded from MVP | Revisit Milestone / Phase |
| :--- | :--- | :--- |
| `<TBD — deferred capability>` | `<Scope / zero-budget / complexity rationale>` | `<Post-MVP>` |

---

## 5. Screen Inventory Reference

Every in-scope screen must be registered with a unique ID and mapped to a user flow in [screen-inventory.md](./screen-inventory.md).

- **Total Planned MVP Screens:** `<TBD>`
- **Master Inventory:** [screen-inventory.md](./screen-inventory.md)

---

## 6. Functional Requirements

| Req ID | Requirement Statement | Acceptance Criteria | Mapped Screen(s) | Priority |
| :--- | :--- | :--- | :--- | :--- |
| `<FR-01>` | `<TBD>` | `<TBD>` | `<SCR-01>` | `P0` |
| `<FR-02>` | `<TBD>` | `<TBD>` | `<SCR-02>` | `P1` |

---

## 7. Interaction & State Requirements

Define baseline expectations applied consistently across all MVP screens:

| Requirement Area | Prototype Expectation |
| :--- | :--- |
| **Interactive States** | Every screen and actionable control supports `loading`, `empty`, `error`, `disabled`, and `success` states as applicable. |
| **Action Completeness** | Zero dead or decorative primary/secondary CTAs. |
| **Navigation & Back Behavior** | Native Compose back stack handling, predictable modal/sheet dismissal, and preserved state where appropriate. |
| **Gestures & Input** | `<TBD — tap, swipe, drag, pull-to-refresh, keyboard/IME expectations>` |
| **Character / Motion Feedback** | `<TBD — where interactive Rive or Lottie feedback is required vs. native Compose motion>` |

---

## 8. Non-Functional Requirements

| Category | Requirement | Target / Constraint |
| :--- | :--- | :--- |
| **Android SDK Support** | Minimum & Target SDK levels | `minSdk: <TBD>` / `targetSdk: <TBD>` |
| **Accessibility** | TalkBack labels, headings, state descriptions, minimum touch target | `>= 48dp x 48dp` touch targets; semantic labels on all controls |
| **Performance** | Smooth rendering, zero dropped frames on baseline animations, responsive UI thread | `<TBD — cold start / frame budget notes>` |
| **Responsive / Window Sizes** | Supported phone viewports, orientation, edge-to-edge system insets | `<TBD — portrait-first / window size classes>` |
| **Data & Persistence (Prototype)** | Local/in-memory/mocked data strategy for prototype runtime | `<TBD — local storage / seed data notes>` |
| **Zero-Budget & Licensing** | Free-tier tools and verified permissive asset licences only | Tracked in [asset-manifest.md](./asset-manifest.md) |

---

## 9. Open Questions & Decisions Log

| ID | Question / Decision Topic | Owner | Status | Resolution |
| :--- | :--- | :--- | :--- | :--- |
| `<OQ-01>` | `<TBD>` | `<Owner>` | `Open` | `<Pending>` |

---

## 10. M2 Definition of Done Checklist

- [ ] Target user, core problem, feature list, and strict MVP boundary (in-scope vs. out-of-scope) are documented.
- [ ] Interaction, state, and non-functional requirements (accessibility, performance, min/target Android SDK) are specified.
- [ ] All journeys in [user-flows.md](./user-flows.md) and screens in [screen-inventory.md](./screen-inventory.md) trace cleanly to this brief.
