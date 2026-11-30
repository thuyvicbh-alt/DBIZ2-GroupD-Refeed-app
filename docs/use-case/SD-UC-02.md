# Sequence Diagram: SD-UC-02 Manage Point-of-Origin and compliance profile

Lesson 4, analysis level: how the parts of ReFeed talk to each other when a signed-in supplier submits
or updates Point-of-Origin and compliance information. The lifelines are the elements of the
[physical design](../architecture/architecture.md). The supplier's actions (capture or correct profile
fields) are shown in the activity diagram [AD-UC-02](../activity/AD-UC-02.md). This sequence shows
the system's internal messages and results.

| Field | Value |
|---|---|
| Use case | UC-02 Manage Point-of-Origin and compliance profile |
| Primary actor | Supplier |
| Version / status | v1.0 · Aligned with current W1 & AD-UC-02 |
| Inputs | [AD-UC-02](../activity/AD-UC-02.md) · [W1](../function-list/w1-function-list.md) FR-01-07 to FR-01-08 · Screen Spec [S-F01-02](../screens/S-F01-02.md) |
| FRs | FR-01-07, FR-01-08 (each appears once) |
| Preconditions | The supplier has an `Active` registered account with a unique `Supplier_ID` and is signed in (`UC-01` / `FR-01-01`, `FR-01-02`, `FR-01-06`). |
| Success end state | Point-of-Origin (address, GPS coordinates, pinned location confirmation, on-site contact) and compliance information are validated and stored against `Supplier_ID`, updating the profile to `Complete` so the supplier can request pickups (`UC-03`). |
| Other results | Invalid or missing fields: validation fails without overwriting stored profile data, and the supplier is prompted to correct and resubmit on `S-F01-02`. |

```mermaid
sequenceDiagram
  actor S as Supplier
  participant P as Supplier Web App
  participant R as Supplier & Profile Service
  participant D as ReFeed database

  S->>P: submit Point-of-Origin and compliance fields
  P->>R: submitProfileUpdate(Supplier_ID, pointOfOriginData, complianceData)
  R->>R: Validate Point-of-Origin and compliance information (FR-01-07, BR-01)
  alt profile or compliance fields invalid
    R-->>P: rejected: validation feedback
    P-->>S: display field errors and prompt retry (S-F01-02)
  else profile and compliance fields valid
    R->>D: Store Point-of-Origin and compliance profile (FR-01-08) against Supplier_ID
    D-->>R: profile saved (status Complete)
    R-->>P: profile updated
    P-->>S: show saved confirmation toast (S-F01-02) and update status badge (S-F01-06)
  end
```

The `alt` fragments are outcomes decided inside the system (`d1` in `AD-UC-02`), so they belong in a
sequence diagram. The supplier's own actions match `AD-UC-02` (`a1` on `S-F01-02`). Each FR is written
on one message only, with its exact W1 name, in the same place as the matching action in `AD-UC-02`.