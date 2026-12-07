# ADR-003: External Financial Payouts

> ReFeed design package for DBIZ2 Group D.

| Field | Value |
|---|---|
| Status | Accepted |
| Date | Lesson 4 |

**Context.** Suppliers accumulate financial value based on the volume of UCO they provide and their loyalty tier. Processing real-time cash transfers to bank accounts requires complex integrations with payment gateways, strict security audits, and financial regulatory compliance.

**Decision.** Actual financial payouts (bank transfers) will be handled externally by the finance team. The ReFeed system will only calculate, update, and display the "accumulated balance" for each supplier.

**Consequences.** Release 1 relies on the finance team's manual settlement process. W0 Table 3 excludes in-app transfers, and W1 provides balance and history views for suppliers.
