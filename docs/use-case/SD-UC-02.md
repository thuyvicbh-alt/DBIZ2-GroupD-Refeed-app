# Sequence Diagram: SD-UC-02 Manage Point-of-Origin and compliance profile

Lesson 4, analysis level: how the parts of ReFeed talk to each other when a signed-in supplier updates
Point-of-Origin details (address, GPS coordinates, pinned location confirmation, and on-site contact) on
[S-F01-02](../external-design/screens/screen-spec-S-F01-02.md). The lifelines are the elements of the
[physical design](../architecture/architecture.md). The supplier's actions (capture or correct profile
fields) are shown in the activity diagram [AD-UC-02](../activity/AD-UC-02.md). This sequence shows
the system's internal messages and results.

| Field | Value |
|---|---|
| Use case | UC-02 Manage Point-of-Origin and compliance profile |
| Primary actor | Supplier |
| Version / status | v1.1 · Aligned with current W1, AD-UC-02 & S-F01-02 |
| Inputs | [AD-UC-02](../activity/AD-UC-02.md) · [W1](../function-list/w1-function-list.md) FR-01-07 to FR-01-08 · Screen Spec [S-F01-02](../external-design/screens/screen-spec-S-F01-02.md) |
| FRs | FR-01-07, FR-01-08 (each appears once) |
| Preconditions | The supplier has an `Active` registered account with a unique `Supplier_ID` and initial compliance data (`UC-01` / `FR-01-01`, `FR-01-02`), and opens `S-F01-02`. |
| Success end state | Point-of-Origin details (`address`, `gps`, `location_confirmed`, `contact_name`, `contact_phone`) are validated and stored against `Supplier_ID`, and `S-F01-02` displays the `"Đủ điều kiện đặt lịch thu gom"` pill and `"Đã lưu thông tin"` toast so the supplier can request pickups (`UC-03`). |
| Other results | Validation or save failure: no changes are persisted, entered values stay on `S-F01-02`, and an error banner prompts retry. |

```mermaid
sequenceDiagram
  actor S as Supplier
  participant P as Supplier Web App
  participant R as Supplier & Profile Service
  participant D as ReFeed database

  S->>P: submit Point-of-Origin details on S-F01-02 (address, gps, location_confirmed, contact)
  P->>R: updatePointOfOrigin(Supplier_ID, pointOfOriginData)
  R->>R: Validate Point-of-Origin and compliance information (FR-01-07, BR-01)
  alt profile fields invalid or missing
    R-->>P: rejected: validation error
    P-->>S: display error banner and prompt retry on S-F01-02
  else profile fields valid
    R->>D: Store Point-of-Origin and compliance profile (FR-01-08) against Supplier_ID
    D-->>R: profile saved
    R-->>P: profile updated (eligible for pickup)
    P-->>S: show "Đã lưu thông tin" toast and "Đủ điều kiện đặt lịch thu gom" pill on S-F01-02
  end
```

The `alt` fragments are outcomes decided inside the system (`d1` in `AD-UC-02`), so they belong in a
sequence diagram. The supplier's own actions match `AD-UC-02` (`a1` on `S-F01-02`). Each FR is written
on one message only, with its exact W1 name, in the same place as the matching action in `AD-UC-02`.
