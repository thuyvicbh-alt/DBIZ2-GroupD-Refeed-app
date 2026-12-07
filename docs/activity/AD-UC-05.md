# Activity Diagram: AD-UC-05 Plan and dispatch a UCO collection route

| Field | Value |
|---|---|
| AD ID | `AD-UC-05` |
| Use case | UC-05 Plan and dispatch a UCO collection route |
| Feature | F-02 Collection Operations & Handover |
| Primary actor | ReFeed Staff |
| Lanes | ReFeed Staff · ReFeed System |
| Inputs | [W0](../function-list/w0-scope.md) UC-05 and BR-04 · [W1](../function-list/w1-function-list.md) FR-02-01–FR-02-07 · [CVCA](../context/cvca.md) StR-02 · [SD-UC-05](../use-case/SD-UC-05.md) |
| Trigger | ReFeed Staff selects an area and requests a route plan from S-F02-01. |
| Preconditions | Staff has an active session and permission for the protected action. Planning uses current eligible pending requests, stop locations, estimated demand and vehicle-capacity data. |
| Full success | ReFeed assigns the confirmed driver and vehicle, saves and dispatches the route, sets the included pickups to `Driver Assigned` and sends the assigned driver a notification. |
| Other outcomes | Staff can leave before dispatch. If dispatch fails without changes, staff can correct or retry. An unconfirmed or incomplete dispatch needs reconciliation before retry. A notification failure leaves an already confirmed dispatch in place. |
| Functions and rules | FR-02-01–FR-02-07 (Must in W1 and W4); BR-04 requires grouped estimated demand to fit the assigned vehicle. BR-03 applies to UC-04 when included pickups reach `Driver Assigned`. Protected actions use FR-06-04/05. |
| Version / status | v1.2 · Draft for group review |
| Author | Nguyễn Đức Minh - 2412560029 |

## 1. Diagram

```mermaid
---
config:
  flowchart:
    curve: stepAfter
  swimlane:
    lineHops: false
---
swimlane-beta TB
  subgraph ACT["ReFeed Staff"]
    start@{ shape: sm-circ }
    a1("Choose area and pickups; request route plan")
    a2("Review proposed route and select driver and vehicle")
    d1{"Confirm dispatch in modal?"}
  end
  subgraph SYS["ReFeed System"]
    s1("Group pending pickups within vehicle capacity (FR-02-01)")
    d2{"Feasible group?"}
    s2("Obtain optimized visiting order from map/route data (FR-02-02)")
    d3{"Optimized order available?"}
    s3("Display proposed collection route (FR-02-03)")
    d4{"Proposal, pickups and resources still valid?"}
    s4("Assign driver and vehicle to route (FR-02-04)")
    s5("Save and dispatch collection route (FR-02-05)")
    s6("Update included pickups to Driver Assigned (FR-02-06)")
    d5{"Dispatch and pickup update outcome?"}
    o1["Included pickup requests [Driver Assigned]"]
    s7("Notify assigned driver (FR-02-07)")
    d6{"Notification send confirmed?"}
    stop1@{ shape: fr-circ }
    stop2@{ shape: fr-circ }
    stop3@{ shape: fr-circ }
    stop4@{ shape: fr-circ }
  end
  start --> a1 --> s1 --> d2
  d2 -->|"[yes]"| s2 --> d3
  d2 -->|"[no]"| stop2
  d3 -->|"[yes]"| s3 --> a2 --> d1
  d3 -->|"[no]"| stop2
  d1 -->|"[yes]"| d4
  d1 -->|"[leave without confirming]"| stop2
  d4 -->|"[yes]"| s4 --> s5 --> s6 --> d5
  d4 -->|"[no]"| stop2
  d5 -->|"[dispatch and updates confirmed]"| o1 --> s7 --> d6
  d5 -->|"[failed, no changes applied]"| stop2
  d5 -->|"[incomplete or outcome unknown]"| stop3
  d6 -->|"[yes]"| stop1
  d6 -->|"[no]"| stop4
```

