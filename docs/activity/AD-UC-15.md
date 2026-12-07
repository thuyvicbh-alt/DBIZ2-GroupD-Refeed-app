# Activity Diagram: AD-UC-15 Monitor operations and compliance status

| Field | Value |
|---|---|
| AD ID | AD-UC-15 |
| Use case | UC-15 Monitor operations, compliance status, trace UCO through supply chain (Release 1 scope: operational & compliance monitoring; supply-chain trace `FR-04-11` is deferred `Won't` to Release 2) |
| Feature | F-06 Operations, Audit & Compliance |
| Primary actor | ReFeed Staff |
| Lanes | ReFeed Staff · ReFeed System |
| Inputs (L3-L5) | Context Diagram v1.0 · Use Case Diagram v1.0 · Screen List & Screen Transition (`§4 ReFeed Staff`) · Screen Specs [`S-F06-01`](../external-design/screens/screen-spec-S-F06-01.md), [`S-F00-01`](../external-design/screens/screen-spec-S-F00-01.md), [`S-F02-01`](../external-design/screens/screen-spec-S-F02-01.md), [`S-F06-02`](../external-design/screens/screen-spec-S-F06-02.md) · W1 rows `FR-06-01`, `FR-06-04` |
| Trigger | An authenticated ReFeed Staff member opens the Operations and Compliance Monitoring staff home (`S-F06-01`) after signing in (`S-F00-01`) or returning from a sub-screen (`S-F02-01`, `S-F06-02`). |
| Preconditions | 1. The user has signed in via `S-F00-01` with an active session.<br>2. Operational and compliance records (suppliers, pickups, collections, transactions, and discrepancy alerts) exist in the system, or an empty shift state is ready to render. |
| Success end state | Role permission (`FR-06-04`) is verified, operational KPIs and compliance status summaries (`FR-06-01`) are displayed on `S-F06-01` (or cached metrics are preserved with an offline warning if refresh fails), and the staff member inspects overlays, refreshes metrics, or proceeds to `S-F02-01` (`UC-05`), `S-F06-02` (`UC-16`), or signs out to `S-F00-01`. |
| Failure end state(s) | If the user lacks the `ReFeed Staff` role (`FR-06-04`), access to operational oversight data is denied and the session returns to `S-F00-01`. |
| FRs covered | `FR-06-01`, `FR-06-04` (W4 effective priority: `Must` for role check `FR-06-04` and staff home navigation shell `S-F06-01`; `Should` for consolidated KPI view `FR-06-01`; `Won't` for deferred supply-chain trace `FR-04-11`) |
| Business rules applied | Role-based access restriction (`FR-06-04`, `S-F06-01` `SR-001`), 24-hour overdue pending-dispatch highlighting (`SR-002`), warehouse receiving discrepancy alert surfacing from `FR-04-03` (`SR-003`), and offline cached-snapshot preservation (`SR-004`). |
| Version / status | v1.0 · Aligned with `S-F06-01`, `AD-UC-06`/`AD-UC-10`, and W1 (`08e751f`) |
| Author | Nguyen Quang Minh \| Group D |

## 1. Diagram

```mermaid
swimlane-beta LR
  subgraph ACT["ReFeed Staff"]
    start@{ shape: sm-circ }
    a1("Open Operations and Compliance Monitoring screen")
    m1{" "}
    m2{" "}
    a2("Review operational KPIs, overdue warnings and compliance alerts")
    d1{"Next staff action?"}
    a3("Inspect pending signatures or system notifications overlay")
    stop1@{ shape: fr-circ }
  end

  subgraph SYS["ReFeed System"]
    s0("Verify ReFeed Staff role permission (FR-06-04)")
    d0{"Authorized role?"}
    stop2@{ shape: fr-circ }
    s1("Retrieve and display operational and compliance status summary (FR-06-01)")
  end

  start --> a1 --> s0 --> d0
  d0 -->|"[no]"| stop2
  d0 -->|"[yes]"| m1 --> s1 --> m2 --> a2 --> d1
  d1 -->|"[inspect overlay]"| a3 --> m2
  d1 -->|"[refresh metrics]"| m1
  d1 -->|"[navigate or sign out]"| stop1
```

Reading notes:

