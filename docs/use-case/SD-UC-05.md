# Sequence Diagram: SD-UC-05 Plan and dispatch a UCO collection route

Lesson 4, analysis level. [AD-UC-05](../activity/AD-UC-05.md) shows the staff and system responsibilities. This sequence follows the same proposal from planning through confirmation and uses separate results for dispatch and notification.

| Field | Value |
|---|---|
| Use case | UC-05 Plan and dispatch a UCO collection route |
| Version | v1.1 · Draft for group review |
| Primary actor | ReFeed Staff |
| Functions | FR-02-01–FR-02-07; shared permission checks FR-06-04/05 |
| Inputs | [W0](../function-list/w0-scope.md) UC-05 and BR-04 · [W1](../function-list/w1-function-list.md) UC-05 L2/L3 · [ADR-002](../architecture/adr/ADR-002-Google-Maps-API-Integration.md) · [S-F02-01](../external-design/screens/screen-spec-S-F02-01.md) · [S-F02-02](../external-design/screens/screen-spec-S-F02-02.md) |

```mermaid
sequenceDiagram
  actor O as ReFeed Staff
  participant W as Admin Web
  participant C as Collection service
  participant D as ReFeed database
  participant M as Google Maps API
  actor U as Driver / Collector

  Note over O,C: Protected planning, review and confirmation require FR-06-04.<br/>Record role denials under FR-06-05.
  O->>W: Select area and pickups, then tap Lập tuyến on S-F02-01
  W->>C: Request a plan for the selected area and pickups
  C->>D: Read eligible pending pickups and current planning capacity
  D-->>C: Return stop locations, estimates and capacity
  C->>C: Group pending pickups within vehicle capacity (FR-02-01)
  break No feasible group
    C-->>W: Return planning feedback
    W-->>O: Keep eligible selection available for correction
  end
  C->>M: Obtain optimized visiting order for feasible group (FR-02-02)
  M-->>C: Return visiting order or routing failure
  break No usable visiting order
    C-->>W: Return routing failure
    W-->>O: Show queue feedback and allow replanning
  end
  C-->>W: Return proposal and ordered stops
  W-->>O: Show proposal-ready result in queue
  O->>W: Tap Xem chi tiết for the same proposal
  W-->>O: Display proposed collection route on S-F02-02 (FR-02-03)
  O->>W: Select candidate driver and vehicle and open confirmation modal
  opt Staff dismisses the modal
    W-->>O: Return to review with candidate selections
  end

  alt Staff submits final confirmation
    O->>W: Tap Điều phối tuyến in the modal
    W->>C: Submit the reviewed proposal and selected resource IDs
    C->>D: Recheck included pickups, driver, vehicle and current capacity
    D-->>C: Return current eligibility and availability
    alt Proposal or resources no longer valid under BR-04 and screen rules
      C-->>W: Reject the confirmation with recovery details
      W-->>O: Show the affected selection or request replanning
    else Proposal remains valid
      C->>C: Assign driver and vehicle to route (FR-02-04)
      C->>D: Save and dispatch confirmed route (FR-02-05)
      D-->>C: Confirm dispatched route reference
      C->>D: Set included pickups to Driver Assigned (FR-02-06)
      D-->>C: Confirm included pickup updates
      C-->>U: Send dispatched route notification (FR-02-07)
      Note over C,U: Driver opens S-F02-03 under UC-06 / FR-02-08.
      C-->>W: Return confirmed dispatch and notification send result
      W-->>O: Show dispatch result and the separate notification outcome
    end
  else Staff leaves without submitting
    W-->>O: Return to queue before assignment
  end
```

| Step | Design contract |
|---|---|
| Plan and review | FR-02-01-FE/BE takes the selection and applies the capacity constraint. FR-02-02-INT supplies an order for the feasible group. FR-02-03-FE displays the same proposal on the review screen. |
| Confirm | FR-02-04-FE captures the selected resources and final confirmation. The service rechecks capacity against the selected vehicle under BR-04 before FR-02-04-BE assigns it. |
| Dispatch | FR-02-05-BE saves and dispatches the route. FR-02-06-BE changes only included pickups to `Driver Assigned`; this makes the BR-03 supplier lock applicable. |
| Notify | FR-02-07-BE sends the notification after included pickup updates. A send result does not depend on whether the driver has opened the notification. |

The sequence shows confirmed persistence acknowledgements on its success path. For an unknown dispatch outcome, S-F02-02 checks the existing result before another attempt. When notification fails after a confirmed commit, S-F02-02 retains the dispatch result and shows a separate notification error. The transaction boundary and recovery contract are open in [AD-UC-05 §6](../activity/AD-UC-05.md#6-open-questions).
