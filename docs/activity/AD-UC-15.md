
# Activity Diagram: AD-UC-15 Monitor operations and compliance status

| Field | Value |
|---|---|
| AD ID | AD-UC-15 |
| Use case | UC-15 Monitor operations, compliance status, trace UCO through supply chain (Release 1 scope: operational & compliance monitoring; supply-chain trace `FR-04-11` is deferred `Won't` to Release 2) |
| Feature | F-06 Operations, Audit & Compliance |
| Primary actor | ReFeed Staff (W0 / Screen List; Context Diagram label: `ReFeed Staff`) |
| Lanes | ReFeed Staff · ReFeed System |
| Inputs (L3-L5) | Current Context Diagram · Use Case Diagram containing UC-15 · Screen List & Screen Transition (`§4 ReFeed Staff`) · Screen Specs [`S-F06-01`](../screens/screen-spec-S-F06-01.md), [`S-F00-01`](../screens/screen-spec-S-F00-01.md), [`S-F02-01`](../screens/screen-spec-S-F02-01.md), [`S-F06-02`](../screens/screen-spec-S-F06-02.md) · W1 rows `FR-06-01` (`FR-06-01-FE`, `FR-06-01-BE`) |
| Trigger | An authenticated ReFeed Staff member opens the Operations and Compliance Monitoring staff home (`S-F06-01`) after signing in (`S-F00-01`) or returning from a sub-screen (`S-F02-01`, `S-F06-02`). |
| Preconditions | 1. The user is authenticated with the `ReFeed Staff` role (`FR-06-04` verified on `S-F00-01`).<br>2. Operational and compliance records (suppliers, pickups, collections, transactions, and discrepancy alerts) exist in the system, or an empty shift state is ready to render. |
| Success end state | The operational KPI and compliance status summary (`FR-06-01`) is retrieved and displayed on `S-F06-01`, and the staff member either refreshes the view or proceeds to `S-F02-01` (`UC-05`), `S-F06-02` (`UC-16`), or signs out to `S-F00-01`. |
| Failure end state(s) | If live metric refresh fails due to network loss, `S-F06-01` preserves the last cached KPI snapshot with an offline warning banner and retry action (`SR-004`). |
| FRs covered | `FR-06-01` (W4 effective priority: `Should` for consolidated KPI view `FR-06-01`; `Must` for role gate `FR-06-04` and staff home navigation shell `S-F06-01`; `Won't` for deferred supply-chain trace `FR-04-11`) |
| Business rules applied | Role-based access restriction (`FR-06-04`, `S-F06-01` `SR-001`), 24-hour overdue pending-dispatch highlighting (`SR-002`), warehouse receiving discrepancy alert surfacing from `FR-04-03` (`SR-003`), and offline cached-snapshot preservation (`SR-004`). |
| Version / status | v0.2 · Draft — 1-to-1 FR mapping aligned with `AD-UC-06` and W1 (`08e751f`) |
| Author | Nguyen Quang Minh | Group D |

## 1. Diagram

The activity uses two lanes from the project context: `ReFeed Staff` and `ReFeed System`. When an authorized staff member opens or manually refreshes `S-F06-01`, the system retrieves and displays the operational oversight summary across suppliers, pickups, collections, transactions, and compliance statuses (`FR-06-01`). After reviewing the KPIs and alerts, the staff member can either trigger a refresh loop through merge node `m1` or navigate to `S-F02-01`, `S-F06-02`, or sign out to `S-F00-01`.

```mermaid
swimlane-beta TB
  subgraph ACT["ReFeed Staff"]
    start@{ shape: sm-circ }
    m1{" "}
    a1("Open or refresh Operations and Compliance Monitoring screen")
    a2("Review operational KPIs, compliance alerts and task shortcuts")
    d1{" "}
  end

  subgraph SYS["ReFeed System"]
    s1("Retrieve and display operational and compliance status summary (FR-06-01)")
    stop1@{ shape: fr-circ }
  end

  start --> m1 --> a1 --> s1 --> a2
  a2 -->|Next staff action?| d1
  d1 -->|"[Refresh metrics]"| m1
  d1 -->|"[Proceed to S-F02-01 / S-F06-02 or sign out to S-F00-01]"| stop1
```

### Reading notes

