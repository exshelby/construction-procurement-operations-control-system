# Testing, assumptions and limitations

All test records are fictional. The workbook was tested as a simulated control model, not against an operating contractor, accounting system or supplier feed.

## Formula and display checks

| Check | Method | Result |
|---|---|---|
| Workbook construction and formula values | Built and inspected with the bundled spreadsheet authoring runtime | Baseline KPI and linked status values returned as expected. |
| Saved-workbook formula errors | Searched the saved workbook for cached formula errors | Zero matching formula errors. |
| Formula audit | Bundled `check_formulas.py`; populated percentage results checked in Project Register M9:M11 and cached-error scopes covered the active register/dashboard formula areas | Passed. |
| Style and print layout | Bundled style check on title spans, gutters, Helvetica Neue font, vertical alignment and print roles | Passed on all 11 worksheets; dashboard print setup passed. |
| Desktop Excel display | Opened the saved `.xlsx` in installed Microsoft Excel and inspected the Dashboard, Purchase Orders and Delivery Tracker | Opened and displayed the saved formulas and values without a repair prompt. |

## Sensitivity checks

1. **Quote recommendation:** raised the lowest eligible offer in `RFQ-26-001`; the recommendation moved from Brightline Electrical to MetroFix Electrical Wholesale, the next-lowest eligible offer.
2. **Partial to complete delivery:** changed `PO-26005` from 60 of 120 m² received to 120 of 120 m² and entered a completion date. Delivery status changed to Complete, PO status to Delivered, open POs decreased from 4 to 3 and overdue deliveries decreased from 2 to 1.
3. The sample inputs were restored after each sensitivity check.

The checks test selected decision paths; they are not exhaustive user acceptance testing or audit certification.

## Assumptions

- The scenario represents a small Australian builder with three concurrent projects and uses AUD.
- Each RFQ has at least three supplier offers; each offer is captured as one row.
- A quote is eligible only if supplier status is Approved, offer status is Current, suitability is Suitable and the validity date has not passed.
- Lowest eligible total is the primary ranking; shorter lead time breaks an equal-price tie; a full tie requires manual review.
- The 85% procurement-budget utilisation threshold flags `Review headroom`; management should confirm the threshold.
- A delivery row represents one PO and its cumulative quantity received. The tracker actual date is full completion date, not every receipt transaction date.
- `TODAY()` uses Excel's current computer date and recalculates over time.

## Limitations and responsible use

- The workbook contains 30 prebuilt record rows per register. Extending capacity requires expanding Tables, formulas, validation lists, conditional formatting, dashboard references and chart ranges, then re-testing.
- The featured RFQ chart displays the first three contiguous supplier offers for the selected RFQ; it is not a dynamic selector for arbitrary rows or unlimited offers.
- The dashboard uses formula-driven summaries, not native PivotTables.
- The quote comparison does not normalise GST, freight, unloading, payment terms, exclusions, contract risk, technical quality or total landed cost.
- Procurement budget/headroom are not total contract forecasting; PO commitments are not actual paid costs, invoices, accruals, cost-to-complete or final project actuals.
- The tracker does not store a transaction-level receipt ledger. For partial deliveries, record each date/commitment in Comms Log and maintain cumulative quantity in Delivery Tracker.
- The workbook has no attachment repository, formal approval workflow, email integration, supplier portal, accounting-system integration, automated AI extraction or AI write-back.
- The model's recommendation is a demonstration rule and cannot replace approved specifications, purchasing delegation, project judgement or company policy.
- Excel Tables and formulas recalculate in Excel; after major structural changes, verify formulas and dashboard ranges locally.

## Next improvements for a real pilot

1. Confirm role access, approval delegation, source-document retention, privacy and finance/project-system integration needs.
2. Use a receipt-level table if deliveries commonly arrive in multiple consignments.
3. Add separate GST, freight and landed-cost fields only after agreeing the commercial comparison method.
4. Add a configurable number-of-quotes and delivery-risk policy approved by management.
5. Define expansion and archive procedures for multi-year use.
6. Measure update time, completeness and overdue-action rates in a defined pilot before claiming benefits.