- `s0` enforces `FR-06-04` (`S-F06-01` `SR-001`): if the signed-in account does not hold the `ReFeed Staff` role (`d0 [no]`), access is rejected immediately at `stop2` (redirecting to `S-F00-01`); authorized staff (`d0 [yes]`) proceed to `m1`.
- `s1` maps **1-to-1** to `FR-06-01`, retrieving and rendering the operational KPI and compliance summary on `S-F06-01`. Screen-level UI states (`Default` live metrics, `Empty` shift state, `Loading` skeletons, `Error` offline cached snapshot at `10:12`, and `Success` sync banner) are encapsulated within `s1` without splitting technical frontend/backend sub-steps.
- `d1` captures the staff member's next action on `S-F06-01`:
  - `[inspect overlay]` opens the in-screen System notifications popover (`#2`) or Pending signatures preview (`#7`) at `a3` and merges back through `m2` to `a2`.
  - `[refresh metrics]` (tapping `"Làm mới dữ liệu"` in Empty state or `"Thử lại"` in Error state) loops back through `m1` to `s1`.
  - `[navigate or sign out]` (tapping `"Lập tuyến điều phối"` / Pending dispatch to open `S-F02-01`, `"Xem báo cáo"` / Compliance alerts to open `S-F06-02`, or `"Sign out"` to return to `S-F00-01`) ends `UC-15` at `stop1`.
- `m1` and `m2` are control-flow merge nodes ensuring that `s1` and `a2` each receive a single incoming flow.

## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| `a1` | Actor action | Open Operations and Compliance Monitoring screen | UC-15 / `S-F06-01` |
| `s0` | Action | Verify ReFeed Staff role permission | `FR-06-04` (`S-F06-01` `SR-001`) |
| `d0` | Decision | Authorized role? | `FR-06-04` |
| `stop2` | Activity final | Unauthorized access denied (redirects to `S-F00-01`) | UC-15 failure end state |
| `m1` | Merge | Consolidate initial authorized load and manual refresh | Control-flow merge; no separate FR |
| `s1` | Action | Retrieve and display operational and compliance status summary | `FR-06-01` |
| `m2` | Merge | Consolidate metric load and in-screen overlay inspection | Control-flow merge; no separate FR |
| `a2` | Actor action | Review operational KPIs, overdue warnings and compliance alerts | UC-15 / `S-F06-01` |
| `d1` | Decision | Next staff action? | `S-F06-01` §5 interactions & navigation |
| `a3` | Actor action | Inspect pending signatures or system notifications overlay | `S-F06-01` §5 rows #2, #4 (in-screen overlays) |
| `stop1` | Activity final | Staff proceeds to `S-F02-01`, `S-F06-02`, or signs out to `S-F00-01` | UC-15 success end state |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
|---|---|---|---|
| `d0` `[no]` | A signed-in user with role `Supplier` (`SUP-00125`) or `Driver / Collector` (`D018`) attempts to open `S-F06-01`. | The system checks role permission (`s0`). | Access is denied (`FR-06-04`), no operational KPIs are displayed, and the flow terminates at `stop2` (redirecting to `S-F00-01`). |
| `d0` `[yes]` | ReFeed Staff `Trần Ngọc D` (`RF-004`, `admin.hanoi@example.vn`) is authenticated with role `ReFeed Staff`. | `RF-004` opens `S-F06-01` (`a1`). | Role check succeeds (`s0`) and the system retrieves and renders current shift KPIs (`640,5 kg` collected, `12` pending dispatch with `5 yêu cầu chờ quá 24 giờ` warning, `3` pending signatures, `1` compliance alert `Lệch cân đối soát`) (`s1` → `a2`). |
| `d1` `[inspect overlay]` | `RF-004` is viewing `S-F06-01` (`a2`) with `3` pending signatures (`COL-00893`) or unread system alerts. | `RF-004` taps the Pending signatures tile (`#7`) or System notifications bell (`#2`). | An in-screen preview list or notification popover opens (`a3`) without leaving `S-F06-01`, and closing it returns to `a2` via `m2`. |
| `d1` `[refresh metrics]` (online) | `S-F06-01` is in `Empty` or `Error` state and network connectivity is active at `10:32` on `25/09/2026`. | `RF-004` taps `"Làm mới dữ liệu"` (`#13`) or `"Thử lại"` (`#15`). | Control flow loops via `m1` → `s1` (`FR-06-01`), updating the KPI grid (`715,0 kg` / `+2 mới`, `14` pending dispatch, `4` pending signatures, `1` compliance alert) with confirmation banner `#16`. |
| `d1` `[refresh metrics]` (offline) | `RF-004` previously loaded metrics at `10:12` and network connectivity is lost during refresh. | `RF-004` taps `"Thử lại"` (`#15`). | `s1` preserves the cached `10:12` KPI grid alongside the amber offline warning banner (`#15`, `SR-004`). |
| `d1` `[navigate or sign out]` | `RF-004` has reviewed the KPIs and alerts on `S-F06-01` (`a2`). | `RF-004` taps `"Lập tuyến điều phối"` (`#10`) / Pending dispatch (`#6`), `"Xem báo cáo"` (`#11`) / Compliance alerts (`#8`), or `"Sign out"` (`#1`). | `UC-15` ends at `stop1` and transitions to `S-F02-01` (`UC-05`), `S-F06-02` (`UC-16`), or `S-F00-01`, respectively. |

