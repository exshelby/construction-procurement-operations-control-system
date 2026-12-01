# AI-assisted administrative workflows

These reusable ChatGPT prompts are designed to help an Operations Coordinator structure supplier updates and draft routine communications. They are decision support. ChatGPT does not update this workbook, approve an award, change a PO or send email.

## Prompt 1 — turn a supplier email into structured order status

```text
Act as a construction operations admin assistant. Extract facts only from the supplied supplier update. Do not guess, fill gaps or silently resolve conflicts.

Return a compact table with: PO reference; supplier; message date; status; order quantity and unit; newly delivered quantity and unit; cumulative delivered quantity and unit; outstanding quantity and unit; current expected date; revised ETA; supplier commitment; next action; suggested owner; follow-up date; exact supporting sentence; ambiguity or conflict.

Use “Not stated” where information is absent. Calculate a quantity only when the unit and basis match. Flag when the email does not clearly say whether a quantity is per delivery or cumulative.

Supplier update: [paste email text]
Workbook PO data for comparison, if permitted: [PO, supplier, ordered quantity/unit, expected date, previous delivered quantity/date]
```

**Coordinator check:** compare each extracted value with the email, PO and delivery docket. Confirm whether quantity is per delivery or cumulative, and do not change the tracker from an unverified AI inference.

## Prompt 2 — draft a request for quotation

```text
Draft a clear RFQ email for an Australian construction supplier. Do not invent specifications, quantities, dates, site instructions or commercial terms. Put missing information in a short “Please confirm” list for me.

Project and site: [project / address / access constraints]
Item/service and approved scope/specification: [details]
Quantity/unit: [details]
Required on-site date: [date]
Response deadline: [date/time]

Ask the supplier to identify unit rates and total, GST treatment, freight/unloading, inclusions/exclusions, lead time and availability, quote validity, payment terms, relevant compliance/technical documents and assumptions.

Return subject line + email body only. Mark unresolved inputs as [CHECK]. Do not send the email.
```

**Coordinator check:** use the approved specification and invitation list, confirm the request is complete and equal across suppliers, then obtain any required approval before issue.

## Prompt 3 — draft a delayed-order follow-up

```text
Draft a concise, respectful supplier follow-up about the delayed or partial order below. Use only provided facts. Do not make legal claims, promise revised scope, accept extra charges or imply approval.

PO / supplier: [reference and supplier]
Item: [description]
Quantity ordered / delivered / outstanding: [quantity and unit]
Original expected date: [date]
Last confirmed update: [quote or summary]
Known site impact: [only if verified]

Ask for a written revised delivery date, confirmed balance quantity, dispatch status and a practical recovery plan. Request a reply by [date/time].

Return subject line and email draft. Mark any missing fact as [CHECK]. Do not send.
```

**Coordinator check:** verify PO number, dates, quantity balance, site impact and commercial wording. Obtain approval before sending if required by company policy.

## Prompt 4 — summarise procurement issues for management

```text
Prepare a short management update from the verified register extracts below. Separate confirmed facts, emerging risks, actions/owners/due dates and decisions required.

Cite the project, RFQ, PO or issue reference beside each point. Use only supplied amounts and dates. Do not present committed PO value as paid or actual spend. State when information is missing or unconfirmed.

Prioritise overdue or partial deliveries, High-priority issues, near-term site requirements, expiring quotes and PO approval/data exceptions.

Use this format:
1) Overall position
2) Exceptions needing action
3) Approvals or decisions

Register extract: [paste only authorised rows]
```

**Coordinator check:** reconcile every number/date/reference with the workbook and source records. Label AI-inferred consequences as inferences and remove anything unsupported.

## Prompt 5 — identify delivery risks from tracker rows

```text
Review these procurement rows as a coordinator preparing follow-up. Do not alter the workbook or claim certainty beyond the data.

Flag: overdue outstanding quantity; partial receipt; expected on-site date within 7 calendar days; no confirmed ETA for an overdue item; open High issue due soon/overdue; quote validity ending within 7 calendar days; supplier not approved; missing owner or key date.

For each flag, show source reference, evidence from the row, possible site/coordination consequence (label it as an inference), next verification question, proposed action, owner and due date. Do not invent a probability or cost impact. If no evidence supports a flag, say “No evidence in supplied rows”.

Tracker extract and planning date: [paste authorised rows and date]
```

**Coordinator check:** confirm the planning date, required-on-site date and source row. Verify supplier availability and site sequence with the project team before escalating.

## Human review and privacy gate

Before any AI output becomes an operational record or communication:

1. Confirm the correct project, supplier and linked RFQ/PO/issue.
2. Verify quantities, units, date/time, delivery location and message meaning against the source.
3. Check specification, price, GST, freight, inclusions/exclusions, payment terms and validity against approved documents.
4. Edit wording; remove unsupported commitments, assumptions or claims.
5. Obtain required manager/delegation approval before award, PO change or supplier email.
6. Use only an approved ChatGPT environment and follow the organisation's data-retention and privacy policy. Redact personal, commercially sensitive or confidential details where required.
7. Manually update the workbook and Comms Log after review; retain the source evidence in the controlled record system.

## Practical workflow boundary

The project uses prompt-based drafting and structuring only. There is no email connector, automatic supplier communication, workbook write-back, supplier ranking override or autonomous purchasing action. A human coordinator remains accountable for data quality and approval.
