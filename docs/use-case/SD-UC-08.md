# Sequence Diagram: SD-UC-08 Confirm and sign a UCO transaction

Lesson 4, analysis level. [AD-UC-08](../activity/AD-UC-08.md) shows the supplier's choices and how the system handles retries. This sequence uses the [physical design](../architecture/architecture.md) to show review, signing and confirmation of the balance credit.

| Field | Value |
|---|---|
| Use case | UC-08 Confirm and sign a UCO transaction |
| Version | v1.4 · Draft for group review |
| Author | Nguyễn Đức Minh - 2412560029 |
| Primary actor | Supplier |
| Functions | F-03 FR-03-01–FR-03-10 · shared permission check FR-06-04 |
| Inputs | [W0](../function-list/w0-scope.md) UC-08 and BR-05/08 · [W1](../function-list/w1-function-list.md) UC-08 L2/L3 · [Architecture](../architecture/architecture.md) SyR-04 · [ADR-001](<../architecture/adr/ADR-001-Multi-portal Architecture.md>) · [ADR-003](../architecture/adr/ADR-003-External-Financial-Payouts.md) · [SD-UC-07](SD-UC-07.md) · [S-F03-01](../external-design/screens/screen-spec-S-F03-01.md) · [Screen Transition](../external-design/screen-transition.md) |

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

| Step | Design contract |
|---|---|
| Retrieve and review | Use the saved handover, pricing and unsigned draft from UC-07. The service checks FR-06-04 and ownership on retrieval and submission using the authenticated supplier ID. The screen shows an empty state when there is no owned unsigned draft. |
| Confirm and sign | Validate the signature and explicit confirmation. Under BR-05, successful signing locks the reviewed document hash and stored amount, saves the signature and signing time, and marks the linked pickup Completed. |
| Credit the balance | The committed signing result triggers [UC-12](SD-UC-12.md) under BR-08. UC-12 uses the locked base payment and bonus and the collected quantity to update balance, volume and tier. The signing screen reflects whether credit has been confirmed. |
| View receipt and receive at the warehouse | The receipt opens on [S-F03-02](../external-design/screens/screen-spec-S-F03-02.md). [UC-10](SD-UC-10.md) can receive the collection after confirmed signing and preserves the locked amount. |

The sequence follows AD decisions d1 (draft availability), d2 (supplier confirmation), d3 (input validity) and d4 (signing result). Invalid inputs can be corrected, and a confirmed signing failure can be retried. An unknown result must be checked before retrying. See the [acceptance scenarios](../activity/AD-UC-08.md#3-branches-and-acceptance-tests) and [open recovery decisions](../activity/AD-UC-08.md#6-open-questions).
