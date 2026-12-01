# Workbook design and formula guide

All records in this workbook are fictional examples for a simulated Australian construction operations portfolio. Use **Start Here** for the on-sheet instructions; this document explains how the records connect and how to describe the formulas.

## Operating flow

```text
Project Register ──┐
                   ├─ RFQ Register ─ Quote Comparison ─ Human award approval
Supplier Database ┘                                      │
                                                         ▼
Comms Log ◀── Purchase Orders ── Delivery Tracker ── Issues Register
                       │               │                     │
                       └───────────────┴─────────────────────┴─ Dashboard
```

IDs are used as the join keys. A supplier quote is recorded as a separate row for each supplier offer. An approved quote is followed by a PO that stores the accepted unit price as a fixed snapshot. Delivery status and issue/action records remain separate so an order lifecycle can be monitored without losing its exception history.

## Worksheet-by-worksheet map

| Sheet | Main inputs | Calculated/control fields | Operating check |
|---|---|---|---|
| Dashboard | Featured RFQ selector | Budget, commitments, headroom, open PO/overdue/issue/exception counts, project status, quote comparison and charts | Check exceptions daily; select the RFQ to review three grouped offers. |
| Project Register | Project ID/name, location, manager, project/procurement budgets, start/completion dates, status | Committed PO AUD, budget remaining and committed/procurement percentage | Confirm project ID is unique and budget changes are approved. |
| Supplier Database | ID, company, contact, category, indicative price/basis, lead time, status | None | Verify current contact and approval before comparison or award. Indicative prices are not purchase commitments. |
| RFQ Register | RFQ, project, requirement, quantity/unit, request/required dates, status, awarded supplier ID, approval status/date/notes | Recommended supplier and value; award-vs-recommendation check | Do not enter award as approved until the authorised person confirms it. |
| Quote Comparison | Quote ID, RFQ, supplier, unit price, lead time, validity, suitability, current/superseded status, notes | Supplier name, quantity, total, eligibility, rank, tie count, recommendation | Retain quote source; assess technical/commercial suitability before award. |
| Purchase Orders | PO number, RFQ, awarded supplier ID, accepted unit price snapshot, order/expected dates, payment/order controls, owner/notes | Project, supplier name, material, quantity/unit, PO total, completion date, delivery/order status, late days, award/data checks | Issue only after approval; reconcile supplier and price to the approved award. |
| Delivery Tracker | PO, cumulative quantity delivered, actual completion date, follow-up action and owner | Project/supplier/item, expected quantity, outstanding quantity, expected date, status and days late | Use one row per PO; log partial receipt dates and evidence in Comms Log. |
| Issues Register | Issue ref, project/supplier, description, priority, dates, owner, status and resolution notes | Project/supplier names, days to deadline and alert | Keep one accountable owner and a dated next step. |
| Comms Log | Date/time, linked reference, supplier/contact, channel, summary, commitment, owner, due date/status | Supplier name | Record the source message or note in the company document system. |
| Lists | Approved controlled values | None | Update validation rules when controlled values change. |
| Start Here | None | None | Read navigation, maintenance and refresh instructions before use. |

## Formula logic

The following expressions describe the formula behavior in the prebuilt ranges. They are simplified for explanation; the workbook formulas also handle blanks and missing references.

### Quote comparison

- **Comparable total:** `Unit Price AUD × RFQ Quantity`.
- **Eligibility gate:** supplier status must be `Approved`; offer status `Current`; suitability `Suitable`; quote valid-until date must be at least `TODAY()`.
- **Ranking:** an eligible offer ranks after eligible lower total values; at equal total, an offer with a longer lead time ranks after an equal-price shorter-lead offer.
- **Tie handling:** if more than one eligible offer has rank 1, the RFQ recommendation shows `Manual tie review` rather than a silent winner.
- **Award check:** the RFQ register compares the recorded awarded supplier ID with the supplier ID behind rank 1. A documented override is visible rather than hidden.

This is a transparent sample policy, not a universal procurement rule. It does not weight lead time against price except as an equal-price tie-breaker. It does not parse the supplier's source quote or independently validate scope, quality, freight, GST or contract terms.

### Purchase orders and deliveries

- **PO total:** `Order Quantity × Accepted Unit Price AUD`. The accepted price is a fixed snapshot so later quote edits do not silently rewrite the issued commitment.
- **Outstanding quantity:** `MAX(Quantity Expected − Quantity Delivered, 0)`.
- **Delivery status:** Complete only when outstanding quantity is zero and an actual completion date is recorded. If outstanding quantity remains and the expected date is before `TODAY()`, status is Delayed or Delayed - partial, depending on whether any quantity was received.
- **Days late:** for an incomplete delayed order, `TODAY() − Expected Delivery Date`; for a completed order, `MAX(Actual Completion Date − Expected Delivery Date, 0)`.
- **PO status:** derives from delivery status unless the order is cancelled. A completed order remains in PO history and its commitment is not reduced just because it is delivered or paid.

Actual Delivery Date in the PO sheet is linked from the Delivery Tracker's full-completion date. Individual partial receipt dates are kept as dated Comms Log entries. The delivery quantity is cumulative, not a transaction-level receipt ledger.

### Budget and dashboard

- **Project committed PO AUD:** `SUMIFS` totals non-cancelled PO values for the project.
- **Budget remaining:** procurement budget less committed PO value.
- **Utilisation:** committed PO value divided by procurement budget.
- **Project status:** negative remaining budget → `Over budget`; utilisation at or above 85% → `Review headroom`; otherwise → `Within plan`. The 85% threshold is a demo trigger that should be approved by management before operational use.
- **Dashboard:** `SUM`, `SUMIFS` and `COUNTIFS` formulas read the Project Register, Purchase Orders, Delivery Tracker and Issues Register. Charts are linked to the summary tables.

Active PO Commitments means all non-cancelled PO values, including delivered POs. It is not paid spend, invoice actuals, accruals, cost-to-complete or final project cost. Payment status is tracked separately.

## Data entry conventions

- Pale yellow cells are input areas. Formula/linked cells should not be overwritten.
- Use dropdowns where provided and preserve IDs as the join key.
- Store original quote, PO, docket, certificate and email evidence in the organisation's controlled document system; link/cite them in notes if permitted.
- Do not change a PO price to reflect a revised offer without approval and a clear variation/PO control process.
- Enter completion date only when the full quantity is received and evidenced; record partial receipt dates in Comms Log.
- Confirm a delivery date against supplier confirmation and site requirements; never treat an AI-generated date as a verified commitment.

## Extending the workbook

Each register has 30 prebuilt rows (rows 9–38). To exceed that capacity, extend the Excel Table, formulas, formatting, dropdown validation, conditional formatting, named list values and every dashboard/chart range that reads the register. Re-test with a quote change and delivery scenario after extension. New supplier statuses, project IDs, payment states and issue statuses need matching validation entries.
