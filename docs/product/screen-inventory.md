# `monman` Screen Inventory

- **Product:** `monman`
- **Milestone:** `M2`
- **Status:** `Template (Pending)`
- **Workflow Reference:** [android-first-ai-prototype-workflow.md](../android-first-ai-prototype-workflow.md) (Phase 1) · [milestones.md](../../workpath/milestones.md#m2--product-definition--visual-reference)
- **Related Docs:** [product-brief.md](./product-brief.md) · [user-flows.md](./user-flows.md) · [screen-spec.md](./screen-spec.md)

> **Scope Rule:** Only list screens that trace to an approved journey in [user-flows.md](./user-flows.md) and fall inside the strict MVP boundary of [product-brief.md](./product-brief.md).

---

## 1. Master Screen Inventory (In-Scope MVP)

| Screen ID | Screen Name | Purpose | Entry Triggers | Exit Triggers | Mapped User Flow(s) | Priority | Penpot Status (M4) | Compose Status (M4/M5) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<SCR-01>` | `<TBD>` | `<TBD>` | `<TBD>` | `<TBD>` | `<FLOW-01>` | `MVP` | `Not Started` | `Not Started` |
| `<SCR-02>` | `<TBD>` | `<TBD>` | `<TBD>` | `<TBD>` | `<FLOW-01>` | `MVP` | `Not Started` | `Not Started` |

---

## 2. Modals, Bottom Sheets & Dialogs Inventory

| Overlay ID | Overlay Name | Type | Parent Screen ID(s) | Trigger | Dismiss / Exit Behavior | Mapped Flow(s) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<OVL-01>` | `<TBD>` | `BottomSheet / Dialog` | `<SCR-01>` | `<TBD>` | `<TBD>` | `<FLOW-01>` |

---

## 3. Flow-to-Screen Traceability Matrix

| Flow ID | Flow Name | Required Screen / Overlay IDs | Coverage Complete? |
| :--- | :--- | :--- | :--- |
| `<FLOW-01>` | `<TBD>` | `<SCR-01, SCR-02>` | `Pending` |
| `<FLOW-02>` | `<TBD>` | `<SCR-...>` | `Pending` |
| `<FLOW-03>` | `<TBD>` | `<SCR-...>` | `Pending` |
| `<FLOW-ERR-01>` | `<TBD>` | `<SCR-...>` | `Pending` |

---

## 4. Excluded / Deferred Screens (Out-of-Scope)

| Candidate Screen | Reason Excluded | Reference |
| :--- | :--- | :--- |
| `<TBD>` | `<Out-of-scope per product-brief.md>` | [product-brief.md](./product-brief.md#42-out-of-scope-explicitly-deferred) |

---

## 5. M2 Definition of Done Checklist

- [ ] Every in-scope MVP screen has a unique `SCR-*` ID, purpose, entry trigger, and exit trigger.
- [ ] Every screen traces to at least one journey in [user-flows.md](./user-flows.md).
- [ ] All listed screens fit strictly within the MVP boundary defined in [product-brief.md](./product-brief.md).
