# Sequence Diagram: SD-UC-03 Request and schedule a UCO pickup

Lesson 4, analysis level: how the parts of the ReFeed System talk to each other when a supplier
requests a UCO pickup. The lifelines are the elements of the [physical design](../architecture/architecture.md).
The supplier's own steps (entering the request details, correcting them, updating the profile)
are shown in the activity diagram [AD-UC-03](../activity/AD-UC-03.md), not here.

| Field | Value |
|---|---|
| Use case | UC-03 Request and schedule a UCO pickup |
| Version | v1 |
| FRs | FR-01-09, FR-01-10, FR-01-11, FR-01-12, FR-01-13, FR-01-14 |

```mermaid
sequenceDiagram
  actor S as Supplier
  participant A as Supplier Web App
  participant P as Collection & Routing Service
  participant D as ReFeed database
  S->>A: enter location, estimated volume, preferred time window and notes, submit
  A->>P: create pickup request(supplier, location, volume, time window, notes)
  P->>D: Check that supplier profile is complete (FR-01-09)
  D-->>P: supplier profile
  alt profile incomplete (GPS or compliance data missing)
    P-->>A: Reject request and prompt profile update (FR-01-10)
  else profile complete
    P->>P: Validate pickup location, estimated volume and time window (FR-01-11)
    alt request details missing or invalid
      P-->>A: Return validation feedback (FR-01-12)
    else request details valid
      P->>D: Create pickup request with status Requested and record the time window (FR-01-13)
      D-->>P: Pickup_Request_ID
      P-->>A: Return pickup request ID (FR-01-14)
    end
  end
  A-->>S: result
```

The `alt` fragments here are outcomes decided inside the system (profile check, validation), so
they belong in a sequence diagram. The supplier correcting the details and resubmitting is a loop
in the activity diagram AD-UC-03 instead.
