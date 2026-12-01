# Construction Procurement & Operations Control System

> **Simulated portfolio project — all company, project, supplier and contact data are fictional.**
>
> This project was built to strengthen an Operations Coordinator (Construction) job application by demonstrating transferable coordination, Excel, procurement-administration and AI-workflow skills. It is not a record of real construction employment or project delivery.

An Excel-based operating control workbook for a small Australian builder coordinating procurement across three simultaneous building projects. It brings project and supplier records, requests for quotation, quote comparisons, purchase orders, delivery tracking, operational issues, supplier communications and management reporting into one connected workbook.

![Dashboard preview](assets/dashboard-preview.png)

## Why this project

The simulated operations team was struggling to keep supplier information, quotes, orders, deliveries, project purchasing budgets and supplier follow-ups in separate places. The design goal was to create a practical coordination view that makes commitments, overdue items, ownership and next actions easier to find and explain.

The solution pairs a formula-driven Excel system with a short operating guide and guarded ChatGPT prompts. AI assists with structuring updates and drafting routine messages; a person verifies source facts, updates the workbook and approves communications or awards.

## Project files

| File | Purpose |
|---|---|
| [Excel control workbook](workbook/Construction_Procurement_Operations_Control_System.xlsx) | Working registers, formulas, validation lists, alerts, dashboard summaries and charts. |
| [Portfolio guide (DOCX)](docs/Construction_Procurement_Operations_Portfolio_Guide.docx) | Formula walkthrough, daily/weekly SOP, AI prompts, worked scenario, case study and video script. |
| [Workbook design and formula guide](docs/WORKBOOK_GUIDE.md) | Sheet map, formula logic, decision controls and workbook operating limits. |
| [Operations SOP](docs/OPERATIONS_SOP.md) | Daily and weekly refresh steps. |
| [AI workflow prompts](docs/AI_WORKFLOWS.md) | Five reusable ChatGPT prompts and human verification gates. |
| [Demonstration scenario](docs/DEMONSTRATION_SCENARIO.md) | One fictional package from RFQ request to delivery closure. |
| [Portfolio case study](docs/CASE_STUDY.md) | Problem, solution, tools, expected benefits and evaluation plan. |
| [Role alignment](docs/ROLE_ALIGNMENT.md) | Evidence map to the Operations Coordinator (Construction) responsibilities described in the project brief. |
| [Video demonstration script](docs/VIDEO_DEMO_SCRIPT.md) | A three-minute walkthrough outline. |
| [Testing and limitations](docs/TESTING_AND_LIMITATIONS.md) | Formula checks, sensitivity checks, design assumptions and known limits. |

## Workbook at a glance

The workbook contains 11 worksheets:

1. **Dashboard** — procurement budgets, non-cancelled PO commitments, headroom, open POs, overdue deliveries, open issues, PO exceptions, project status, a featured RFQ comparison and three charts.
2. **Project Register** — project ID/name, Victorian location, manager, total project budget, procurement budget, dates, status and calculated commitment/headroom.
3. **Supplier Database** — fictional supplier contacts, category, indicative price basis, lead time and supplier approval status.
4. **RFQ Register** — requirement/project details, recommendation, awarded supplier and human approval record.
5. **Quote Comparison** — one row per offer, comparable total, eligibility reason, rank, tie signal and recommendation.
6. **Purchase Orders** — approved price snapshot, quantities, dates, payment/order controls, delivery status and completeness/award checks.
7. **Delivery Tracker** — expected and cumulative received quantities, outstanding amount, expected and completion dates, delay status and follow-up owner/action.
8. **Issues Register** — supplier/project exceptions, priority, owner, resolution deadline, calculated alert and closeout notes.
9. **Comms Log** — dated supplier interaction, linked reference, commitment, owner, follow-up date and status.
10. **Lists** — controlled dropdown values and control definitions.
11. **Start Here** — workbook navigation and per-sheet update/check instructions.

The sample baseline is a **1 December 2026** snapshot: AUD 1,880,000 total procurement budget, AUD 268,130 active PO commitments, four open POs, two overdue deliveries, four open issues and zero PO data exceptions. Because the workbook uses `TODAY()`, date-driven indicators will change as time passes.

