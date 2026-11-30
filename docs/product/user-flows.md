# `monman` User Flows

- **Product:** `monman`
- **Milestone:** `M2`
- **Status:** `Template (Pending)`
- **Workflow Reference:** [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md) (Phase 1) · [milestones.md](../../workpath/milestones.md#m2--product-definition--visual-reference)
- **Related Docs:** [product-brief.md](./product-brief.md) · [screen-inventory.md](./screen-inventory.md)

---

## 1. User Flow Index

| Flow ID | Flow Name | Category | Entry Trigger | Terminal / Success State | Screens Touched (`SCR-*`) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<FLOW-01>` | `<Primary User Journey>` | `Primary` | `<TBD>` | `<TBD>` | `<SCR-01, SCR-02>` | `Pending` |
| `<FLOW-02>` | `<Onboarding / Initial Flow>` | `Onboarding` | `<TBD>` | `<TBD>` | `<SCR-01>` | `Pending` |
| `<FLOW-03>` | `<Returning User Flow>` | `Returning` | `<TBD>` | `<TBD>` | `<SCR-01>` | `Pending` |
| `<FLOW-ERR-01>` | `<Error & Recovery Flow>` | `Error-Recovery` | `<TBD>` | `<TBD>` | `<SCR-01>` | `Pending` |

---

## 2. Detailed Flow Specifications

> Duplicate the flow template block below for each flow in the index above. Ensure every referenced `SCR-*` ID exists in [screen-inventory.md](./screen-inventory.md).

### `<FLOW-01>` — `<Primary User Journey Name>`

- **Category:** `Primary` | `Onboarding` | `Returning` | `Error-Recovery`
- **Mapped MVP Feature(s):** `<FEAT-01>` (from [product-brief.md](./product-brief.md))
- **Goal:** `<TBD — what the user accomplishes>`
- **Preconditions:** `<TBD — initial auth/data/device state>`
- **Entry Point:** `<TBD — app launch / button / deep link>`
- **Exit / Terminal State:** `<TBD — expected end state>`

#### Step-by-Step Path

| Step | Screen / Overlay ID | User Action | System Response | UI State / Transition | Next Step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | `<SCR-01>` | `<TBD>` | `<TBD>` | `<loading -> populated>` | `2` |
| `2` | `<SCR-02>` | `<TBD>` | `<TBD>` | `<success / validation>` | `End` |

#### Alternate & Error Branches

| Branch Condition | Triggered At Step | System Behavior / Recovery Path | Target Screen ID |
| :--- | :--- | :--- | :--- |
| `<Empty state>` | `1` | `<TBD>` | `<SCR-01>` |
| `<Validation / network / local error>` | `2` | `<TBD>` | `<SCR-02>` |
| `<User cancels / presses Back>` | `2` | `<TBD>` | `<SCR-01>` |

#### Flow Diagram (Optional)

```mermaid
flowchart LR
    A["<Entry>"] --> B["<SCR-01>"]
    B --> C["<SCR-02>"]
    C --> D["<Success State>"]
```

---

### `<FLOW-02>` — `<Onboarding / Initial User Flow>`

- **Category:** `Onboarding`
- **Mapped MVP Feature(s):** `<TBD>`
- **Goal:** `<TBD>`
- **Preconditions:** `<First launch / uninitialized state>`
- **Entry Point:** `<App launch>`
- **Exit / Terminal State:** `<TBD>`

| Step | Screen / Overlay ID | User Action | System Response | UI State / Transition | Next Step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | `<SCR-...>` | `<TBD>` | `<TBD>` | `<TBD>` | `<End>` |

---

### `<FLOW-03>` — `<Returning User Flow>`

- **Category:** `Returning`
- **Mapped MVP Feature(s):** `<TBD>`
- **Goal:** `<TBD>`
- **Preconditions:** `<Existing user / prior state persisted>`
- **Entry Point:** `<App launch>`
- **Exit / Terminal State:** `<TBD>`

| Step | Screen / Overlay ID | User Action | System Response | UI State / Transition | Next Step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | `<SCR-...>` | `<TBD>` | `<TBD>` | `<TBD>` | `<End>` |

---

### `<FLOW-ERR-01>` — `<Error & Recovery Flow>`

- **Category:** `Error-Recovery`
- **Mapped MVP Feature(s):** `<TBD>`
- **Goal:** `<Recover cleanly from invalid input, empty data, or failed operation>`
- **Preconditions:** `<TBD>`
- **Entry Point:** `<Error condition>`
- **Exit / Terminal State:** `<Recovered valid state or safe fallback>`

| Step | Screen / Overlay ID | User Action / Condition | System Response | UI State / Transition | Next Step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | `<SCR-...>` | `<TBD>` | `<TBD>` | `<error -> retry -> success>` | `<End>` |

---

## 3. M2 Definition of Done Checklist

- [ ] Primary, onboarding/initial, returning-user, and error/recovery journeys are documented step by step.
- [ ] Every screen referenced here is registered in [screen-inventory.md](./screen-inventory.md).
- [ ] Every flow maps cleanly to in-scope MVP features in [product-brief.md](./product-brief.md).
