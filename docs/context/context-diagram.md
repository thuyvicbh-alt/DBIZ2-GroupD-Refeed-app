# Context Diagram: ReFeed

> Context Diagram specification for ReFeed System (Lesson 3). ReFeed is modeled as a single black-box system surrounded by 4 external actors/entities interacting with it.

| Field | Value |
|---|---|
| Version | v2.1 (4 External Actors) |
| Built from | [CVCA](cvca.md) & Context Diagram Revision |
| System Boundary | `ReFeed System` |
| External Entities | UCO Suppliers · UCO Collectors · Warehouse Staff · ReFeed Staff |

## 1. Diagram

```mermaid
flowchart LR
    SUP["UCO Suppliers"]
    COL["UCO Collectors"]
    WHS["Warehouse Staff"]
    ADM["ReFeed Staff"]
    RF(("ReFeed System"))

    %% UCO Suppliers
    SUP -->|"collection request, profile data, e-signature"| RF
    RF -->|"pickup status, signing confirmation, balance and ESG report"| SUP

    %% UCO Collectors
    RF -->|"automated dispatch, route data"| COL
    COL -->|"pickup volume, completion status"| RF

    %% Warehouse Staff
    WHS -->|"inventory data, inbound UCO QA & batch data"| RF
    RF -->|"inbound schedule alert"| WHS

    %% ReFeed Staff
    ADM -->|"route planning, dispatch instructions, report requests"| RF
    RF -->|"operation & UCO data, audit logs"| ADM
```

## 2. Data crossing the boundary

| Data group | Kept by | Reaches ReFeed from | Reaches Actor from ReFeed |
|---|---|---|---|
| Pickup & Supplier Profile | ReFeed System | UCO Suppliers | UCO Collectors, Warehouse Staff |
| Dispatch & Route Planning | ReFeed System | ReFeed Staff | UCO Collectors |
| Collection & Handover Record | ReFeed System | UCO Collectors | UCO Suppliers, Warehouse Staff, ReFeed Staff |
| Warehouse Inbound & QA Data | ReFeed System | Warehouse Staff | ReFeed Staff |
| Operations and Compliance | ReFeed System | ReFeed Staff | ReFeed Staff |

## 3. Change log

| Version | When | Change | Why |
|---|---|---|---|
| v1.0 | Lesson 3 | Initial 4-actor Context Diagram (Suppliers, Collectors, Warehouse Staff, Admin) | Based on initial scope and Use Case Diagram |
| v2.0 | Lesson 7 | Draft with 5 entities (added Eco Oil System) | External refinery integration attempt |
| v2.1 | Lesson 7 | Reverted to 4 External Actors (Suppliers, Collectors, Warehouse Staff, ReFeed Staff) | Aligned with updated 4-actor Context Diagram requirement |