## Quote decision logic

The workbook recommendation is deliberately transparent rather than presented as an automated award. An offer is eligible only if the supplier is approved, the quote is current and still valid, and the offer is marked suitable. Eligible offers rank by total quote value; shorter lead time breaks an equal-price tie. If offers tie on both price and lead time, the RFQ shows a manual-review state. The project manager still checks specification, scope, quality, availability, terms and site suitability before approving an award.

## How to explore the example

1. Open the workbook and start on **Dashboard**.
2. In **RFQ Register**, inspect `RFQ-26-004` for plumbing fixtures at the fictional Ballarat Early Learning Centre.
3. In **Quote Comparison**, review the three suitable, currently valid offers and the Westgate recommendation.
4. In **RFQ Register**, read the recorded human approval and rationale.
5. Follow the award into **Purchase Orders** (`PO-26001`) and its connected row in **Delivery Tracker**.
6. Review **Comms Log** for the supplier commitment and delivery evidence.

The [worked scenario](docs/DEMONSTRATION_SCENARIO.md) narrates each stage. The [Dashboard screenshot](assets/dashboard-preview.png) and [quote comparison screenshot](assets/quote-comparison-preview.png) are static previews; the workbook is the interactive source.

## Connection to the target role

This portfolio exercise demonstrates how I would organise procurement administration and operational follow-through: maintain supplier records, request and compare quotations, track approved POs, monitor quantities and dates, escalate issues with an owner, preserve supplier commitments and prepare a management update. The [role-alignment matrix](docs/ROLE_ALIGNMENT.md) connects each capability to visible workbook evidence.

The role map is based on the Operations Coordinator (Construction) scenario and responsibilities supplied for this project. It is not an assertion that this workbook matches a specific employer's full job description. If a specific job advertisement is supplied, the matrix can be tailored to its exact wording.

## Tools and design

- Microsoft Excel workbook with Excel Tables, formulas, data validation, conditional formatting, formula-driven summaries and charts.
- ChatGPT prompt patterns for information extraction, RFQ drafting, supplier follow-up, management updates and delivery-risk review.
- Microsoft Word guide for the SOP, formula explanation and presentation narrative.

The dashboard uses formula-driven summaries instead of PivotTables. The workbook does not automatically send email, award suppliers or write ChatGPT output into a register.

## Verification snapshot

- Saved workbook formula-error scan: zero matching formula errors.
- Workbook style and print-layout audit: passed across all 11 sheets.
- Quote sensitivity check: increasing the lowest eligible `RFQ-26-001` offer changed the recommendation to MetroFix Electrical Wholesale.
- Delivery sensitivity check: changing the partial `PO-26005` receipt from 60/120 m² to 120/120 m² and entering a completion date changed the delivery status to Complete and PO status to Delivered; open POs moved from 4 to 3 and overdue deliveries from 2 to 1. The original sample values were restored.
- Workbook opened in desktop Excel for a native display check.

See [Testing and limitations](docs/TESTING_AND_LIMITATIONS.md) for test scope and assumptions.

## Important limits

- Thirty prebuilt entry rows are provided per register; extend table, formulas, validations and dashboard ranges before exceeding the capacity.
- The featured RFQ chart compares the first three contiguous offers for the selected RFQ.
- PO commitment values are not invoices, payments, accruals or final actual spend. GST, freight, exclusions and payment terms are not normalised into a landed-cost comparison.
- The delivery tracker stores cumulative receipts and the full-completion date; record each partial receipt date in the Comms Log.
- Sample dates use `TODAY()` and will recalculate against the computer's date.
- The workbook has no native PivotTables, file attachment store, approval system, email integration or AI write-back.

## Portfolio statement

This simulated project is intended to make transferable operations skills visible: structured records, spreadsheet logic, supplier follow-up discipline, exception reporting, written procedures, risk awareness and human review of AI-assisted work. Benefits described here are expected design outcomes, not measured results from a live construction business.
