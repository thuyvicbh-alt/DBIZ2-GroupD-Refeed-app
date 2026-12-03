# Activity Diagram: AD-UC-10 Receive and verify collected UCO at warehouse

| Field | Value |
|---|---|
| AD ID | AD-UC-10 |
| Use case | UC-10 Receive and verify collected UCO at warehouse |
| Feature | F-04 Warehouse & Traceability |
| Primary actor | Warehouse Staff |
| Lanes | Warehouse Staff · ReFeed system |
| Inputs (L3-L5) | Context Diagram v2 (Warehouse Staff) · Use Case Diagram v2 · Sequence: SD-UC-10 · Architecture v2 · W1 rows FR-04-01 to FR-04-05 |
| Trigger | Collected Used Cooking Oil (UCO) batch arrives at the warehouse for receiving and verification |
| Preconditions | The UCO collection transaction has been recorded and signed in the system. |
| Success end state | The received quantity is recorded, verified against collection records, and status is updated to Received while keeping the signed transaction amount unchanged. |
| Failure end state | N/A (Discrepancies log an internal alert for reconciliation without halting receiving). |
| FRs covered | FR-04-01, FR-04-02, FR-04-03, FR-04-04, FR-04-05 |
| Business rules applied | BR-04 |
| Version / status | v0.1 · Reviewed |
| Author | Vu Quynh Tho |

## 1. Diagram

```mermaid
swimlane-beta LR
  subgraph WHS["Warehouse Staff"]
    start@{ shape: sm-circ }
    a1("Initiate warehouse receiving for collected UCO")
    a2("Review verification and discrepancy result")
    stop1@{ shape: fr-circ }
  end
  subgraph SYS["ReFeed system"]
    s1("Record received quantity (FR-04-01)")
    s2("Compare received quantity with collection record (FR-04-02)")
    d1{" "}
    s3("Log discrepancy alert for internal reconciliation (FR-04-03)")
    m1{" "}
    s4("Keep signed transaction amount unchanged (FR-04-04)")
    s5("Update collection status to Received (FR-04-05)")
  end
  start --> a1 --> s1 --> s2 --> d1
  d1 -->|"[difference exceeds tolerance limit]"| s3 --> m1
  d1 -->|"[within tolerance limit]"| m1
  m1 --> s4 --> s5 --> a2 --> stop1
```
Reading notes:

- Discrepancy alerts trigger only when the difference between recorded collection volume and actual received volume exceeds the predefined tolerance threshold.
- The signed transaction amount is explicitly preserved unchanged regardless of receiving quantity differences to ensure financial integrity.

## 2. Node trace

Every action in the system lane cites a requirement. Every decision cites the rule or requirement that decides it.

| Node | Kind | Text | Traces to |
|---|---|---|---|
| s1 | Action | Record received quantity | FR-04-01 |
| s2 | Action | Compare received quantity with collection record | FR-04-02 |
| d1 | Decision | Difference exceeds tolerance limit? | FR-04-02, BR-04-01 |
| s3 | Action | Log discrepancy alert for internal reconciliation | FR-04-03, BR-04-01 |
| s4 | Action | Keep signed transaction amount unchanged | FR-04-04, BR-04-01 |
| s5 | Action | Update collection status to Received | FR-04-05 |

## 3. Branches and acceptance tests

One row per outgoing branch of every decision. DBIZ3 turns each row into at least one test.

| Branch | Given | When | Then |
|---|---|---|---|
| d1 [difference exceeds tolerance limit] | Collection volume is 100L, received volume is 85L (tolerance 5%) | Received quantity is entered and verified | System logs a discrepancy alert for reconciliation, keeps original signed amount unchanged, and updates status to Received |
| d1 [within tolerance limit] | Collection volume is 100L, received volume is 99L (tolerance 5%) | Received quantity is entered and verified | System updates status to Received without logging a discrepancy alert, keeping original signed amount unchanged |

## 4. Object states used

| Object | States that appear in this diagram | Full state list (all diagrams) |
|---|---|---|
| Collection | Received | Scheduled, Collected, Received, Reconciled |

These state names become the allowed values of `collection.status` in the DBIZ3 data model. Keep the spelling identical everywhere.

## 5. Screens touched

| Warehouse Staff action | Screen ID |
|---|---|
| Initiate warehouse receiving for collected UCO | SCR-WHS-01 |
| Review verification and discrepancy result | SCR-WHS-02 |

## 6. Open questions

| # | Question | Blocking? | Default applied |
|---|---|---|---|
| 1 | None | No | All conditions and rules are covered by BR-04-01 and FR-04-01 to FR-04-05. |

## 7. Verification log

| Check | Result | By | Date |
|---|---|---|---|
| Renders on mermaid.live | Pass | Group D | 2026-10-27 |
| Every decision has guards on all outgoing flows | Pass | Group D | 2026-10-27 |
| Every fork has a matching join | Pass | Group D | 2026-10-27 |
| Every system action cites an FR | Pass | Group D | 2026-10-27 |
| Every FR of UC-10 appears in the diagram | Pass (5 of 5) | Group D | 2026-10-27 |
| Lane names match the Context Diagram | Pass | Group D | 2026-10-27 |
| AI critic prompt run, findings resolved or logged | Pass | Group D | 2026-10-27 |
