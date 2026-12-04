# Activity Diagram: AD-UC-08 Confirm and sign a UCO transaction

| Field | Value |
|---|---|
| AD ID | `AD-UC-08` |
| Use case | `UC-08 Confirm and sign a UCO transaction` |
| Feature | `F-03 UCO Transaction` |
| Primary actor | Supplier |
| Lanes | Supplier · ReFeed System |
| Inputs (L3-L5) | [Context Diagram v2.1](../context/context-diagram.md) · [Use Case Diagram v2](../use-case/use-case-diagram.md), UC-08 in [W0](../function-list/w0-scope.md) · [SD-UC-08](../use-case/SD-UC-08.md) · [Architecture v1](../architecture/architecture.md), SyR-04 / ADR-001 / ADR-003 · [W1](../function-list/w1-function-list.md) L2/L3 FR-03-01–FR-03-10 · [S-F03-01](../external-design/screens/screen-spec-S-F03-01.md) |
| Repository baseline | GitHub main at [3fead6e](https://github.com/thuyvicbh-alt/DBIZ2-GroupD-Refeed-app/commit/3fead6e707f5e4c01d313834b66c3c262fb095eb), reviewed 2026-12-04. |
| Trigger | Supplier opens transaction review from the draft-ready notification, the S-F00-02 awaiting-signature banner, or the S-F05-01 pending-transaction banner. |
| Preconditions | Supplier is signed in with permission to review and sign their own transactions. The signing path requires an owned unsigned draft from UC-07 with stored handover details and calculated amount. Draft availability is checked after entry. |
| Success end state | Reviewed agreement hash and amount locked, electronic signature and signing time stored, linked pickup Completed; signed result triggers the existing UC-12 continuation. |
| Failure end state(s) | No owned unsigned draft: empty state without signing. Leave without confirming: transaction stays unsigned. Invalid input or failed signing: correction/retry remains available; no lock, saved signature, pickup completion or balance credit from the failed attempt. |
| FRs covered | FR-03-01–FR-03-10: ten system actions, each with the exact current W1 L2 name and one FR. |
| Business rules applied | [W0 BR-05](../function-list/w0-scope.md#business-rules) governs the handover amount and the lock on signature. BR-08 applies to the signed-result handoff to UC-12. S-F03-01 SR-001–SR-009 define screen access, signing controls and feedback. |
| Version / status | v1.6 · Draft · aligned with W0/W1 and S-F03-01 |
| Author | Codex · draft for Group D review |

## 1. Diagram

Black-box activity: one Supplier lane and one ReFeed System lane. Supplier is the W0 use-case
actor corresponding to the Context Diagram's UCO Suppliers; the system name matches Context.
No portal, service, database, bank or warehouse lane is added to this use case.

```mermaid
swimlane-beta TB
  subgraph ACT["Supplier"]
    start@{ shape: sm-circ }
    a1("Open transaction awaiting signature")
    a2("Review recorded handover and amount")
    d2{"Proceed with signing?"}
    a3("Provide electronic signature and confirm signing")
    a4("View signing confirmation")
    stop1@{ shape: fr-circ }
  end
  subgraph SYS["ReFeed System"]
    s1("Retrieve supplier draft agreement (FR-03-01)")
    d1{"Owned unsigned draft available?"}
    s2("Display handover and calculated amount (FR-03-02)")
    s3("Display no transaction awaiting signature (FR-03-03)")
    m1{" "}
    s4("Validate signature and confirmation (FR-03-04)")
    d3{"Signing input valid?"}
    s5("Return signing validation feedback (FR-03-05)")
    s6("Lock agreement and calculated amount (FR-03-06)")
    s7("Store electronic signature (FR-03-07)")
    s8("Mark pickup as Completed (FR-03-08)")
    d4{"Signing successful?"}
    s9("Return signing failure and prompt retry (FR-03-09)")
    o1["Pickup [Completed]"]
    s10("Display signing success (FR-03-10)")
  end
  start --> a1 --> s1 --> d1
  d1 -->|"[no]"| s3 --> stop1
  d1 -->|"[yes]"| s2 --> m1
  m1 --> a2 --> d2
  d2 -->|"[no]"| stop1
  d2 -->|"[yes]"| a3 --> s4 --> d3
  d3 -->|"[no]"| s5 --> m1
  d3 -->|"[yes]"| s6 --> s7 --> s8 --> d4
  d4 -->|"[no]"| s9 --> m1
  d4 -->|"[yes]"| o1 --> s10 --> a4 --> stop1
```

Reading notes:

- m1 merges initial review and both retries. After feedback Supplier can review/correct and
  continue, or leave unsigned through d2 [no]. Cancelling the signing modal stays in review and
  submits nothing; modal details remain in section 5 rather than additional activity nodes.
- s6–s8 are one signing operation. Under BR-05, a successful electronic signature locks the
  reviewed document hash together with the handover amount. d4 [no] leaves all three
  changes unapplied; o1 appears only on success. The SD describes interactions, not additional rollback functions.
- A successful signature triggers UC-12 balance/volume and conditional tier/bonus processing under BR-08. Its actions stay
  in UC-12. Receipt retrieval stays UC-09; warehouse receiving stays UC-10. The success screen's
  balance-credit text depends on UC-12, as explained in section 6 question 3.

## 2. Node trace

| Node | Kind | Text | Traces to |
|---|---|---|---|
| start, a1 | Initial, actor action | Open transaction awaiting signature | S-F03-01 entry from the draft-ready notification, S-F00-02 or S-F05-01 |
| s1 | Action | Retrieve supplier draft agreement | FR-03-01; S-F03-01 SR-001; W1 FE/BE ownership-filtered retrieval |
| d1 | Decision | Owned unsigned draft available? | FR-03-01/03; missing, already signed or other-supplier transaction exposes no draft |
| s2 | Action | Display handover and calculated amount | FR-03-02; BR-05; S-F03-01 SR-002; UC-07 pricing snapshot |
| s3 | Action | Display no transaction awaiting signature | FR-03-03; S-F03-01 empty state and history navigation |
| m1 | Merge | Initial review or correction/retry | Alternative flows from s2, s5 and s9; no additional FR |
| a2 | Actor action | Review recorded handover and amount | FR-03-02; BR-05; S-F03-01 Default |
| d2 | Decision | Proceed with signing? | Supplier choice; FR-03-04; S-F03-01 Back and confirmation-modal interactions |
| a3 | Actor action | Provide electronic signature and confirm signing | FR-03-04-FE; S-F03-01 signature pad, checkbox and sign action in the modal |
| s4 | Action | Validate signature and confirmation | FR-03-04; S-F03-01 §5 #1–5 and SR-003/004. The client checks for a nonempty signature and a ticked checkbox before opening the modal. The service validates the submitted inputs. |
| d3 | Decision | Signing input valid? | FR-03-04/05; UI prerequisites also checked by BE |
| s5 | Action | Return signing validation feedback | FR-03-05; S-F03-01 §5 #5 and §7. Missing input keeps confirmation disabled or returns correction feedback when caught on submission. No signing writes occur. |
| s6 | Action | Lock agreement and calculated amount | FR-03-06; BR-05; S-F03-01 SR-005/008; reviewed document hash and amount |
| s7 | Action | Store electronic signature | FR-03-07; S-F03-01 signature and signing-time fields |
| s8 | Action | Mark pickup as Completed | FR-03-08; only after successful agreement/signature storage |
| d4 | Decision | Signing successful? | FR-03-06–FR-03-09; S-F03-01 SR-007; signing result, not warehouse verification |
| s9 | Action | Return signing failure and prompt retry | FR-03-09; unsigned/unlocked agreement and previous pickup/balance retained |
| o1 | Object node | Pickup [Completed] | FR-03-08; exact pickup state, distinct from collection Received |
| s10 | Action | Display signing success | FR-03-10; S-F03-01 §4 Success and §5 #7–8. Show the signing summary, locked signature, signing time and receipt/home actions. BR-08 governs the UC-12 continuation. The credit confirmation reflects the FR-05-03 result. |
| a4, stop1 | Actor action, activity final | View signing confirmation or end the attempt | S-F03-01 success and its receipt/home actions; empty and exit also end the current attempt |

FR-06-04 is the shared role-permission boundary, not an additional F-03 action. Retrieval
and signing are restricted to the authenticated supplier's own transaction. UC-08 adds no
driver signature, warehouse approval or dispute/rejection function.

## 3. Branches and acceptance tests

These are documentation acceptance scenarios, not executed application tests. Dates and
transaction values are design fixtures, not the date of this revision.

| Branch | Given | When | Then |
|---|---|---|---|
| d1 [no] | SUP-00125 has no unsigned draft, COL-00891 is already signed, or the requested draft belongs to another supplier. | Supplier opens transaction review. | Show “Không có giao dịch nào chờ ký”; expose no other supplier's transaction; no signing writes or balance change; history link opens S-F05-01. |
| d1 [yes] | UC-07 prepared PK-00125 / COL-00891 for SUP-00125 with 32.5 kg, base price 10,000 VND/kg and handover-time bonus 300 VND/kg. | Supplier opens owned unsigned draft. | Show handover details, applied price 10,300 VND/kg and total 334,750 VND read-only. BR-05 gives 325,000 VND base plus 9,750 VND loyalty bonus; display the stored amount even if the supplier’s tier changes. |
| d2 [no] | Supplier reviews COL-00891, initially or after failed/invalid attempt. | Supplier leaves without authorizing signing. | Retain unsigned agreement and previous pickup/balance. Modal “Quay lại” alone closes modal, saves nothing and leaves review available; screen Back returns to S-F00-02. |
| d2 [yes] | Supplier accepts recorded 32.5 kg and 334,750 VND. | Supplier draws a signature, ticks the checkbox, taps “Xác nhận thông tin” and chooses “Ký và khóa biên bản” in the modal. | The modal shows 334.750 đ. Its final action submits the signature and explicit confirmation and shows a loading state on S-F03-01. |
| d3 [no] | Submission has empty signature or missing confirmation, including a request bypassing UI enablement. | BE validates signing input. | Return correction feedback; no lock, signature, pickup completion or UC-12 credit. Supplier may correct or leave through m1/d2. |
| d3 [yes] | Owned draft has nonempty submitted signature and explicit confirmation. | BE validates signing input. | Continue with reviewed hash/amount; store signature/time and complete linked pickup as one signing operation. |
| d4 [no] | A signing write for COL-00891 fails. | System returns signing failure. | Leave the agreement unsigned and unlocked, save no signature, retain the previous pickup and balance, and trigger no UC-12 credit. Show “Chưa ký được giao dịch” with the amount card retained and checkbox still ticked. Clear the signature and disable confirmation until the supplier redraws it. |
| d4 [yes] | Agreement, signature and pickup updates for COL-00891 all succeed. | System returns signed result. | Lock 334,750 VND with agreement hash, store signature/time and set PK-00125 to Completed. Trigger UC-12 using locked 325,000 VND base + 9,750 VND bonus and 32.5 kg. Show locked signature, signing time and amount with receipt/home navigation; credit text reflects UC-12 result. |

Additional boundary checks:

| Scenario | Expected result |
|---|---|
| Clear signature / untick checkbox | Either missing input disables “Xác nhận thông tin”. The supplier can complete the missing input and open the confirmation modal again. |
| Cancel confirmation modal | “Quay lại” closes the modal and returns to review on S-F03-01 without submitting a signature. |
| Inspect signed agreement | Signature locked, “Xóa / Ký lại” unavailable, amount read-only. Opening signed transaction as a new signing request yields no eligible unsigned draft. |
| Follow latest home/wallet sample | Opening balance 262,650 VND and volume 25.5 kg plus COL-00891 gives 597,400 VND and 58.0 kg before any separate tier-upgrade bonus. Keep transaction's 300 VND/kg even if next tier uses 400 VND/kg. Thresholds/upgrade-bonus amounts remain unconfirmed. |
| Inspect payout and warehouse statuses | Balance credit does not assert a bank payment was received. UC-12 owns payout information; UC-10 owns warehouse receiving. Warehouse discrepancy cannot change 334,750 VND or payout balance. |
| Choose receipt, home or empty-state history | Success receipt → S-F03-02 (UC-09); home/Back → S-F00-02; empty-state history → S-F05-01 (UC-12). Modal stays on S-F03-01. |

## 4. Object states used

| Object | States in this diagram | Shared-state reference |
|---|---|---|
| Pickup | `Completed` | Current W1 / ui-conventions also use Requested, Driver Assigned, Arrived, Cancelled. UC-08 emits only Completed. “Updated / Cancelled” in AD-UC-04 does not redefine a pickup enum here. |
| Agreement / signature | Unsigned/unlocked before signing; locked with stored signature/time after success (descriptive, no new enum) | S-F03-01 SR-005/007/008. “Chờ ký” describes the draft, not a new pickup status. |

Collection Received belongs to UC-10; later warehouse verification belongs to F-04.
Neither is assigned by UC-08. W3 D-08 / W5 question 5 still track the warehouse-state gap.

## 5. Screens touched

The entry points, states and actions below follow [S-F03-01 on GitHub main at 3fead6e](https://github.com/thuyvicbh-alt/DBIZ2-GroupD-Refeed-app/blob/3fead6e707f5e4c01d313834b66c3c262fb095eb/docs/external-design/screens/screen-spec-S-F03-01.md). The # references are interaction numbers in its §5.

| Screen state / action | Spec trace | AD mapping and expected behaviour |
|---|---|---|
| Open review | §1 Purpose | a1 → s1. Draft-ready notification after S-F02-05, S-F00-02 awaiting-signature banner, or S-F05-01 pending-transaction banner opens S-F03-01. Signed-out notification links pass through S-F00-01. |
| Loading | §4 Loading, §5 #5 | s1 fetches the draft with confirmation disabled. After the modal's final action, the screen shows loading while the signing request is processed, then feedback or confirmation. |
| Default | §4 Default, SR-001/002 | s2 → a2. Show the supplier's own handover and read-only quantity, base price, loyalty bonus, applied price and total. |
| Empty | §4 Empty, §5 #9 | d1 [no] → s3. Show “Không có giao dịch nào chờ ký” without an agreement, signature pad or signing footer. “Xem lịch sử giao dịch” opens S-F05-01. |
| Draw, clear or tick | §5 #1–3, SR-003, §7 FR-03-05 | a3 / s4. Draw a signature and tick the checkbox to enable “Xác nhận thông tin”. “Xóa / Ký lại” clears the signature and disables the button. Unticking also disables it. |
| Open, confirm or close signing modal | §5 #4–6, SR-004/005 | a3 → s4. “Xác nhận thông tin” opens “Xác nhận & ký điện tử” with the reviewed amount. “Ký và khóa biên bản” submits the signature and confirmation. “Quay lại” closes the overlay without signing and keeps review available on S-F03-01. |
| Validation feedback | §5 #5, §7 FR-03-05 | d3 [no] → s5. Show correction feedback for missing signature or confirmation. The supplier can correct the inputs and try again. |
| Signing error | §4 Error, §5 #5, SR-007 | d4 [no] → s9. The error banner identifies the signing failure. Keep the amount card and ticked checkbox, clear the signature, and disable confirmation until the supplier redraws it. See the layout discrepancy below. |
| Success / confirmation | §4 Success, §5 #5, #7–8, SR-005/006/008/009 | d4 [yes] → o1 → s10 → a4. Show “Đã ký giao dịch”, collection, quantity, signed amount, signing time, “Hoàn tất” and “Đã ký · đã khóa”. The sample credits +334.750 đ after UC-12 confirms the balance update. “Xem biên nhận” opens S-F03-02. “Về trang chủ” opens S-F00-02. |
| Screen Back | §5 #10 | d2 [no]. Return to S-F00-02 and keep the draft awaiting signature. |

The GitHub spec's §2 says the Error layout omits the agreement card and document note.
The [Error mockup](../external-design/screens/img/S-F03-01-error.png) shows the agreement card,
as does the local spec's §4. Both spec revisions agree on the retry behaviour in the table.
The AD records the layout discrepancy for S-F03-01; the position or visibility of the card
does not control any activity branch.

Formatting follows ui-conventions: `SUP-00125`, `PK-00125`, `COL-00891`; kg with one decimal
and decimal comma (`32,5 kg`), whole VND with thousands dots (`334.750 đ`), screen timestamps
`HH:mm · dd/MM/yyyy`. Status uses text/icon, not colour alone. Layout and colour-token
verification belong to screen specs, not this activity diagram.

## 6. Open questions

| # | Question | Blocking? | Default / remaining decision |
|---|---|---|---|
| 1 | Does Supplier sign on their own device or the driver's phone? | No | Existing S-F03-01 question 2: own device after draft-ready notification. Logical flow is device-independent. |
| 2 | What if Supplier disagrees with quantity or amount? | No | Existing S-F03-01 question 3: leave unsigned and contact ReFeed by phone. No W1 reject/dispute function is invented here. |
| 3 | How is a successful signature presented if UC-12 balance update is delayed or fails? | Yes for end-to-end failure acceptance, not UC-08 signing flow | S-F03-01 success says amount credited, while current UC-12 defines no failure path. ui-conventions retains delayed-balance banner but current S-F05-01 question 18 excludes it. Apply only documented successful continuation; credit text requires confirmed credit. Team must define recovery/feedback before implementation; do not turn committed signature into “unsigned” or ask Supplier to sign it again. |
| 4 | How are duplicate submissions, a draft already signed at submit time, or a lost response after committed signing handled? | Yes for implementation retry/concurrency acceptance | FR-03-01/03 exclude signed drafts and FR-03-09 defines failed operation as unchanged data, but no concurrency/idempotency or uncertain-result protocol exists. Failure test assumes confirmed failed operation. Do not infer every network timeout rolled back; team must define status recovery and prevention of duplicate UC-12 credit. |

BR-08 defines when to upgrade the tier and award an upgrade bonus. The numeric thresholds and
bonus amounts remain open. BR-05 governs the price and bonus for the transaction being signed.
Document-note wording remains S-F03-01 question 4.

## 7. Verification log

| Check | Result |
|---|---|
| Mermaid rendering | Both AD-UC-08 and SD-UC-08 rendered to SVG with Mermaid CLI 11.16.0 / Mermaid 11.17.2 on 2026-12-04. |
| Requirement trace | All ten current W1 UC-08 functions appear once in each diagram. Each activity node has a trace row. BR-05 covers the amount and lock; BR-08 covers the signed-result handoff. |
| Branch and screen coverage | Four binary decisions with eight guarded branches; reviewed against the five S-F03-01 states and its signing interactions. Section 5 records the Error-layout discrepancy. |
| Data and links | Checked the W1 function IDs, W0 rule IDs, local links, mockup paths and fixture arithmetic. Section 3 defines documentation acceptance scenarios. |

## 8. Repository alignment review

The UC-08 sources were compared with the pinned GitHub baseline. Relative links
open the local package. The [baseline tree](https://github.com/thuyvicbh-alt/DBIZ2-GroupD-Refeed-app/tree/3fead6e707f5e4c01d313834b66c3c262fb095eb)
provides the remote sources used for the comparison.

| Area checked | Current finding / change relevant to UC-08 | Applied here / discrepancy outside this change |
|---|---|---|
| README / project brief | Core lifecycle remains request → dispatch → collection/handover → signature → warehouse; transfers external. README's 24 screens / five modals and brief's withdrawal caveat lag current scope. | Keep signing between UC-07 and UC-10. Screen List/Transition now give 23 screens / four modals; no withdrawal dependency. |
| CVCA / Context | Signed handover addresses P-3 / StR-03; Context v2.1 has four external actors, with e-signature from Supplier to ReFeed System. | Two logical lanes; no bank, Maps, refinery or warehouse actor in UC-08. |
| W0 / W1 / Use Case Diagram | W1 retains the ten signing FRs. W0 introduces BR-05 for price/lock and BR-08 for the loyalty continuation. W0 BR-09 still cites withdrawal under UC-13, while W0 Table 1 and W1 assign UC-13 to Green Profile. | Use BR-05 and BR-08 as traced above. For Release 1, follow the W0 feature inventory, W1 and ADR-003 for external transfers; the BR-09 wording needs upstream reconciliation. |
| Architecture / ADRs | Architecture v1 SyR-04 allocates agreement/signature to Transaction & Agreement Service. ADR-001 separates role portals; ADR-002 Maps does not affect signing; ADR-003 keeps transfers external. | Preserve physical lifelines; no bank gateway or direct transfer during signing. |
| W2 / W3 / W4 / W5 / W6 | W2–W5 removed withdrawal tasks; ten signing FRs remain Must and W5 seeds existing FE/BE tasks. W3/W5 retain evidence, tier and warehouse-state questions. W6 appraisal is not a transaction-price source. | Add no FR, work item, price rule, threshold or cost. W3/W4 claims that UC-12 still contains withdrawal lag its latest rewrite. |
| UC-03/04/05/06 and screens | Request/dispatch/arrival and collection precede handover; these do not perform Supplier's signature. | Complete only linked pickup after successful signing; leaving unsigned is not cancellation or collection recapture. |
| UC-07 / S-F02-05 | Current W1, AD/SD-UC-07 and S-F02-05 trace the handover to FR-02-14–FR-02-18. The resulting draft remains unlocked until signature. | Use saved handover/pricing snapshot; S-F02-05 is predecessor, not Supplier signing screen. |
| UC-09 / S-F03-02 / UC-10/11 | Receipt reads/downloads signed transaction; warehouse status informational. Receiving requires signature; amount unchanged despite discrepancy. | Receipt/warehouse processing stays outside UC-08. Separate pickup Completed, warehouse Received and warehouse-verified contribution. |
| UC-12 / F-05 screens / home | Current SD/AD-UC-12 process signed payment/volume and conditional tier/bonus. They still cite BR-05 for the threshold, which is BR-08 in current W0. Home/wallet now use 262,650 VND / 25.5 kg before and 597,400 VND / 58.0 kg after this transaction. Green Profile S-F05-02; ESG S-F05-03. | Explicit signed-result handoff; preserve base/bonus and handover rate. Credit is not payout receipt; signed loyalty volume differs from warehouse-verified Green Profile volume. The UC-12 rule reference remains a source discrepancy. |
| Usage Flow / Screen List / Transition | Screen List/Transition agree on signing entries, modal, receipt/home targets. Usage Flow still includes removed withdrawal, old UC numbering and S-F05-04. Transition drawing omits signing empty-state history arrow. | Use S-F03-01/02, S-F00-02 and S-F05-01; empty-state history follows S-F03-01 interactions/current S-F05-01 purpose. Do not inherit removed screens. |
| S-F03-01 / UI conventions / images | Latest signing spec clarifies FR traces and the Error retry state. Its Error layout description differs from the mockup and local spec. UI conventions retain old FR labels and the removed withdrawal modal. | Section 5 maps the five states and ten interactions, including the shared retry behaviour and the remaining layout discrepancy. |
| Activity index / AI log / templates | The index and AI log record earlier scope discussions. The current remote tree removed both Lesson 7 templates. | The historical references below identify the activity notation used here. |

Notation: Mermaid `swimlane-beta` (11.16+) and existing DBIZ2 UML activity profile.
Historical course references:
[activity template](https://github.com/thuyvicbh-alt/DBIZ2-GroupD-Refeed-app/blob/686762c543bbc11aa7a04fcc1a02bde64ceae2f5/templates/activity-diagram-template.md)
and [Mermaid activity patterns](https://github.com/thuyvicbh-alt/DBIZ2-GroupD-Refeed-app/blob/686762c543bbc11aa7a04fcc1a02bde64ceae2f5/templates/mermaid-activity-patterns.md).