## 4. Object states used

| Object | States in this diagram | Full state list (all diagrams) |
|---|---|---|
| Operational KPI Snapshot | `Loaded` (live); `Cached` (offline fallback); `Empty` (no shift activity) | UI/view-model snapshot states defined in `S-F06-01` §4 (`Default`, `Empty`, `Loading`, `Error`, `Success`). |
| Pickup / Collection / Discrepancy Alert (aggregated counts) | Read-only aggregate counts (`Requested` pending dispatch, unsigned `Completed` handovers, `FR-04-03` discrepancy alerts) | `Requested`, `Driver Assigned`, `Arrived`, `Cancelled`, `Completed`, `Received`, `Verified_At_Warehouse` (mutated in `UC-03`–`UC-10`, read-only in `UC-15`). |

## 5. Screens touched

| Actor action | Screen ID |
|---|---|
| Open Operations and Compliance Monitoring screen (`a1`); review operational KPIs, overdue warnings and compliance alerts (`a2`); inspect pending signatures or notifications overlay (`a3`) | `S-F06-01` (Operations and compliance monitoring (staff home); entered after authentication on `S-F00-01` or return from `S-F02-01` / `S-F06-02`; hands off to `S-F02-01`, `S-F06-02`, or `S-F00-01`) |

## 6. Open questions

| # | Question | Blocking? | Default applied |
|---|---|---|---|
| 1 | Confirm the exact set of operational KPI fields, status filters, and overdue thresholds (such as the 24-hour pending-dispatch warning) required for `FR-06-01`, which W1 flags as `EARS precise? = No` (tracked in W3 C8 and W5 Open Question #4). | Yes for `FR-06-01` acceptance (non-blocking for Release 1 `Must` baseline, as W4 classifies `FR-06-01` as `Should`) | Render the four KPI/shortcut tiles (`today_collected_kg`, `pending_dispatch_count`, `pending_signature_count`, `compliance_alert_count`) specified in `S-F06-01`. |
| 2 | Should `S-F06-01` auto-poll for new operational metrics every 60 seconds while in the foreground, or only fetch on screen focus and explicit `"Làm mới dữ liệu"` / `"Thử lại"` taps (`S-F06-01` §9 Open Question #2)? | No for this draft | Fetch on screen focus and explicit manual refresh (`d1 [refresh metrics]`). |
| 3 | In `S-F02-01` §9 Open Question #2, tapping Back or `"Về trang chủ"` returns to `"Staff main menu"` (which has no separate Screen ID in the Screen List, whereas `S-F06-01` is named `Operations and compliance monitoring (staff home)`). Confirm that `"Staff main menu"` and `S-F06-01` are the same destination. | Yes for final navigation mapping | Treat `S-F06-01` as the unified ReFeed Staff home screen per `S-F00-01` ("Success by role" → `S-F06-01`) and `S-F06-01`. |

## 7. Verification log

| Check | Result | By | Date |
|---|---|---|---|
| Renders on mermaid.live (Mermaid 11.16+ for `swimlane-beta`) | Pass by inspection | Group D | 2026-11-29 |
| Every decision has guards on all outgoing flows, with no intended overlap or gap | Pass by inspection (`d0`, `d1`) | Group D | 2026-11-29 |
| No action has two incoming flows; merge nodes are used for loops | Pass by inspection (`m1` and `m2` merge all converging paths) | Group D | 2026-11-29 |
| Every fork has a matching join | N/A — no fork used | Group D | 2026-11-29 |
| Every system action cites an FR | Pass — `s0` cites `FR-06-04` and `s1` cites `FR-06-01` (base L2 FR IDs only, no FE/BE split) | Group D | 2026-11-29 |
| Every FR of this use case appears in the diagram | Pass (1 of 1 UC-15 row in W1: `FR-06-01`, plus role-permission gate `FR-06-04`; supply-chain trace `FR-04-11` is deferred `Won't` in W4) | Group D | 2026-11-29 |
| Lane names match the Context Diagram and use-case actors | Pass — `ReFeed Staff` and `ReFeed System` match the Context Diagram and W0 | Group D | 2026-11-29 |
| Related sequence diagram uses the same names and FR IDs; its alternative fragments appear here as decisions | N/A — `SD-UC-15` is not in the active sequence diagram set; `AD-UC-15` aligns directly with `S-F06-01` §4–§5 and W1 `FR-06-01` / `FR-06-04` | Group D | 2026-11-29 |
| AI critic prompt run; findings resolved or logged | Pass — open items logged in Section 6 | Group D | 2026-11-29 |