- Opening or dismissing the modal keeps the proposal available in the current review. Only its final action enters the confirmation path. Leaving the screen ends the attempt before assignment.
- The ReFeed System lane includes route optimisation. [SD-UC-05](../use-case/SD-UC-05.md) shows Google Maps API as the integration for FR-02-02. W0 lists its map and route data as external.
- s4–s6 show the required order for a dispatch attempt. Pickup updates require a successful route write. d5 requires a confirmed route and pickup updates before notifying the driver. A confirmed dispatch remains valid if the portal loses its response. The portal keeps the reviewed context and checks the original attempt before allowing a repeat. The lookup contract is open in §6.

## 2. Node trace

| Node | Kind | Requirement and screen |
|---|---|---|
| start, a1 | Initial, actor action | W0 UC-05 and W1 FR-02-01-FE. Select area and eligible pickups, then tap “Lập tuyến” on S-F02-01. |
| s1, d2 | System action, decision | FR-02-01 / FR-02-01-BE. Group within planning capacity under BR-04. |
| s2, d3 | System action, decision | FR-02-02 / FR-02-02-INT. Obtain visiting order for the feasible group. |
| s3 | System action | FR-02-03 / FR-02-03-FE. “Xem chi tiết” opens the same proposal and ordered stops on S-F02-02. |
| a2, d1 | Actor action, decision | FR-02-04-FE. Review stops, select candidates and choose “Điều phối tuyến” in the confirmation modal. |
| d4 | Decision | BR-04 and S-F02-02 SR-004. Recheck eligibility, current proposal, resources and capacity against the selected vehicle at submission. |
| s4 | System action | FR-02-04 / FR-02-04-BE. Assign the confirmed driver and vehicle. |
| s5 | System action | FR-02-05 / FR-02-05-BE. Save and dispatch the confirmed route with its assignments. |
| s6, o1 | System action, object | FR-02-06 / FR-02-06-BE. Update only included pickups to `Driver Assigned`. Those pickups become locked against supplier modification under BR-03. |
| d5 | Decision | S-F02-02 SR-007. Confirm both dispatch and pickup updates, distinguish a confirmed failure without changes, and flag incomplete or unknown results for reconciliation. |
| s7 | System action | FR-02-07 / FR-02-07-BE. Notify the assigned driver after the pickup updates. Driver opens S-F02-03 under UC-06 / FR-02-08. |
| d6 | Decision | S-F02-02 SR-008. Show confirmation of sending only when sending was confirmed. |
| stop1, stop2 | Activity finals | Dispatch and notification confirmed, or the attempt ends without committing a dispatch. |
| stop3, stop4 | Activity finals | Dispatch requires reconciliation, or dispatch is confirmed and notification needs separate follow-up. |

## 3. Branches and acceptance scenarios

The fixture uses kg for both demand and capacity. The first two pickups have estimates of 30–50 kg and 50–100 kg. Their total range is 80–150 kg.

| Scenario | Given and when | Expected result |
|---|---|---|
| Feasible proposal | The planner uses 150 kg as the estimated demand for the fixture and has 250 kg capacity. Staff requests planning and optimisation succeeds. | Show the proposal with both pickups in the returned visiting order. Reviewing it leaves assignment and pickup statuses unchanged. |
| Capacity boundary | An estimated demand of 150 kg is evaluated against 150 kg vehicle capacity. | The group satisfies BR-04. |
| Group exceeds capacity | The same 150 kg is evaluated against 149 kg capacity. | The two pickups cannot be proposed together for that capacity. If no feasible group is available, show planning feedback in the queue. |
| Optimisation fails | A feasible group exists and Google Maps API returns no usable visiting order. | Keep the eligible selection available for correction or retry on S-F02-01. No dispatch is initiated. |
| Dismiss or leave | Staff reviews a proposal and closes the confirmation modal or leaves S-F02-02. | Modal dismissal returns to review. Leaving ends the attempt without assignment, dispatch, pickup changes or notification. |
| Stale proposal or resources | A selected vehicle becomes unavailable, its capacity is insufficient, or an included pickup is no longer eligible at final submission. | Reject the current confirmation before assignment. Show the affected field or proposal feedback and allow staff to refresh, reselect or replan. |
| Confirm | Eligible resources and pickups pass revalidation. Staff confirms dispatch for PK-00125 and PK-00126. | Assign resources and dispatch the route. Update only these pickups to `Driver Assigned`, then send the driver's notification. The notification send result is displayed separately from the dispatch result. |
| Confirmed dispatch failure | The service confirms the dispatch attempt failed without applying route, assignment or pickup changes. | Keep the reviewed proposal available for correction or retry. Send no notification. |
| Incomplete dispatch | The route was saved but an included pickup update failed. | Withhold dispatch success and notification. Reconcile the original route and pickup updates before allowing a repeat confirmation. |
| Outcome unknown | The request times out before the client can confirm the dispatch result. | Keep the proposal context and check the original attempt before enabling a repeat. A timeout alone cannot confirm whether dispatch or notification occurred. |
| Notification failure | Dispatch and pickup updates are confirmed, but sending the notification fails or cannot be confirmed. | Show confirmed dispatch with a separate notification result. Follow up on the notification for the existing route. |
| Access denied | An authenticated user lacks permission for planning or dispatch. | Deny the protected action and record the denial (FR-06-04/05). |

