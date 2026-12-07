# Sequence Diagram: SD-UC-15 Monitor operations and compliance status

Lesson 4, analysis level: how the parts of ReFeed talk to each other when an authenticated ReFeed Staff
member opens the Operations and Compliance Monitoring staff home (`S-F06-01`) to view operational KPIs
and compliance alerts, or inspects in-screen overlays. The lifelines are the elements of the
[physical design](../architecture/architecture.md). The staff member's actions are shown in the activity
diagram [AD-UC-15](../activity/AD-UC-15.md).

| Field | Value |
|---|---|
| Use case | UC-15 Monitor operations and compliance status |
| Version | v1.0 · Built on the current W1 (`08e751f`) |
| FRs | FR-06-01, FR-06-04 |


```mermaid
sequenceDiagram
  actor RS as ReFeed Staff
  participant A as Admin Portal
  participant O as Operations & Compliance Service
  participant D as ReFeed database

  RS->>A: open Operations and Compliance Monitoring screen (S-F06-01)
  A->>O: get operational and compliance summary(staff_session)
  O->>O: Check role permission for protected action (FR-06-04)
  alt unauthorized role (d0 [no])
    O-->>A: access denied: ReFeed Staff role required
    A-->>RS: deny access and redirect to Sign in (S-F00-01)
  else authorized ReFeed Staff role (d0 [yes])
    O->>D: read suppliers, pickups, collections, transactions and discrepancy alerts
    D-->>O: aggregated operational KPIs and compliance alert counts
    O-->>A: Monitor operations and compliance status (FR-06-01)
    A-->>RS: display operational KPIs, overdue warnings and compliance alerts (S-F06-01)
    alt inspect in-screen overlay (d1 [inspect overlay])
      RS->>A: tap pending signatures tile or notifications bell
      A-->>RS: display pending signatures preview or notifications popover
    else navigate or sign out (d1 [navigate or sign out])
      RS-->>A: proceed to S-F02-01, S-F06-02, or sign out to S-F00-01
    end
  end
```

The `alt` fragments are outcomes decided inside the system (`d0`) or by what the staff member chooses on
`S-F06-01` (`d1`), matching the decisions in `AD-UC-15`. The manual refresh loop (`d1 [refresh metrics]`
through `m1`) and offline cached-snapshot fallback (`SR-004`) are drawn only in `AD-UC-15` and
`S-F06-01` so that `FR-06-01` is not repeated. Supply-chain tracing (`FR-04-11`) is excluded from
Release 1 (`Won't` in W4). Each FR is written on one message only, with its exact W1 name, in the same
place as the matching action in `AD-UC-15`.
