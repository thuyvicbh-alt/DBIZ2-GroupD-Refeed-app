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
| Business rules applied | BR-06 for receiving and BR-07 for downstream eligibility. |
| Version / status | v0.1 · Reviewed |
| Author | Vu Quynh Tho - 2411560045 |

## 1. Diagram

```mermaid
swimlane-beta TB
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
| d1 | Decision | Difference exceeds tolerance limit? | FR-04-02, BR-06 |
| s3 | Action | Log discrepancy alert for internal reconciliation | FR-04-03, BR-06 |
| s4 | Action | Keep signed transaction amount unchanged | FR-04-04, BR-06 |
| s5 | Action | Update collection status to Received | FR-04-05 |

## 3. Branches and acceptance tests

One row per outgoing branch of every decision. DBIZ3 turns each row into at least one test.

| Branch | Given | When | Then |
|---|---|---|---|
| d1 [difference exceeds tolerance limit] | COL-00891 was signed for 32.5 kg and staff enter 28.0 kg. The fixture uses a configured tolerance of 2%. | Staff confirm receiving. | Record Received, keep the signed amount unchanged, and log a discrepancy. The collection stays ineligible under BR-07 while the alert is unresolved. |
| d1 [within tolerance limit] | COL-00891 was signed for 32.5 kg and staff enter 32.3 kg with the same 2% fixture. | Staff confirm receiving. | Record Received and keep the signed amount unchanged. With no unresolved discrepancy, the collection qualifies under the current BR-07 rule. |

## 4. Object states used

| Object | States that appear in this diagram | Full state list (all diagrams) |
|---|---|---|
| Collection | `Received` | FR-04-05 records physical receipt. BR-07 also checks whether a discrepancy remains open before the collection counts as verified. |

## 5. Screens touched

| Warehouse Staff action | Screen ID |
|---|---|
| Open receiving from the warehouse home and enter the received quantity | S-F00-03 → S-F04-01 |
| Review the comparison, confirmation or discrepancy result | S-F04-01 |

## 6. Open questions

| # | Question | Blocking? | Default applied |
|---|---|---|---|
| 1 | What tolerance and discrepancy resolution process will ReFeed approve? | Yes for final warehouse acceptance | Apply the configured tolerance. The examples use 2%. Under the current BR-07 design, an open discrepancy makes a Received collection ineligible for verified reporting and batching until it is resolved. |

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
