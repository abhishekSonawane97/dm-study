# Workflow: PPC data collection and Finance reconciliation

## Purpose

Document the recurring process visible in Zoho Desk ticket #633624, titled "Required PPC Data FY 2026-27". This ticket coordinates monthly data collection for Finance and invoice reconciliation. It is distinct from campaign execution and customer-facing PPC performance reporting.

## Observed sequence

1. Finance requests that the monthly PPC sheet be updated.
2. The DM side acknowledges the request. If the usual owner is unavailable, colleagues note the absence and defer the work until the owner returns.
3. The Digital Marketing Manager updates the sheet for the requested month and confirms completion to Finance.
4. Finance cross-checks the entries against its accounting records.
5. Finance updates the sheet with invoice details for the relevant properties and service periods.
6. Where needed, the teams clarify service coverage or billing exceptions, such as additional social-media advertising services or annual incremental fees.
7. The cycle repeats for the next month.

## Observed details

- The ticket shows repeated monthly requests and updates across multiple months in FY 2026-27.
- The working document is a shared spreadsheet.
- The DM Manager is the recurring point of contact for updating the sheet in the examples shown.
- Finance confirms that invoices have been issued for the respective properties/service periods and updates invoice details.
- The recorded scope was expanded to include Social Media Ads.
- One property was explicitly noted as having both Google Ads and Meta Ads managed.
- The conversation includes checks for annual incremental fees and correction of an invoice where an incremental clause applied.

## Working process map

Finance monthly request → DM data update → DM completion confirmation → Finance cross-verification → invoice details updated → exceptions clarified/corrected → next monthly cycle.

## Dependencies and possible bottlenecks observed

- The update appears dependent on a particular DM owner. Leave-related messages show the work being deferred until that person returns.
- Finance asks for the data, and the DM side sometimes requests additional time before supplying exact figures.
- Billing accuracy depends on identifying the services actually managed for each property and any applicable incremental clauses.
- Service scope can change over time, so the sheet needs to reflect additions such as Social Media Ads.

## To investigate

- What exact columns and source systems feed the PPC sheet?
- Is the sheet updated from campaign/account data, a CRM export, a manually maintained service list, or a combination?
- Is there an agreed monthly due date and SLA?
- Who is the backup owner when the primary owner is unavailable?
- How is the list of active properties and managed services maintained?
- How are Google Ads, Meta Ads, and other paid services distinguished?
- How are billing cycles, annual increments, add-on clauses, pauses, and cancellations represented?
- Who resolves mismatches between the DM sheet and Finance books?
- Does Finance create a ticket every month or continue one recurring ticket thread?
- What is the final sign-off or closure condition?

## Potential system requirements (not implementation decisions)

- Maintain a reliable property-to-service register, including effective dates for service additions/removals.
- Track monthly update status and owner/backup owner.
- Make missing property/service entries and billing exceptions visible before Finance reconciliation.
- Preserve an audit trail for changes to service scope and invoice-related fields.
- Add reminders only after the real due dates, ownership, and exception process are confirmed.

## Evidence limits

This is one recurring Finance coordination ticket. It supports the sequence above for the examples in that ticket, but does not prove that every paid-media account or billing cycle follows exactly the same process. No spreadsheet contents were inspected as part of this study.
