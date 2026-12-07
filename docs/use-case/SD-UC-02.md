# Sequence Diagram: SD-UC-02 Manage Point-of-Origin and compliance profile

Lesson 4, analysis level: how the parts of the ReFeed System talk to each other when a signed-in
supplier updates Point-of-Origin details (address, GPS coordinates, pinned location confirmation and
on-site contact) on [S-F01-02](../external-design/screens/screen-spec-S-F01-02.md). The lifelines are
the elements of the [physical design](../architecture/architecture.md). The supplier's own steps
(capturing or correcting the profile fields) are shown in the activity diagram
[AD-UC-02](../activity/AD-UC-02.md), not here.

| Field | Value |
|---|---|
| Use case | UC-02 Manage Point-of-Origin and compliance profile |
| Version | v1.1 |
| FRs | FR-01-07, FR-01-08 |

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

The `alt` fragment here is an outcome decided inside the system (validation, `d1` in AD-UC-02), so it
belongs in a sequence diagram. The supplier correcting the fields and resubmitting is a loop in the
activity diagram AD-UC-02 instead. Each FR appears on one message only, with its W1 name.
