# Demonstration scenario: RFQ to PO closure

> All people, companies, projects, prices and dates in this scenario are fictional. This scenario reconstructs the sample workbook data as an interview demonstration; it is not evidence of real construction work.

## Package

- **RFQ:** `RFQ-26-004`
- **Project:** `P-2603`, Ballarat Early Learning Centre, Victoria
- **Requirement:** plumbing fixtures and accessible fittings package
- **Required on site:** 21 November 2026
- **Quantity:** one package

## Three offers

| Supplier | Total offer (AUD) | Lead time | Suitability / current validity | Comparison |
|---|---:|---:|---|---|
| Coastline Plumbing Supplies | $28,450 | 8 days | Suitable; valid through 1 Dec 2026 | Eligible alternate; shorter lead than the recommended offer. |
| Westgate Plumbing Co | $28,100 | 10 days | Suitable; valid through 2 Dec 2026 | Lowest eligible total; recommended under the demo rule. |
| Flowline Trade Supplies | $29,200 | 6 days | Suitable; valid through 3 Dec 2026 | Eligible alternate; fastest delivery but higher total. |

The comparison shows the trade-off clearly: Westgate has the lowest eligible package total, while Flowline has the shortest stated lead time. The price/lead rule recommends Westgate because price ranks first and lead only breaks an equal-price tie. A project manager then checks the product schedule, scope, availability, site date and commercial terms before approving an award.

## From request to closure

### 1. Define and issue the RFQ

The coordinator creates the RFQ row with the project, package, quantity/unit, request date and required-on-site date. The supplier request is based on an approved scope and asks each vendor for comparable pricing, lead time, validity, freight/GST treatment, inclusions/exclusions and required product documents.

### 2. Record and compare offers

Each supplier offer is a separate row in **Quote Comparison**. The workbook calculates the total for the requested quantity and gates eligibility by supplier approval, current offer status, suitability and quote validity. A human still reviews technical compliance and commercial conditions.

### 3. Approve the award

The project manager checks the product schedule and commercial terms and approves Westgate. **RFQ Register** stores the awarded supplier ID, approval state/date and rationale. The system flags whether the human award matches the recommended supplier; it does not award automatically.

### 4. Create the PO

`PO-26001` records Westgate as supplier and snapshots the accepted package price of **AUD 28,100**. The expected delivery date is 21 November 2026. The PO total calculates from quantity × accepted unit price. The coordinator checks the award and data checks before issuing the order.

### 5. Receive and update

The sample records the full package received on 22 November 2026, one day after expected. The coordinator checks the signed docket, records cumulative delivered quantity as one package, outstanding quantity as zero and the full-completion date as 22 November. Delivery status becomes Complete, days late = 1, and the linked PO status becomes Delivered.

### 6. Close the loop

The payment status is shown as Paid. **Comms Log** holds the supplier acknowledgement and receipt follow-up; the coordinator retains the docket in the controlled record location and closes the follow-up once no outstanding quantity or issue remains. The delivered PO remains in committed PO history; payment does not remove commitment from the dashboard.

## What to show during an interview

1. Start at Dashboard and select `RFQ-26-004`.
2. Show the three competing offers and explain eligibility and ranking.
3. Point to the award fields and clarify that approval is human-controlled.
4. Follow `PO-26001` into Delivery Tracker and show the one-day late completion.
5. Show the supplier communication entry and explain how the action is closed with evidence.
6. State the limits: the package is fictional, the ranking rule is a demonstration policy and this exercise does not imply prior construction employment.
