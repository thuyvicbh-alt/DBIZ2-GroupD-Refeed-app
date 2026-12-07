# Sequence Diagram: SD-UC-12 Manage loyalty status and accumulated payout balance

Lesson 4, analysis level: how the parts of ReFeed talk to each other when a signed UCO transaction
updates the supplier's payout balance, verified volume and loyalty tier, and when the supplier later opens
the Loyalty & Payout section. The lifelines are the elements of the
[physical design](../architecture/architecture.md). The supplier's actions are shown in the activity
diagram [AD-UC-12](../activity/AD-UC-12.md).

| Field | Value |
|---|---|
| Use case | UC-12 Manage loyalty status and accumulated payout balance |
| Primary actor | Supplier |
| Version / status | v2.0 · Rebuilt on the current W1 |
| Inputs | [AD-UC-12](../activity/AD-UC-12.md) · [W1](../function-list/w1-function-list.md) FR-05-01 to FR-05-06 · [SD-UC-08](SD-UC-08.md) |
| FRs | FR-05-01, FR-05-02, FR-05-03, FR-05-04, FR-05-05, FR-05-06 (each appears once) |
| Preconditions | The supplier is signed in and the account is `Active`. A UCO transaction has been signed in UC-08. |
| Success end state | Payment and quantity are added, the tier is upgraded with a bonus when a higher threshold is reached, and the supplier sees the loyalty status and payout balance. |
| Other results | No tier upgrade when the verified volume stays below the next threshold. There is no withdrawal and no bank API. |

```mermaid
sequenceDiagram
  actor S as Supplier
  participant P as Supplier Web App
  participant T as Transaction & Agreement Service
  participant L as Loyalty & Payout Service
  participant D as ReFeed database
  S->>P: sign the UCO transaction (UC-08)
  T--)L: Deliver committed signing result with transaction ID, payment, bonus and quantity (UC-08)
  L->>D: Check credit for the signed transaction
  D-->>L: Existing credit result or pending update
  alt Credit already recorded
    L-->>T: Return the confirmed credit result
  else The signed transaction still needs credit
    critical Apply the credit and associated loyalty changes once
      L->>D: Add signed transaction payment to payout balance (FR-05-03)
      L->>D: Add signed transaction quantity to verified UCO volume (FR-05-04)
      D-->>L: updated balance and verified volume
      opt Verified volume reaches a higher tier threshold (BR-08)
        L->>D: Upgrade loyalty tier (FR-05-05)
        L->>D: Award tier upgrade bonus (FR-05-06)
      end
    end
    L-->>T: Return confirmed credit or flag it as unconfirmed
  end
  S->>P: open Loyalty and Payout section
  P->>L: get loyalty overview(supplier)
  L->>D: Retrieve Loyalty Tier & Payout Balance (FR-05-01)
  D-->>L: tier, progress to next tier, accumulated payout balance
  L-->>P: loyalty overview
  alt tier and history details requested
    P->>L: get history(supplier)
    L->>D: read verified volume and payment history
    D-->>L: base payment, loyalty bonus and tier upgrade bonus history
    L-->>P: details
    P-->>S: Display Loyalty Tier & History Details (FR-05-02)
  else overview only
    P-->>S: loyalty tier, progress and payout balance
  end
```

The committed signing result triggers UC-12 independently of the portal response. The transaction
ID identifies the credit that needs to be confirmed or reconciled. The status lookup and
deduplication contract are open in [AD-UC-08 §6](../activity/AD-UC-08.md#6-open-questions).
