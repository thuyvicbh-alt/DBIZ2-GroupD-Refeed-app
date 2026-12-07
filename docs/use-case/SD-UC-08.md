# Sequence Diagram: SD-UC-08 Confirm and sign a UCO transaction

Lesson 4, analysis level. This sequence uses the elements of the
[physical design](../architecture/architecture.md). Supplier choices and retry control are in
[AD-UC-08](../activity/AD-UC-08.md); screen behaviour follows
[S-F03-01](../external-design/screens/screen-spec-S-F03-01.md).

| Field | Value |
|---|---|
| Use case / feature | UC-08 Confirm and sign a UCO transaction · F-03 UCO Transaction |
| Primary actor | Supplier |
| Version / status | v1.4 · Draft for group review |
| Author | Nguyễn Đức Minh - 2412560029 |
| Repository baseline | GitHub main at [3fead6e](https://github.com/thuyvicbh-alt/DBIZ2-GroupD-Refeed-app/commit/3fead6e707f5e4c01d313834b66c3c262fb095eb) |
| Inputs | [W0](../function-list/w0-scope.md) UC-08 / BR-05 / BR-08 · [W1](../function-list/w1-function-list.md) L2/L3 FR-03-01–FR-03-10 · [SD-UC-07](SD-UC-07.md) · S-F03-01 · [Screen Transition](../external-design/screen-transition.md) · Architecture SyR-04 / ADR-001 / ADR-003 |
| Preconditions | Supplier is signed in with permission to sign their own transaction. Signing requires an unsigned draft prepared by UC-07. |
| Success end state | Reviewed agreement hash and amount locked, electronic signature and signing time stored, linked pickup Completed. BR-05 governs the locked amount. Only the signed result triggers UC-12 under BR-08. |
| Other results | Empty state with no owned unsigned draft. Input correction or retry after a confirmed failure. Status verification before retry when the signing outcome is unknown. |
| Functions covered | FR-03-01–FR-03-10, each on one message with its exact W1 L2 name. |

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
    loop While the draft is known to be unsigned and supplier chooses to submit or retry
      S->>P: Draw signature and tick agreement confirmation
      P->>P: Enable confirmation when both inputs are present
      S->>P: Request signing confirmation
      P->>P: Show Confirm and e-sign modal with reviewed amount
      Note over S,P: Clear signature to disable confirmation.<br/>Cancel modal to stay in review without submitting.
      S->>P: Confirm signing and locking the reviewed amount in modal
      P->>T: Submit transaction reference, electronic signature and explicit confirmation
      Note over T,D: Check permission, ownership and reviewed draft before applying changes.
      T->>T: Validate signature and confirmation (FR-03-04)
      alt Signing input invalid
        T-->>P: Return signing validation feedback (FR-03-05)
        P-->>S: Show correction feedback and allow correction without signing writes
      else Signing input valid
        T->>D: Read current signing state of the reviewed and owned draft
        D-->>T: Return unsigned state or stored signed result
        opt Reviewed draft is still unsigned
          critical Apply signing changes together
            T->>D: Lock agreement and calculated amount (FR-03-06)
            T->>D: Store electronic signature (FR-03-07)
            T->>D: Mark pickup as Completed (FR-03-08)
            D-->>T: Confirm signed result or confirm that prior state was preserved
          end
        end
        Note over T,D: A committed signed result triggers UC-12 under BR-08.<br/>A repeat response must not trigger a second credit.
        alt Portal receives confirmed signed result
          T-->>P: Return locked agreement, signature, signing time and Completed pickup
          P-->>S: Display signing success (FR-03-10)
          alt UC-12 confirms credit
            P-->>S: Show the credited amount
          else Credit is unconfirmed
            P-->>S: Show that the balance update is unconfirmed
          end
        else Portal receives confirmed signing failure
          T-->>P: Return signing failure and prompt retry (FR-03-09)
          P-->>S: Keep reviewed amount and confirmation choice, then request a fresh signature
        else Portal cannot verify the signing result
          P-->>S: Show signing result unconfirmed and keep repeat submission disabled
          Note over S,P: Check the original attempt before offering retry.<br/>An already committed signature remains valid.
        end
      end
    end
  end
```

The sequence follows AD decisions d1 (draft availability), d2 (supplier confirmation),
d3 (input validity) and d4 (signing result). The service gets the supplier ID from the
authenticated session and applies FR-06-04 and the ownership check on retrieval and submission.

## 2. Use-case handoffs

| Boundary | Contract |
|---|---|
| UC-07 → UC-08 | Use the saved handover, pricing and unsigned draft. BR-05 locks the reviewed document hash with the stored amount on signing. |
| UC-08 → UC-12 | Use the committed signature, locked base payment and bonus, and collected quantity. UC-12 owns the balance, volume and tier updates under BR-08. The result shown on S-F03-01 depends on whether credit has been confirmed. |
| UC-08 → UC-09 / UC-10 | The receipt opens on S-F03-02. Warehouse receiving can follow confirmed signing. The warehouse process preserves the locked amount. |

See the [AD acceptance scenarios](../activity/AD-UC-08.md#3-branches-and-acceptance-tests)
and [open recovery decisions](../activity/AD-UC-08.md#6-open-questions).
