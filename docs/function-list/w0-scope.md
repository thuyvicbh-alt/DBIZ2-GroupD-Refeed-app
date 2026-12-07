# W0 Scope: ReFeed


## Table 1. Use case inventory

The activity-diagram column records the documentation needed for each flow. [W4](w4-priorities.md) sets implementation priorities at the FR level.

| Use case ID | Use case name | Primary actor | Assigned feature | Activity diagram | Reasons |
|---|---|---|---|---|---|
| UC-01 | Register/Login as a UCO supplier | Supplier | F-01 | Needed | |
| UC-02 | Manage Point-of-Origin and compliance profile | Supplier | F-01 | Needed | Profile validation and correction branch. |
| UC-03 | Request and schedule a UCO pickup | Supplier | F-01 | Needed | |
| UC-04 | Manage and track an existing pickup status | Supplier | F-01 | Needed |  |
| UC-05 | Plan and dispatch a UCO collection route | ReFeed Staff | F-02 | Needed | |
| UC-06 | Check scheduled collection route and Confirm Delivery to supplier points | Driver / Collector | F-02 | Needed |  |
| UC-07 | Input Handover Information | Driver/Collector | F-02 | Needed | |
| UC-08 | Confirm and sign a UCO transaction | Supplier | F-03 | Needed | |
| UC-09 | View or download transaction receipt | Supplier | F-03 | Not needed | |
| UC-10 | Receive and verify collected UCO at warehouse | Warehouse Staff | F-04 | Needed |  |
| UC-11 | Manage UCO batch and mass-balance records | Warehouse Staff | F-04 | Needed | |
| UC-12 | Manage loyalty status and accumulated payout balance | Supplier | F-05 | Needed |  |
| UC-13 | View Green Profile and UCO contribution history | Supplier | F-05 | Not needed | Read-only/Query export |
| UC-14 | Access ESG / environmental contribution reports | Supplier | F-05 | Not needed | |
| UC-15 | Monitor operations and compliance status | ReFeed Staff | F-06 | Needed | Permission check and staff choices. The end-to-end trace query remains FR-04-11 under UC-11 and is deferred by W4. |
| UC-16 | Review audit trail and generate compliance reports | ReFeed Staff | F-06 | Not needed | |

Use cases listed: 16. All assigned.

## Table 2. Feature list

| Feature ID | Feature name (business noun) | Scope in one sentence | Primary actors served | Owner | Use cases covered |
|---|---|---|---|---|---|
| F-01 | Supplier Onboarding & Pickup Management | Manage supplier accounts, compliance | Supplier | An | UC-01, UC-02, UC-03, UC-04 |
| F-02 | Collection Operations & Handover | Plan collection routes and support drivers in completing and handover | ReFeed Staff; Driver / Collector | Linh | UC-05, UC-06, UC-07 |
| F-03 | UCO Transaction | Manage UCO transactions | Supplier | Vi | UC-08, UC-09 |
| F-04 | Warehouse & Traceability | Manage warehouse | Warehouse Staff | Thơ | UC-10, UC-11 |
| F-05 | Supplier Value & ESG / Green Profile | Manage loyalty and payout information and provide Green Profile and ESG reporting capabilities. | Supplier | Quang Minh | UC-12, UC-13, UC-14 |
| F-06 | Operations, Audit & Compliance | Monitor operations, provide audit and compliance capabilities, and own cross-cutting platform controls. | ReFeed Staff | Đức Minh | UC-15, UC-16; ARCH/ADR controls |

Feature count: 6. PASS. 

## Table 3. Won't-have

| Excluded from scope | How it surfaced | Reason for exclusion |
|---|---|---|
| In-app direct payment/transfer | Initially suggested by business team | Out of scope for Release 1. The system only manages "accumulated payout balance" (UC-12); actual financial transfers are executed externally via manual bank transfers. |
| Real-time chat between Driver and Supplier | Surfaced from actual collection flow needs (UC-07) | High technical complexity and unnecessary server cost for Release 1. Direct phone contact is sufficient for the current operational scale. |

## Table 4. Data functions

| Data group | ILF / EIF | Why | Function points |
|---|---|---|---|
| Supplier Profile & Compliance | ILF | Created and maintained internally by Suppliers within the ReFeed system (UC-01, UC-02) | 10 |
| UCO Pickup Request | ILF | Created by Suppliers (UC-03) and updated by ReFeed Staff inside the system (UC-04, UC-05). | 10 |
| Collection Route & Dispatch | ILF | Scheduled and managed internally by ReFeed Staff (UC-05) | 10 |
| UCO Transaction & Handover Record | ILF | Recorded at the collection points (UC-07) and verified by the Supplier (UC-08) | 10 |
| Warehouse UCO Batch Data | ILF | Created and updated by Warehouse Staff upon receiving UCO (UC-10, UC-11) | 10 |
| Loyalty Tier & Payout Balance | ILF | Automatically calculated and maintained by the system based on transaction history (UC-12). | 10 |
| Map & Optimized Route Data (Google Maps API) | EIF | Read from the external map provider's API for distance calculation and routing. Never written or modified by the system. | 10 |
| External Compliance/Audit Standards | EIF | Read from governmental/environmental agency documents for Standard Compliance (UC-16). The system does not alter this original data. | 7 |
| **Total data-function points** | | | **77** |

## Business rules

| BR | Rule |
|---|---|
| BR-01 | Each supplier account must have a unique `Supplier_ID` and valid compliance/Tax ID data before becoming `Active` (UC-01). |
| BR-02 | A supplier must have complete GPS Point-of-Origin and compliance data in their profile before submitting a UCO pickup request (UC-03). |
| BR-03 | A pickup request can only be modified or cancelled while in `Requested` status; once a driver is dispatched (`Driver Assigned`), changes are locked (UC-04). |
| BR-04 | Total estimated volume of grouped pickups in a planned collection route must not exceed the assigned vehicle capacity (UC-05). |
| BR-05 | Transaction amount is calculated as `(Actual Quantity × Base Price) + Loyalty Bonus` and becomes locked together with the document hash upon the supplier's electronic signature (UC-07, UC-08). |
| BR-06 | If the warehouse received quantity differs from the recorded collection quantity beyond the configured tolerance limit, the system logs an internal reconciliation alert without halting receiving or altering the signed transaction amount (UC-10). |
| BR-07 | Batch inputs must preserve mass-balance traceability and exclude duplicates (UC-11). The current design treats a collection as eligible for batching and warehouse-verified reporting when its receipt is recorded as `Received` and it has no unresolved discrepancy. Confirm this eligibility rule before acceptance. |
| BR-08 | Only signed transactions increase a supplier's verified UCO volume and accumulated payout balance; reaching a higher verified volume threshold upgrades the loyalty tier and awards the tier-upgrade bonus (UC-12). |
| BR-09 | Retired. The former withdrawal rule is outside the current scope. Actual payouts are handled externally under ADR-003. |
