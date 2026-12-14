# Current understanding

Last updated: 2026-12-14

This document captures the working picture from the Zoho Desk DM Tickets screenshot and tickets #757254 and #633624. It must be updated as more evidence arrives.

## 1. Zoho Desk appears to be a customer communication and work-coordination surface

### Observed in the screenshot

The selected Kanban view is named **DM Tickets**. The screenshot showed four columns and these counts at the time it was captured:

| Column | Visible count |
|---|---:|
| Open | 3 |
| Pending | 23 |
| Waiting on Customer | 11 |
| Other Status | 3 |
| **Total visible** | **40** |

Ticket cards visibly include subjects, ticket identifiers, customer/account context, assignee initials, status, due/late timing, and reply/activity counts.

Visible ticket subjects indicate a mix of work, including SEO/PPC reports and plans, Google Ads changes and campaign launch follow-ups, an SEO pause request, a Meta Ads proposal, and SEO synopsis/list items.

### Interpretation

The board appears to coordinate more than reactive support. It includes recurring deliverables, campaign execution/change work, proposals, and customer requests.

### To investigate

- Exact meaning of each status in the team's process.
- Whether Pending means internal work, awaiting a third party, or something else.
- Whether the Kanban view includes all DM work or only a particular subset.
- Which ticket fields are mandatory and how account/property links are maintained.
- Whether recurring work is created manually or generated from schedules.
- How assignments and internal handoffs are represented.

## 2. Three workflow areas are visible in the first detailed ticket

Ticket **#757254**, concerning Ramada Addis Ababa Google Ads changes and next steps, contains evidence of:

1. Campaign management: campaign reviews, keyword bids, budgets, keywords, ad copy, sitelinks, callouts, and campaign-to-landing-page mapping.
2. Landing-page management: page creation, content review, approval, publishing, and conversion tracking tests.
3. Issue investigation and escalation: investigation of a booking-flow problem, identification of an external reservation-system cause, a website-side adjustment, and a direction to notify the hotel.

These are workflow categories only. It is not yet known whether they have formal separate owners, ticket types, or SOPs.

## 3. Approval evidence

In the ticket, an internal stakeholder asked that all landing-page changes be reviewed by named internal reviewers before processing. The execution owner acknowledged the instruction and said future changes would follow it.

This establishes an approval requirement for the landing-page changes in this case. It does not establish that the same rule applies to every hotel, every page, or every DM activity.

## 4. Working workflow sketches

### Campaign management

Friday review → campaign adjustments → report changes and next steps → later performance review.

**Status:** Partly observed; trigger, review cadence, decision authority, and standard approval rules need more examples.

### Landing-page management

Page creation → content-team QC/CMS upload → internal review → corrections → publish → form and conversion tracking tests → confirmation.

**Status:** Observed in this ticket; exact team swimlanes, CMS ownership, and approval mechanics need validation.

### Issue management

Issue noticed → investigate → identify cause → make or recommend change → internal direction → customer communication / provider coordination.

**Status:** Observed in this ticket; normal escalation path, severity levels, ownership, and closure criteria need validation.

### PPC data collection and Finance reconciliation

Ticket **#633624**, "Required PPC Data FY 2026-27", shows a recurring monthly process: Finance requests an update to a shared PPC sheet; the DM Manager updates it and confirms completion; Finance cross-checks the entries against its books and adds invoice details. The thread also includes clarification of service scope, including Social Media Ads, Google Ads and Meta Ads coverage, and annual incremental fees.

**Status:** Repeated monthly pattern observed in one ticket. Exact sheet fields, source data, due dates, backup ownership, and reconciliation exception rules remain unknown. See [PPC data collection and Finance reconciliation](workflows/ppc-data-finance-reconciliation.md).


### Client performance review and cross-functional action tracking

Ticket **#758493**, "Nature Trails Nov'26 Digital Reports", shows a client sharing a monthly performance assessment and requesting action across paid campaigns, Google Business Profile, technical SEO, organic/AI SEO, Google Ads objectives, and booking-engine conversion. Requests are directed to multiple stakeholders and functions.

The supplied ticket shows two conversations, six time entries, and Closed status. An internal note says no action is required in this ticket at that point and that a colleague will check after returning to the office.

**Interpretation:** This appears to be a client-led performance review that consolidates cross-functional action requests. Actual execution may be tracked elsewhere, but the ticket does not prove that. The referenced Zoho Survey Report attachment was not accessible, so the metrics in the email are client-reported and have not been independently verified.

**To investigate:** whether action points become separate tickets/tasks, who assigns owners and deadlines, how cross-functional follow-up works, and what closure means when action items may continue elsewhere. See [Client performance review and action tracking](workflows/client-performance-review-and-action-tracking.md).


### Service proposal, agreement, and onboarding handoff

Ticket **#751725**, "Meta Ads Proposal - Ocean Spray", shows Customer Success sharing a Meta Ads proposal with a monthly Simplotel fee of INR 10,000 and creative specifications, then sending an agreement. The customer returned a signed copy; the ticket was reassigned internally to another Customer Success Manager, who acknowledged receipt and said onboarding would proceed.

**Interpretation:** This is a commercial-to-onboarding handoff for an additional service: proposal → agreement → signed agreement → internal ownership transfer → onboarding acknowledgement.

**To investigate:** what triggers proposals, internal pricing approval, signed-agreement validation, the onboarding checklist and delivery owner, service/billing start dates, and whether onboarding is tracked in this ticket or a separate work item. The supplied conversation does not show onboarding execution or campaign launch. See [Service proposal, agreement, and onboarding handoff](workflows/service-proposal-agreement-and-onboarding.md).