- `s1` maps **1-to-1** to `FR-06-01` (covering both backend aggregation `FR-06-01-BE` and frontend rendering `FR-06-01-FE` on `S-F06-01`), avoiding duplicate FR labels across multiple system nodes.
- Screen-level rendering states defined in `S-F06-01` §4 (`Default` live KPIs, `Empty` shift state, `Loading` skeletons, `Error` offline cached snapshot at `10:12`, and `Success` sync confirmation) are handled within `s1` rather than modeled as separate business activities, matching `AD-UC-06` conventions.
- `d1` captures the staff member's next action after reviewing `S-F06-01`. Choosing **Refresh metrics** (via `"Làm mới dữ liệu"` in Empty state or `"Thử lại"` in Error state) loops back through merge node `m1` to `a1`; tapping `"Lập tuyến điều phối"` / Pending dispatch (`S-F02-01`), `"Xem báo cáo"` / Compliance alerts (`S-F06-02`), or `"Sign out"` (`S-F00-01`) ends `UC-15` at `stop1`.
- In-screen overlays on `S-F06-01` (System notifications popover `#2` and Pending signatures preview `#7`) remain within `a2` without triggering a separate screen transition or use-case exit.
- `m1` merges the initial screen open (`start`) and manual refresh retries (`d1 [Refresh metrics]`). It is a merge node, not a decision.

## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| `m1` | Merge | Consolidate initial screen open and manual metric refresh | Control-flow merge; no separate FR |
| `a1` | Actor action | Open or refresh Operations and Compliance Monitoring screen | UC-15 / `FR-06-01-FE` (`S-F06-01`) |
| `s1` | Action | Retrieve and display operational and compliance status summary | `FR-06-01` (`FR-06-01-BE`, `FR-06-01-FE`) |
| `a2` | Actor action | Review operational KPIs, compliance alerts and task shortcuts | UC-15 / `FR-06-01-FE` (`S-F06-01`) |
| `d1` | Decision | Next staff action? | `S-F06-01` §5 navigation & refresh interactions |
| `stop1` | Activity final | Staff proceeds to `S-F02-01`, `S-F06-02`, or signs out to `S-F00-01` | UC-15 activity end |

## 3. Branches and acceptance tests

| Branch | Given | When | Then |
|---|---|---|---|
| `d1` `[Refresh metrics]` (online) | ReFeed Staff `Trần Ngọc D` (`RF-004`, `admin.hanoi@example.vn`) is on `S-F06-01` (`Empty` or `Error` state) with active network connectivity at `10:32` on `25/09/2026`. | `RF-004` taps `"Làm mới dữ liệu"` (`#13`) or `"Thử lại"` (`#15`). | Flow loops via `m1` → `a1` → `s1` (`FR-06-01`), displaying updated KPIs (`715,0 kg` / `20 lượt thu gom (+2 mới)`, `14` pending dispatch with `5 yêu cầu chờ quá 24 giờ` warning, `4` pending signatures with `Mã mới: COL-00893`, `1` compliance alert `Lệch cân đối soát`) (`a2`). |
| `d1` `[Refresh metrics]` (offline) | `RF-004` previously loaded metrics at `10:12` (`640,5 kg`, `12` pending dispatch, `3` pending signatures, `1` compliance alert) and network connectivity is lost during refresh. | `RF-004` triggers a refresh (`a1` → `s1`). | `S-F06-01` displays the offline warning banner `"Không cập nhật được chỉ số vận hành — Mất kết nối mạng. Đang hiển thị dữ liệu lúc 10:12. Thử lại"` while preserving the cached 2×2 KPI grid (`a2`). |
| `d1` `[Proceed to S-F02-01 / S-F06-02 or sign out to S-F00-01]` | `RF-004` has reviewed the operational KPIs and alerts on `S-F06-01` (`a2`). | `RF-004` taps `"Lập tuyến điều phối"` (`#10`) / Pending dispatch (`#6`), `"Xem báo cáo"` (`#11`) / Compliance alerts (`#8`), or `"Sign out"` (`#1`). | `UC-15` terminates at `stop1` and transitions to `S-F02-01` (`UC-05`), `S-F06-02` (`UC-16`), or `S-F00-01`, respectively. |

## 4. Object states used

