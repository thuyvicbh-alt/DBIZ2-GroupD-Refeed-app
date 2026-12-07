# Activity Diagram Index: ReFeed

Lesson 7. The inventory follows [W0 Table 1](../function-list/w0-scope.md#table-1-use-case-inventory) and [W4 effective priorities](../function-list/w4-priorities.md). File availability and business acceptance are separate.

## Inputs check (Block 1: Lessons 3 and 4)

| # | Finding | Source to fix | Action | Owner / follow-up | Status |
|---|---|---|---|---|---|
| 1 | Staff role and integration boundaries | [Context Diagram](../context/context-diagram.md), [Architecture](../architecture/architecture.md) | The Context shows four human roles. The physical design shows Google Maps and the Eco Oil integration. | Context and architecture owners | Design boundaries documented |
| 2 | Route confirmation and recovery | [AD-UC-05](AD-UC-05.md), [SD-UC-05](../use-case/SD-UC-05.md) | Confirm staff selection before dispatch. Keep eligibility and unknown-outcome recovery in the open decisions. | F-02 owner | Recovery details open |
| 3 | Collection and handover boundary | [AD-UC-07](AD-UC-07.md), [S-F02-05](../external-design/screens/screen-spec-S-F02-05.md) | Carry the saved UC-06 collection into UC-07. Generate the draft before UC-08 signing. | F-02 owner | Evidence requirements open |
| 4 | Profile correction and signing diagrams | [AD-UC-02](AD-UC-02.md), [AD-UC-08](AD-UC-08.md) | Both cases have activity and sequence diagrams. | F-01 and F-03 owners | Drafts available |
| 5 | Signing and loyalty credit | [AD-UC-08](AD-UC-08.md), [AD-UC-12](AD-UC-12.md) | Check signing and credit independently before showing their final outcomes. | F-03 and F-05 owners | Recovery details open |
| 6 | Receiving and eligibility for batching | [AD-UC-10](AD-UC-10.md), [AD-UC-11](AD-UC-11.md) | The current design checks received collections against BR-07. | F-04 owner | Tolerance and discrepancy policy open |

## Use cases

A Must use case needs a diagram if it has a decision, crosses lanes, or starts on a timer. A single read or report request can be listed as **Not needed** when the current requirements describe a single interaction without a business branch. W0 also selects several Should or mixed-priority flows for documentation. A listed placeholder is an empty file. Each pending diagram goes to one author, confirmed by its feature owner.

| Use case | Name | Feature | Priority | Activity diagram | Status | Rationale |
|---|---|---|---|---|---|---|
| UC-01 | Register/Login as a UCO supplier | F-01 | Must | [AD-UC-01](AD-UC-01.md) | Reviewed | Keep registration and returning-login branches. |
| UC-02 | Manage Point-of-Origin and compliance profile | F-01 | Must | [AD-UC-02](AD-UC-02.md) | Draft | The supplier submits or updates data and ReFeed validates it before storing it. |
| UC-03 | Request and schedule a UCO pickup | F-01 | Must | [AD-UC-03](AD-UC-03.md) | Draft | Profile complete or incomplete determines whether ReFeed creates the request. |
| UC-04 | Manage and track an existing pickup status | F-01 | Should / Could | [AD-UC-04](AD-UC-04.md) | Draft | Change or cancellation requires an eligible pickup status. |
| UC-05 | Plan and dispatch a UCO collection route | F-02 | Must | [AD-UC-05](AD-UC-05.md) | Draft for group review | ReFeed proposes a capacity-constrained route. Staff confirmation gates dispatch. |
| UC-06 | Check scheduled collection route and Confirm Delivery to supplier points | F-02 | Must | [AD-UC-06](AD-UC-06.md) | Draft | Readiness and validation branches plus progression to the next pickup. |
| UC-07 | Input Handover Information | F-02 | Must | [AD-UC-07](AD-UC-07.md) | Draft | Validate handover details, calculate the amount and generate a draft. |
| UC-08 | Confirm and sign a UCO transaction | F-03 | Must | [AD-UC-08](AD-UC-08.md) | Draft | Supplier review and signing, including an unconfirmed signing outcome. Loyalty processing remains UC-12. |
| UC-09 | View or download transaction receipt | F-03 | Must | Not needed | — | One receipt retrieval. Ownership and signed-status checks are interaction conditions. |
| UC-10 | Receive and verify collected UCO at warehouse | F-04 | Must | [AD-UC-10](AD-UC-10.md) | Reviewed | The tolerance check can trigger a discrepancy alert. |
| UC-11 | Manage UCO batch and mass-balance records | F-04 | Should / Won't | [AD-UC-11](AD-UC-11.md) | Draft | Batch work is Should. The end-to-end trace query is deferred under `FR-04-11`. |
| UC-12 | Manage loyalty status and accumulated payout balance | F-05 | Must | [AD-UC-12](AD-UC-12.md) | Draft | Signed transactions update balance and volume, with a conditional tier upgrade. |
| UC-13 | View Green Profile and UCO contribution history | F-05 | Could | Not needed | — | Read-only contribution history. |
| UC-14 | Access ESG / environmental contribution reports | F-05 | Should | Not needed | — | Report request from warehouse-verified collection data. |
| UC-15 | Monitor operations and compliance status | F-06 | Should | [AD-UC-15](AD-UC-15.md) | Draft | Permission check and staff choices. |
| UC-16 | Review audit trail and generate compliance reports | F-06 | Must | Not needed | — | Read and report interactions. The manual batch-data fallback is open in W5. |

## Object states used

Use the cited spelling when reconciling the DBIZ3 data model.

| Object | Known state values and source |
|---|---|
| Pickup request | `Requested`, `Driver Assigned`, `Arrived` and `Cancelled` retain the legacy-family traces in their existing ADs; current W1 `FR-03-08` and AD-UC-08 mark the pickup `Completed` after successful signing. Check the full shared status catalogue before implementation. |
| Collection route | Proposed, saved and dispatched describe stages of UC-05. The route-status vocabulary remains open. |
| Other object states | Use the object-state tables in the linked diagrams to reconcile terminology with W1 before adopting a shared state model. |
