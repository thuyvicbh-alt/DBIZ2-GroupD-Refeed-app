# Sequence Diagram: SD-UC-10 Receive and verify collected UCO at warehouse

Lesson 4, analysis level: how the parts of ReFeed talk to each other when warehouse staff record and verify received UCO quantity against collection records. The lifelines are the elements of the physical design. The warehouse staff's choice (to initiate receiving and enter quantities) is shown in the activity diagram AD-UC-10, not here.

| Field | Value |
|---|---|
| Use case | UC-10 Receive and verify collected UCO at warehouse |
| Version | v1.0 (from AD-UC-10 v0.1) |
| FRs | FR-04-01, FR-04-02, FR-04-03, FR-04-04, FR-04-05 |

```mermaid
sequenceDiagram
  actor S as Warehouse Staff
  participant M as Mobile portal
  participant W as Warehouse service
  participant D as ReFeed database
  S->>M: Submit received UCO quantity (Batch_ID, Received_Volume)
  M->>W: receiveAndVerifyUCO(Batch_ID, Received_Volume)
  W->>D: Record received quantity & fetch collection record by Batch_ID (FR-04-01)
  D-->>W: Collection record (Collected_Volume, Signed_Amount, Tolerance_Threshold)
  W->>W: Compare received quantity with collection record & check tolerance (FR-04-02)
  alt difference exceeds tolerance limit
    W->>D: Log discrepancy alert for internal reconciliation (FR-04-03)
    D-->>W: Discrepancy alert logged
    W->>D: Keep signed transaction amount unchanged (FR-04-04) & update status to [Received] (FR-04-05)
    D-->>W: Record updated
    W-->>M: Success with discrepancy alert notification (FR-04-03, FR-04-05)
  else difference within tolerance limit
    W->>D: Keep signed transaction amount unchanged (FR-04-04) & update status to [Received] (FR-04-05)
    D-->>W: Record updated
    W-->>M: Success confirmation (FR-04-05)
  end
```

The alt fragments here are outcomes decided inside the system (tolerance evaluation per BR-04), so they belong in a sequence diagram. The actor's initial action of submitting received batch data is shown in the activity diagram instead.