## 4. Object states and handoffs

| Object | State or result | Handoff |
|---|---|---|
| Collection route | Proposed route with ordered stops; confirmed route saved and dispatched with driver and vehicle | Proposal moves from S-F02-01 to S-F02-02. S-F02-03 opens the assigned route under UC-06. |
| Included pickup | Pending at planning; `Driver Assigned` after dispatch | S-F01-05 shows the returned status and applies BR-03. UC-06 may later set `Arrived` or `Cancelled`. |
| Driver notification | Confirmed sent, or notification error after dispatch | The success message on S-F02-02 requires confirmed sending. The driver opens the assigned route from the notification. |

## 5. Screens touched

| Screen | Responsibility |
|---|---|
| [S-F02-01 · Dispatch queue](../external-design/screens/screen-spec-S-F02-01.md) | Plan a capacity-constrained group and hand off the proposal for review. |
| [S-F02-02 · Route review and dispatch](../external-design/screens/screen-spec-S-F02-02.md) | Review ordered stops, select candidates, confirm in the modal and show dispatch and notification results. |

The staff entry is S-F06-01. The two dispatch screens follow the [Screen Transition](../external-design/screen-transition.md#4-refeed-staff).

## 6. Open questions

| # | Question | Blocking? | Default applied |
|---|---|---|---|
| 1 | Can staff reopen an unconfirmed route proposal after leaving review? | No for the current review flow | The proposal stays available while the review is open, including after modal dismissal. Retention after leaving is open in S-F02-01 §9. |
| 2 | Which vehicle capacity does planning use before staff select a vehicle? | Yes for planner implementation | The example uses 250 kg and sums the upper estimates of two `Requested` pickups. BR-04 checks the chosen vehicle again at dispatch. The capacity source and estimator policy are open in S-F02-01 §9. |
| 3 | Which identifier lets staff or the portal check the original attempt after a timeout, and who resolves incomplete pickup updates? | Yes for recovery implementation | Keep the original attempt under review until the route and pickup results are known. Handle notification follow-up against the confirmed route. Request identity, reconciliation ownership and notification retry policy are open in S-F02-02 §9. |
| 4 | Should the Context Diagram show Google Maps API as an external system? | No for UC-05 | The AD follows the current four-actor Context Diagram. The SD shows the Google Maps integration from ADR-002. |

## 7. Verification log

| Check | Result | By | Date |
|---|---|---|---|
| Mermaid rendering | AD-UC-05 and SD-UC-05 v1.2 rendered to valid SVG with Mermaid CLI 11.16.0 / Mermaid 11.17.2. | Automated check | 2026-12-07 |
| Decision guards and merges | Six decisions with thirteen guarded outcomes. Each action has one incoming flow. | Automated check | 2026-12-07 |
| Fork and join pairing | N/A. No fork or join. | Automated check | 2026-12-07 |
| W1 system action trace | Seven of seven W1 L2 functions appear once by exact name and ID in each diagram. | Automated check | 2026-12-07 |
| Lanes and AD–SD branches | Staff and system lanes follow Context. The SD shows the six dispatch decisions and the portal's timeout case. | Review | 2026-12-07 |
| Review findings | Remaining planning-capacity, proposal retention and recovery decisions are logged in §6. | Review | 2026-12-07 |
