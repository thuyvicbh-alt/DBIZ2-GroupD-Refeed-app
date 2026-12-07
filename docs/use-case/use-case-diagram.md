# Use Case Diagram: ReFeed App


| Field | Value |
|---|---|
| Version | v2.1 |
| Actors | Supplier, Driver / Collector, Warehouse Staff, ReFeed Staff |

## Diagram

```mermaid
flowchart LR
  SUP["Supplier"]
  DRV["Driver / Collector"]
  WAR["Warehouse Staff"]
  RS["ReFeed Staff"]

  subgraph APP["ReFeed App"]
    UC01(["UC-01 Register/Login as a UCO supplier"])
    UC02(["UC-02 Manage Point-of-Origin and compliance profile"])
    UC03(["UC-03 Request and schedule a UCO pickup"])
    UC04(["UC-04 Manage and track an existing pickup status"])
    UC05(["UC-05 Plan and dispatch a UCO collection route"])
    UC06(["UC-06 Check scheduled route and Confirm Delivery"])
    UC07(["UC-07 Input Handover Information"])
    UC08(["UC-08 Confirm and sign a UCO transaction"])
    UC09(["UC-09 View or download transaction receipt"])
    UC10(["UC-10 Receive and verify collected UCO at warehouse"])
    UC11(["UC-11 Manage UCO batch and mass-balance records"])
    UC12(["UC-12 Manage loyalty status & payout balance"])
    UC13(["UC-13 View Green Profile & contribution history"])
    UC14(["UC-14 Access ESG / environmental reports"])
    UC15(["UC-15 Monitor operations & compliance status"])
    UC16(["UC-16 Review audit trail & generate compliance reports"])
  end

  SUP --- UC01
  SUP --- UC02
  SUP --- UC03
  SUP --- UC04
  SUP --- UC08
  SUP --- UC09
  SUP --- UC12
  SUP --- UC13
  SUP --- UC14

  DRV --- UC06
  DRV --- UC07

  WAR --- UC10
  WAR --- UC11

  RS --- UC05
  RS --- UC15
  RS --- UC16
```

The current inventory and feature assignments are in [W0 Table 1](../function-list/w0-scope.md#table-1-use-case-inventory).

## Sequence diagrams

One sequence diagram per use case, at analysis level: the lifelines are the elements of the physical design. Based on `W1_FunctionList` source traces:

| Use case | Sequence diagram | Status |
|---|---|---|
| UC-01 Register or log in as a UCO supplier | [SD-UC-01](SD-UC-01.md) | Done |
| UC-02 Manage point-of-origin and compliance profile | [SD-UC-02](SD-UC-02.md) | Done |
| UC-03 Request and schedule a UCO pickup | [SD-UC-03](SD-UC-03.md) | Done |
| UC-04 Track and manage a pickup status | [SD-UC-04](SD-UC-04.md) | Done |
| UC-05 Plan and dispatch a collection route | [SD-UC-05](SD-UC-05.md) | Done |
| UC-06 Check route and confirm delivery | [SD-UC-06](SD-UC-06.md) | Done |
| UC-07 Input handover information | [SD-UC-07](SD-UC-07.md) | Draft updated: handover only; signing continues in SD-UC-08 |
| UC-08 Confirm and sign a UCO transaction | [SD-UC-08](SD-UC-08.md) | Draft for group review; linked to AD-UC-08 and current W1 |
| UC-09 View or download a transaction receipt | SD-UC-09 | Not drawn |
| UC-10 Receive and verify collected UCO at warehouse | [SD-UC-10](SD-UC-10.md) | Done |
| UC-11 Manage UCO batch and mass-balance records | [SD-UC-11](SD-UC-11.md) | Done |
| UC-12 Manage loyalty status and payout balance | [SD-UC-12](SD-UC-12.md) | Done |
| UC-13 View Green Profile and UCO contribution history | SD-UC-13 | Not drawn · screen behavior in [S-F05-02](../external-design/screens/screen-spec-S-F05-02.md) |
| UC-14 Access ESG / environmental contribution reports | SD-UC-14 | Not drawn · screen behavior in [S-F05-03](../external-design/screens/screen-spec-S-F05-03.md) |
| UC-15 Monitor operations and compliance status | [SD-UC-15](SD-UC-15.md) | Done |
| UC-16 Review audit trail and generate compliance reports | SD-UC-16 | Not drawn · screen behavior in [S-F06-02](../external-design/screens/screen-spec-S-F06-02.md) |

## Change log

| Version | When | Change | Why |
|---|---|---|---|
| v1 | Mid-term | Nineteen use cases, actors UCO Supplier, UCO Collector, Admin, Warehouse | Extracted from Group D - Mid-term Presentation |
| v2 | Earlier scope | Refined to 17 use cases | Earlier workshop inventory |
| v2.1 | Final package review | Aligned 16 use cases across four actor roles | Current W0/W1 and Screen List |