### Blackops clearance and billing activation

Ticket **#758125**, "Blackops Clearance : Ocean Spray (Social Media Ads)", records that Ocean Spray was cleared by Blackops for the Meta Ads service. Simplotel Payments records the service as INR 10,000 plus GST per month, a complimentary first month from 15 December 2026 to 15 January 2027, billing starting 15 January 2027, INR 10,000 received pre-GST against INR 10,000 required, and a fixed model with a 5% monthly-fee increase after each 12-month period. The ticket also records ledger/customer mapping and a documents folder.

**Interpretation:** Together with proposal ticket #751725, this suggests a commercial agreement is followed or accompanied by an internal clearance and billing setup record. The precise order and mandatory dependencies are not established. The linked folder and internal systems were not inspected.

**To investigate:** Blackops criteria and approver, whether payment is a prerequisite for onboarding or launch, who activates billing, how complimentary periods and annual increases are tracked, and whether clearance triggers a delivery ticket. See [Blackops clearance and billing activation](workflows/blackops-clearance-and-billing-activation.md).


### PPC landing-page upload, QC, and backend form integration

Ticket **#758798**, "Ocean Spray | 2 new PPC landing pages for upload and QC", shows the Digital Marketing Manager supplying two campaign-specific HTML files with exact destination URLs and detailed implementation constraints. The pages were to remain standalone, preserve supplied code and GTM/GA4, stay out of navigation/footer/sitemap, and remain noindex. The existing organic page `/beach-resort-in-pondicherry.html` was explicitly protected from edits, deletion, redirects, or noindex changes. The requester stated that the Google Ads team would test conversion tracking on the live pages before switching ad destinations.

Content Operations replied that QC was complete, forms were integrated with the backend, live links were shared, and the pages were not added to the sitemap.

**Interpretation:** The observed handoff is DM/campaign owner → Content Operations for standalone page QC/upload/backend form integration → live URLs returned to DM → DM live conversion testing → Google Ads destination update. The final testing and ad switch are intended next steps, not confirmed completed in this ticket.

**To investigate:** QC checklist, canonical/noindex verification, backend form delivery checks, who performs conversion testing, where test evidence is recorded, and whether the ad URL change is tracked separately. See [PPC landing-page upload, QC, and form integration](workflows/ppc-landing-page-upload-qc-and-form-integration.md).


### Automated Google Ads performance notifications

Ticket **#760754**, "Ocean Spray, you received 11 conversions last week", contains a weekly Google Ads performance email with account/campaign metrics, comparisons, keyword performance, and platform optimization suggestions. An internal note from the Digital Marketing Manager says "no further action required", and the ticket is Closed.

**Interpretation:** This is an example of a platform-generated performance notification entering Zoho Desk and receiving a no-action disposition. The upstream email-to-ticket mechanism and whether review is manual or automated are unknown. See [Automated Google Ads performance notifications](workflows/automated-google-ads-performance-notifications.md).


A second Ocean Spray example, ticket **#751245**, contains the same type of Google Ads weekly performance email, this time for the 21-27 November reporting week. It shows one conversation and Closed status, but no internal no-action note in the supplied conversation. The earlier search-results screenshot displayed this ticket as "No Action for Support", whereas the detailed ticket header displays "Closed". This status-display discrepancy remains unresolved. Together, #751245 and #760754 establish repeated weekly notification emails, but not a universal review or closure procedure.



### PPC report preparation and quality assurance

The supplied Nature Trails reporting thread contains a client review of a multi-property weekly PPC dashboard. The client flagged reporting-period labelling, aggregation/scope errors, repeated CTR values, conversion mismatches, possible booking duplication requiring PMS validation, tracking anomalies, and unexplained campaign changes. The client requested a corrected dashboard, supporting search-term and auction-insight reports, and a restructure plan. Rachit acknowledged that details and updates would be shared by the following day; the supplied thread does not show the completed response.

**Automation hypothesis:** a reusable pre-delivery validation engine could check date labels, recalculate totals and derived metrics, detect repeated/stale values, flag contradictory conversion/value combinations, and compare bookings with PMS data where feasible. It should produce exceptions for human review, not silently modify reports or campaigns.

**Evidence boundary:** this is one client-reported case. The report extract supports inspection of weekly metric structure and contains a wrong latest-period label, but does not establish the report-production method, root cause of each defect, whether QA controls already exist, or how frequently these errors occur. See [PPC report preparation and quality assurance](workflows/ppc-report-preparation-and-quality-assurance.md).

## 5. Important open questions

- What are the actual DM services and service/package variants delivered to customers?
- What triggers each workflow: customer request, internal review, recurring schedule, alert, or another source?
- Who owns client communication versus specialist execution?
- Which steps require review or customer approval?
- How are deliverables reviewed, sent, and recorded?
- How do tickets move between Open, Pending, Waiting on Customer, and closed/resolved states?
- What is the expected ticket closure condition?
- How are deadlines, overdue work, and escalations handled?
- Which other tools are used alongside Zoho Desk?
- How are campaign outcomes and customer reports connected to ticket work?\n- How is the monthly PPC service/property register maintained for Finance?\n- What source data and checks are required to reconcile managed services with invoices?\n- Who is the backup owner for recurring DM operational tasks when the usual owner is unavailable?

## 6. Next evidence request

Obtain one ordinary monthly SEO/PPC reporting ticket, ideally with the initial request or schedule, report preparation, internal review, customer update, customer response, and status history.