| Object | States in this diagram | Full state list (all diagrams) |
|---|---|---|
| Operational KPI Snapshot | `Loaded` (live); `Cached` (offline fallback); `Empty` (no shift activity) | UI/view-model snapshot states defined in `S-F06-01` §4 (`Default`, `Empty`, `Loading`, `Error`, `Success`). |
| Pickup / Collection / Discrepancy Alert (aggregated counts) | Read-only aggregate counts (`Requested` pending dispatch, unsigned `Completed` handovers, `FR-04-03` discrepancy alerts) | `Requested`, `Driver Assigned`, `Arrived`, `Cancelled`, `Completed`, `Received`, `Verified_At_Warehouse` (mutated in `UC-03`–`UC-10`, read-only in `UC-15`). |

## 5. Screens touched

| Actor action | Screen ID |
|---|---|
| Open or refresh Operations and Compliance Monitoring screen (`a1`); review operational KPIs, compliance alerts and task shortcuts (`a2`); select next action (`d1`) | `S-F06-01` (Operations and compliance monitoring (staff home); entered after authentication on `S-F00-01` or return from `S-F02-01` / `S-F06-02`; hands off to `S-F02-01`, `S-F06-02`, or `S-F00-01`) |

## 6. Open questions

| # | Question | Blocking? | Default applied |
|---|---|---|---|
| 1 | Confirm the exact set of operational KPI fields, status filters, and overdue thresholds (such as the 24-hour pending-dispatch warning) required for `FR-06-01`, which W1 flags as `EARS precise? = No` (tracked in W3 C8 and W5 Open Question #4). | Yes for `FR-06-01` acceptance (non-blocking for Release 1 `Must` baseline, as W4 classifies `FR-06-01` as `Should`) | Render the four KPI/shortcut tiles (`today_collected_kg`, `pending_dispatch_count`, `pending_signature_count`, `compliance_alert_count`) specified in `S-F06-01`. |
| 2 | Should `S-F06-01` auto-poll for new operational metrics every 60 seconds while in the foreground, or only fetch on screen focus and explicit `"Làm mới dữ liệu"` / `"Thử lại"` taps (`S-F06-01` §9 Open Question #2)? | No for this draft | Fetch on screen focus and explicit manual refresh (`d1 [Refresh metrics]`). |
| 3 | In `S-F02-01` §9 Open Question #2, tapping Back or `"Về trang chủ"` returns to `"Staff main menu"` (which has no separate Screen ID in the Screen List, whereas `S-F06-01` is named `Operations and compliance monitoring (staff home)`). Confirm that `"Staff main menu"` and `S-F06-01` are the same destination. | Yes for final navigation mapping | Treat `S-F06-01` as the unified ReFeed Staff home screen per `S-F00-01` ("Success by role" → `S-F06-01`) and `S-F06-01`. |

## 7. Verification log

| Check | Result | By | Date |
|---|---|---|---|
| Renders on mermaid.live (Mermaid 11.16+ for `swimlane-beta`) | Pass by inspection | Group D | 2026-11-29 |
| Every decision has guards on all outgoing flows, with no intended overlap or gap | Pass by inspection (`d1`) | Group D | 2026-11-29 |
| No action has two incoming flows; merge nodes are used for loops | Pass by inspection (`m1` merges `start` and `d1 [Refresh metrics]`) | Group D | 2026-11-29 |
| Every fork has a matching join | N/A — no fork used | Group D | 2026-11-29 |
| Every system action cites an FR | Pass — `s1` cites `FR-06-01` (1-to-1, no duplicate FR labels) | Group D | 2026-11-29 |
| Every FR of this use case appears in the diagram | Pass (1 of 1 UC-15 row in W1: `FR-06-01`; `FR-06-04` is enforced as a precondition; `FR-04-11` is deferred `Won't` in W4) | Group D | 2026-11-29 |
| Lane names match the Context Diagram and use-case actors | Pass — `ReFeed Staff` and `ReFeed System` match the Context Diagram and W0 | Group D | 2026-11-29 |
| Related sequence diagram uses the same names and FR IDs; its alternative fragments appear here as decisions | N/A — `SD-UC-15` is not in the active sequence diagram set; `AD-UC-15` aligns directly with `S-F06-01` §4–§5 and W1 `FR-06-01` | Group D | 2026-11-29 |
| AI critic prompt run; findings resolved or logged | Pass — open items logged in Section 6 | Group D | 2026-11-29 |
