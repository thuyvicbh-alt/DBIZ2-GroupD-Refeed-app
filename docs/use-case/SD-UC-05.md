# Sequence Diagram: SD-UC-05 Plan and dispatch a UCO collection route

Lesson 4, analysis level. [AD-UC-05](../activity/AD-UC-05.md) shows the staff and system responsibilities. This sequence follows the same proposal from planning through confirmation and uses separate results for dispatch and notification.

| Field | Value |
|---|---|
| Use case | UC-05 Plan and dispatch a UCO collection route |
| Version | v1.2 · Draft for group review |
| Author | Nguyễn Đức Minh - 2412560029 |
| Primary actor | ReFeed Staff |
| Functions | FR-02-01–FR-02-07; shared permission checks FR-06-04/05 |
| Inputs | [W0](../function-list/w0-scope.md) UC-05 and BR-04 · [W1](../function-list/w1-function-list.md) UC-05 L2/L3 · [ADR-002](../architecture/adr/ADR-002-Google-Maps-API-Integration.md) · [S-F02-01](../external-design/screens/screen-spec-S-F02-01.md) · [S-F02-02](../external-design/screens/screen-spec-S-F02-02.md) |

```mermaid
sequenceDiagram
  actor O as ReFeed Staff
  participant W as Admin Portal
  participant C as Collection & Routing Service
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
  C->>M: Obtain optimized visiting order from map/route data (FR-02-02)
  M-->>C: Return visiting order or routing failure
  break No usable visiting order
    C-->>W: Return routing failure
    W-->>O: Show queue feedback and allow replanning
  end
  C-->>W: Return proposal and ordered stops
  W-->>O: Show proposal-ready result in queue
  O->>W: Tap Xem chi tiết for the same proposal
  W-->>O: Display proposed collection route (FR-02-03)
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
      C->>D: Save and dispatch collection route (FR-02-05)
      D-->>C: Return route write result
      opt Route write succeeded
        C->>D: Update included pickups to Driver Assigned (FR-02-06)
        D-->>C: Return included pickup update result
      end
      opt Route dispatch and included pickup updates confirmed
        C--)U: Notify assigned driver (FR-02-07)
        Note over C,U: After delivery, driver opens S-F02-03 under UC-06.
      end
      alt Portal receives the outcome
        C-->>W: Return dispatch outcome and any notification send result
        alt Dispatch and pickup updates confirmed
          alt Notification send confirmed
            W-->>O: Show dispatch and notification confirmations
          else Notification failed or is unconfirmed
            W-->>O: Show confirmed dispatch with a separate notification result
          end
        else Dispatch failed without applying changes
          W-->>O: Show failure and keep proposal available for correction or retry
        else Dispatch incomplete or unconfirmed
          W-->>O: Show reconciliation needed and keep repeat confirmation disabled
        end
      else Portal times out before receiving the outcome
        W-->>O: Show dispatch outcome unconfirmed and keep repeat confirmation disabled
        Note over O,W: Check the original attempt before allowing another dispatch.
      end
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

The portal confirms dispatch only when it has a confirmed route and the update result for every included pickup. It distinguishes an incomplete dispatch from a failed notification for an already dispatched route. The request identifier and recovery policy are open in [AD-UC-05 §6](../activity/AD-UC-05.md#6-open-questions).
