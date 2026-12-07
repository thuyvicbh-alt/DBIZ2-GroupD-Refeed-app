# Usage Flow: ReFeed System

> Usage flows for ReFeed System across key actors.

| Field | Value |
|---|---|
| Product | ReFeed System |
| Version | v1.4 |
| Sources | W0 Table 1 (use case inventory); W4 Prioritization; Use Case Diagram v2.1; `docs/activity/activity-index.md`; `screen-list.md`; `screen-transition.md` |

The flows use the [current inventory in W0](../function-list/w0-scope.md#table-1-use-case-inventory).
[W4](../function-list/w4-priorities.md) defers the end-to-end supply-chain trace query
(`FR-04-11`). Warehouse discrepancy alerts (`FR-04-03`) remain in UC-10.

## Supplier: Schedule pickup, track status & manage payout

```mermaid
flowchart LR
  A(["Supplier needs UCO pickup"]) --> U1["UC-01 Register/Login"]
  U1 --> U2["UC-02 Manage compliance profile"]
  U2 --> U3["UC-03 Request & schedule pickup"]
  U3 -.->|"track or change request"| U4["UC-04 Manage & track pickup status"]
  U3 -->|"draft-ready notification after UC-07"| U8["UC-08 Confirm & sign transaction"]
  U8 -->|"view receipt"| U9["UC-09 View transaction receipt"]
  U8 -->|"signature confirmed"| U12["UC-12 Manage loyalty & payout balance"]
  U12 -.->|"checks green stats"| U13["UC-13 View Green Profile"]
  U13 -.->|"needs ESG report"| U14["UC-14 Access ESG reports"]
```

| Step | Use case | Activity diagram | Screens |
|---|---|---|---|
| 1 | UC-01 Register/Login as a UCO supplier | [AD-UC-01](../activity/AD-UC-01.md) | S-F00-01, S-F01-01, S-F00-02 |
| 2 | UC-02 Manage Point-of-Origin and compliance profile | [AD-UC-02](../activity/AD-UC-02.md) | S-F01-01, S-F01-06, S-F01-02 |
| 3 | UC-03 Request and schedule a UCO pickup | `AD-UC-03.md` | S-F01-03 |
| 4 | UC-04 Manage and track an existing pickup status | `AD-UC-04.md` | S-F01-04, S-F01-05 (modal "Cancel this pickup request?"), S-F01-03 (edit mode, reschedule) |
| 5 | UC-08 Confirm and sign a UCO transaction | [AD-UC-08](../activity/AD-UC-08.md) | S-F03-01 (modal "Confirm and e-sign"); interactions in [SD-UC-08](../use-case/SD-UC-08.md) |
| 6 | UC-09 View or download transaction receipt | not needed | S-F03-02 |
| 7 | UC-12 Manage loyalty status and accumulated payout balance | `AD-UC-12.md` | S-F05-01 |
| (alt) | UC-13 View Green Profile & UCO contribution history | not needed | S-F05-02 |
| (alt) | UC-14 Access ESG / environmental contribution reports | not needed | S-F05-03 |

## Driver / Collector: Execute collection route & handover

```mermaid
flowchart LR
  A(["Start shift"]) --> U6["UC-06 Check scheduled route & confirm pickup"]
  U6 --> U7["UC-07 Input handover information"]
  U7 -.->|"next pickup point"| U6
  U7 --> Z(["Collection completed"])
```

| Step | Use case | Activity diagram | Screens |
|---|---|---|---|
| 1 | UC-06 Check scheduled collection route and confirm delivery to supplier points | `AD-UC-06.md` | S-F02-03, S-F02-04 (modal "UCO not ready: cancel this pickup?") |
| 2 | UC-07 Input handover information | `AD-UC-07.md` | S-F02-05 |

## Warehouse Staff: Verify inbound UCO & manage batch traceability

```mermaid
flowchart LR
  A(["Signed collections arrive at warehouse"]) --> U10["UC-10 Receive & verify collected UCO"]
  U10 -->|"batch inputs eligible under BR-07"| U11["UC-11 Manage UCO batch & mass-balance"]
  U11 --> Z(["Batch ready for Eco Oil export"])
```

| Step | Use case | Activity diagram | Screens |
|---|---|---|---|
| 1 | UC-10 Receive and verify collected UCO at warehouse | `AD-UC-10.md` | S-F00-03, S-F04-01 |
| 2 | UC-11 Manage UCO batch and mass-balance records | `AD-UC-11.md` | S-F04-02 |

## ReFeed Staff operations dispatch and audit

```mermaid
flowchart LR
  A(["Staff opens operations home"]) --> U15["UC-15 Monitor operations & compliance status"]
  U15 --> U5["UC-05 Plan & dispatch collection route"]
  U5 --> Z(["Route assigned to driver"])
  U15 -.->|"compliance check"| U16["UC-16 Review audit trail & compliance reports"]
```

| Step | Use case | Activity diagram | Screens |
|---|---|---|---|
| 1 | UC-15 Monitor operations and compliance status | [AD-UC-15](../activity/AD-UC-15.md) | S-F06-01 |
| 2 | UC-05 Plan and dispatch a UCO collection route | `AD-UC-05.md` | S-F02-01, S-F02-02 (modal "Confirm route and dispatch?") |
| (alt) | UC-16 Review audit trail and generate compliance reports | not needed | S-F06-02 |

## Handoffs between roles

The supplier's request enters the staff dispatch queue. Confirmed dispatch makes the route
available to its driver. A saved handover gives the supplier a draft to sign. Once signed,
UC-12 can process loyalty credit, and warehouse receiving can proceed when the collection
arrives. Green Profile and ESG use the warehouse-verified contribution.

## Coverage

The four actor flows cover all 16 use cases, 23 screens and four listed modals. The five-state
mockups and navigation destinations are specified in the Screen Specs and
[Screen Transition](screen-transition.md).
