# AD-UC-07: Input Handover Information

| Field | Value |
| --- | --- |
| AD ID | AD-UC-07 |
| Use case | UC-07 Input Handover Information |
| Feature | F-02 |
| Primary actor | Driver / Collector |
| Lanes | Driver / Collector · ReFeed System |
| Inputs (L3-L5) | Context Diagram · Use Case Diagram · W1 rows `FR-02-14` to `FR-02-18` (`FR-02-14-FE`, `FR-02-14-BE`, `FR-02-15-BE`, `FR-02-16-BE`, `FR-02-17-FE`, `FR-02-17-BE`, `FR-02-18-FE`, `FR-02-18-BE`) |
| Trigger | The driver / collector submits or updates UCO handover information. |
| Preconditions | The authorized driver has saved the collection details for the assigned pickup in UC-06. S-F02-05 reuses that collection's actual quantity and evidence. |
| Success end state | The handover information is validated and stored (`FR-02-15`), transaction amount is calculated (`FR-02-16`), and a draft agreement is generated and displayed (`FR-02-17`). |
| Failure end state | The submission is rejected without saving a handover record; the driver is prompted to correct invalid input (`FR-02-18`). |
| FRs covered | `FR-02-14`, `FR-02-15`, `FR-02-16`, `FR-02-17`, `FR-02-18` (`FR-02-14-FE`, `FR-02-14-BE`, `FR-02-15-BE`, `FR-02-16-BE`, `FR-02-17-FE`, `FR-02-17-BE`, `FR-02-18-FE`, `FR-02-18-BE`) |
| Business rules applied | Handover validation rule (`FR-02-14`, `FR-02-18`): actual quantity, handover time, and required evidence must be valid before persistence. Transaction pricing rule (`FR-02-16`): amount is calculated from actual quantity, base price, and the supplier's current loyalty bonus rate. |
| Version / status | v1.1 · Aligned with W1 Function List |
| Author | ReFeed Group D |

## 1. Diagram

Notation follows the DBIZ2 activity profile (`mermaid-activity-patterns.md`). Rendered with `swimlane-beta`. Every action node maps 1-to-1 to a distinct L3 work item in W1 (`-FE` for Driver / Collector actions, `-BE` for System actions); control nodes (`start1`, `m1`, `d1`, `stop1`) do not add functions.

```mermaid
swimlane-beta TB
  subgraph DVR["Driver / Collector"]
    start1@{ shape: sm-circ }
    a1("Review saved collection and submit handover (FR-02-14-FE)")
    a6("See rejection prompt & correct invalid information (FR-02-18-FE)")
    a8("View generated draft handover agreement (FR-02-17-FE)")
  end
  subgraph SYS["ReFeed System"]
    m1{" "}
    a2("Validate actual quantity, handover time, and evidence (FR-02-14-BE)")
    d1{"Is information valid?"}
    a3("Store handover record against assigned pickup (FR-02-15-BE)")
    a4("Calculate transaction amount (FR-02-16-BE)")
    a5("Generate draft agreement (FR-02-17-BE)")
    a7("Reject and prompt for correction (FR-02-18-BE)")
    stop1@{ shape: fr-circ }
  end

  start1 --> a1 --> m1
  m1 --> a2 --> d1
  d1 -->|"[Valid]"| a3 --> a4 --> a5 --> a8 --> stop1
  d1 -->|"[Invalid]"| a7 --> a6 --> m1
```

## 2. Node trace

Every action node cites a unique W1 L3 Function List ID. Control nodes (`start1`, `m1`, `d1`, `stop1`) govern control flow only and do not add functions.

| Node | Kind | Text | Traces to |
| --- | --- | --- | --- |
| `a1` | Actor action | Review the saved collection and submit handover | `FR-02-14-FE` |
| `m1` | Merge | Merge initial submission and correction loop | Control flow (no separate FR) |
| `a2` | Action | Validate actual quantity, handover time, and evidence | `FR-02-14-BE` |
| `d1` | Decision | Is information valid? | `FR-02-14` / `FR-02-18` (validation rule) |
| `a3` | Action | Store handover record against assigned pickup | `FR-02-15-BE` |
| `a4` | Action | Calculate transaction amount | `FR-02-16-BE` |
| `a5` | Action | Generate draft agreement | `FR-02-17-BE` |
| `a8` | Actor action | View generated draft handover agreement | `FR-02-17-FE` |
| `a7` | Action | Reject and prompt for correction | `FR-02-18-BE` |
| `a6` | Actor action | See rejection prompt & correct invalid information | `FR-02-18-FE` |

## 3. Branches and acceptance tests

One row per outgoing branch of every decision. DBIZ3 turns each row into at least one test.

| Branch | Given | When | Then |
| --- | --- | --- | --- |
| `d1` `[Valid]` | UC-06 saved 32.5 kg for the assigned pickup. Handover time and required evidence are valid. | The driver submits the handover form. | Store the handover, calculate the amount under BR-05 and provide the unsigned draft for UC-08. |
| `d1` `[Invalid]` | The saved collection quantity is missing or mandatory evidence fails validation. | The driver submits the handover form. | Reject the handover without storing it and show what needs correction. Correct collection data on S-F02-04 before resubmitting. |

## 4. Object states used

| Object | States that appear in this diagram | Full state list (all diagrams) |
| --- | --- | --- |
| Handover Record | Validated, Draft | Draft, Validated, Rejected |

These state names become the allowed values of `handover.status` in the DBIZ3 data model. Keep the spelling identical everywhere.

## 5. Screens touched

Filled in during Lesson 8, from the Screen List.

| Driver / Collector action | Screen ID |
| --- | --- |
| Review saved collection and submit handover (`FR-02-14-FE`) | S-F02-05 (handover form, entered from S-F02-04) |
| See rejection feedback and correct invalid information (`FR-02-18-FE`) | S-F02-05 (Error). Use S-F02-04 to correct collection data when needed. |
| View generated draft handover agreement (`FR-02-17-FE`) | S-F02-05 (draft agreement) |

## 6. Open questions

| # | Question | Blocking? | Default applied |
| --- | --- | --- | --- |
| 1 | Which photo or GPS evidence is mandatory for FR-02-14, and what validation rules apply? | Yes for final acceptance | Reuse saved UC-06 evidence. S-F02-05 can add a photo. Mandatory cases and file limits still need approval. |

## 7. Verification log

| Check | Result | By | Date |
| --- | --- | --- | --- |
| Mermaid rendering | Rendered to valid SVG with Mermaid CLI 11.16.0 / Mermaid 11.17.2. | Automated check | 2026-12-07 |
| Every decision has guards on all outgoing flows | Pass | — | — |
| Every fork has a matching join | N/A (no forks) | — | — |
| Every action node cites a unique W1 Function ID | Pass (8 of 8 L3 items: `FR-02-14-FE` to `FR-02-18-BE`) | — | — |
| Every FR of UC-07 appears in the diagram | Pass (5 of 5 L2; 8 of 8 L3) | — | — |
| Lane names match the use case and Context Diagram | Driver / Collector · ReFeed System | — | — |
| AI critic prompt run, findings resolved or logged | Pass, 1 finding → open question 1 | — | — |
