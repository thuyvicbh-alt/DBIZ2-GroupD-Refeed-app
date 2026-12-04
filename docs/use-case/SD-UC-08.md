# Sequence Diagram: SD-UC-08 Confirm and sign a UCO transaction

Lesson 4, analysis level. This sequence uses the elements of the
[physical design](../architecture/architecture.md). Supplier choices and retry control are in
[AD-UC-08](../activity/AD-UC-08.md); screen behaviour follows
[S-F03-01](../external-design/screens/screen-spec-S-F03-01.md).

| Field | Value |
|---|---|
| Use case / feature | UC-08 Confirm and sign a UCO transaction · F-03 UCO Transaction |
| Primary actor | Supplier |
| Version / status | v1.3 · Draft · aligned with W0/W1 |
| Repository baseline | GitHub main at [3fead6e](https://github.com/thuyvicbh-alt/DBIZ2-GroupD-Refeed-app/commit/3fead6e707f5e4c01d313834b66c3c262fb095eb) |
| Inputs | [W0](../function-list/w0-scope.md) UC-08 / BR-05 / BR-08 · [W1](../function-list/w1-function-list.md) L2/L3 FR-03-01–FR-03-10 · [SD-UC-07](SD-UC-07.md) · S-F03-01 · [Screen Transition](../external-design/screen-transition.md) · Architecture SyR-04 / ADR-001 / ADR-003 |
| Preconditions | Supplier is signed in with permission to sign their own transaction. UC-07 has stored the handover, calculated its amount and prepared the unsigned draft. |
| Success end state | Reviewed agreement hash and amount locked, electronic signature and signing time stored, linked pickup Completed. BR-05 governs the locked amount. Only the signed result triggers UC-12 under BR-08. |
| Other results | No owned unsigned draft: empty state. Leave or cancel modal: no signing submission. Invalid signing input: correction feedback without writes. Failed signing: unsigned/unlocked agreement and previous pickup/balance retained; supplier may sign again. |
| Functions covered | FR-03-01–FR-03-10, each on one message with its exact current W1 L2 name. UC-12 is a referenced continuation, not additional UC-08 functions. |

## 1. Sequence

```mermaid
sequenceDiagram
  actor S as Supplier
  participant P as Supplier Web App
  participant T as Transaction & Agreement Service
  participant D as ReFeed database

  Note over S,P: Entry from draft-ready notification,<br/>supplier home or wallet signature banner.
  S->>P: Open transaction awaiting signature
  P->>P: Show agreement loading state and disable signing
  P->>T: Retrieve supplier draft agreement (FR-03-01)
  T->>D: Read unsigned draft for transaction and signed-in Supplier_ID
  D-->>T: Owned unsigned draft with handover/pricing, or none
  alt No owned unsigned draft available
    T-->>P: No eligible transaction awaiting signature
    P-->>S: Display no transaction awaiting signature (FR-03-03)
    Note over S,P: History opens S-F05-01.<br/>No signing writes.
  else Owned unsigned draft available
    T-->>P: Draft, recorded handover, prices and calculated amount
    P-->>S: Display handover and calculated amount (FR-03-02)
    Note over S,P: Display the saved amount under BR-05.<br/>Leave unsigned through AD d2 [no].
    loop While unsigned and supplier chooses to submit or retry
      S->>P: Draw signature and tick agreement confirmation
      P->>P: Enable confirmation when both inputs are present
      S->>P: Request signing confirmation
      P->>P: Show Confirm and e-sign modal with reviewed amount
      Note over S,P: Clear signature to disable confirmation.<br/>Cancel modal to stay in review without submitting.
      S->>P: Confirm signing and locking the reviewed amount in modal
      P->>T: Submit transaction reference, electronic signature and explicit confirmation
      Note over T,D: Enforce supplier permission and ownership<br/>at signing as well as retrieval.
      T->>T: Validate signature and confirmation (FR-03-04)
      alt Signing input invalid
        T-->>P: Return signing validation feedback (FR-03-05)
        P-->>S: Show correction feedback and allow correction without signing writes
      else Signing input valid
        Note over T,D: One signing operation keeps UC-07 pricing.<br/>All writes succeed together or retain prior data.
        T->>D: Lock agreement and calculated amount (FR-03-06)
        T->>D: Store electronic signature (FR-03-07)
        D-->>T: Agreement and signature/time stored within signing operation
        T->>D: Mark pickup as Completed (FR-03-08)
        alt Signing successful
          D-->>T: Locked agreement/hash/amount, stored signature/time and Completed pickup
          T-->>P: Signed transaction result, signing loop ends
          Note over P,D: Continue in UC-12 for signed balance and volume updates,<br/>plus conditional tier upgrade and bonus.
          P-->>S: Display signing success (FR-03-10)
          Note over S,P: Locked signature, signing time and signed amount.<br/>View receipt or Back to home.
        else Signing failed
          D-->>T: Failed operation, original agreement/signature/pickup state retained
          T-->>P: Return signing failure and prompt retry (FR-03-09)
          P->>P: Clear signature, retain checkbox and amount card, disable confirmation
          P-->>S: Show signing error and prompt fresh signature to retry
        end
      end
    end
  end
```

The three system alternatives match AD decisions d1 (owned draft availability), d3 (signing-input
validity) and d4 (signing outcome). Supplier decision d2 controls whether the submission/retry
loop is entered or left. Cancelling the modal returns to review and submits no signing request;
the SD's submission messages apply only when the supplier authorizes signing.

## 2. Interaction trace

| AD action | Current W1 L2 name / FR | Responsibility and result |
|---|---|---|
| s1 | Retrieve supplier draft agreement · FR-03-01 | Portal requests the draft; service reads only the signed-in supplier's unsigned transaction. |
| s2 | Display handover and calculated amount · FR-03-02 | Portal shows pickup/collection references, Point-of-Origin, collection time, collector, quantity, base price, loyalty bonus, applied price and total read-only. |
| s3 | Display no transaction awaiting signature · FR-03-03 | No owned eligible draft, including already signed: show empty state without exposing another supplier's data; history leads to S-F05-01. |
| s4 | Validate signature and confirmation · FR-03-04 | FE captures/clears the signature, captures checkbox and opens modal; BE requires a nonempty signature and explicit confirmation. UI enablement does not replace BE validation. |
| s5 | Return signing validation feedback · FR-03-05 | Return correction feedback; lock nothing, store no signature and complete no pickup. |
| s6 | Lock agreement and calculated amount · FR-03-06 | Lock reviewed document hash and the amount calculated in UC-07. |
| s7 | Store electronic signature · FR-03-07 | Store signature and signing time against the same transaction. |
| s8 | Mark pickup as Completed · FR-03-08 | Complete linked pickup only after agreement and signature are stored successfully. |
| s9 | Return signing failure and prompt retry · FR-03-09 | Preserve unsigned agreement and original pickup/balance; show error state and require fresh signature. |
| s10 | Display signing success · FR-03-10 | Show confirmation, locked signature, signing time and signed amount; receipt goes to S-F03-02 and home to S-F00-02. |

FR-06-04 is a shared permission control; supplier ownership is also explicit in FR-03-01/03.
It is an access boundary throughout this sequence, not an eleventh F-03 action. Supplier_ID
comes from the authenticated context. Signing targets the same owned unsigned draft that was
reviewed; this sequence does not define a new API, locking protocol or data schema.

## 3. Data and cross-use-case contract

| Boundary | Contract used by UC-08 |
|---|---|
| UC-06 → UC-07 → UC-08 | Collection capture precedes handover. UC-07 / FR-02-14–FR-02-18 supplies the saved handover, base price, loyalty-rate snapshot and unsigned draft. BR-05 defines the amount as (actual quantity × base price) + loyalty bonus. UC-08 displays the stored figures. |
| Signing input/output | Input: owned transaction reference, nonempty signature and explicit confirmation through modal. Output: reviewed document hash and amount locked together under BR-05, stored signature and signing time, and linked pickup Completed. |
| Signing failure | FR-03-06/07/08 form one operation. Failure leaves no partial lock, signature or completion and triggers no UC-12 credit. Database transaction mechanics belong to implementation. |
| UC-08 → UC-12 | Under BR-08, a successful signature triggers payout-balance and verified-volume updates (FR-05-03/04), then a tier upgrade and its bonus when the higher threshold is met (FR-05-05/06). UC-12 owns these actions. Latest SD-UC-12 routes the signed result through Supplier Web App to Loyalty & Payout Service. |
| Success message / balance | S-F03-01 success includes the signed amount credited to accumulated balance. Credit text requires the UC-12 result; signing alone does not prove an external payment was received. Delayed/failed UC-12 updates lack a current failure contract: AD question 3. |
| UC-08 → UC-09 | Receipt navigation opens S-F03-02; ownership/signed-status checks, receipt data/PDF and informational warehouse status remain FR-03-11–FR-03-14. They are not performed by signing. |
| UC-08 → UC-10 | Warehouse receiving follows a signed transaction (FR-04-01). Discrepancies do not change the locked amount (FR-04-04) or supplier balance. Pickup Completed differs from collection Received and later warehouse verification. |
| Release boundary | W0 Table 3 and ADR-003 keep Release 1 transfers external. W1 has no withdrawal function, while W0 BR-09 still references withdrawal under UC-13 (Green Profile in the inventory). Signing affects accumulated credit through UC-12. Payout receipt status and warehouse verification have their own processes. |

For the shared example `SUP-00125` / `PK-00125` / `COL-00891`, UC-07 supplies
32.5 kg × (10,000 + 300) VND/kg = **334,750 VND**, split into **325,000 VND** base
payment and **9,750 VND** loyalty bonus. The rate stays **300 VND/kg** for this transaction
even if UC-12 subsequently upgrades the supplier. Latest home/wallet fixtures start at
262,650 VND and 25.5 kg; this transaction contributes +334,750 VND and +32.5 kg, producing
597,400 VND and 58.0 kg **before any separately applicable tier-upgrade bonus**. BR-08 gives the tier-upgrade condition; numeric thresholds and upgrade-bonus amounts remain open.

## 4. Verification and source alignment

The source sweep, remaining upstream inconsistencies and acceptance scenarios are in
[AD-UC-08 sections 3–8](../activity/AD-UC-08.md#3-branches-and-acceptance-tests).
The pinned GitHub revision records the source baseline. See the AD verification log for
rendering, trace coverage and unresolved source discrepancies.
