# PPC landing-page upload, QC, and backend form integration

## Evidence source

Zoho Desk ticket **#758798**, "Ocean Spray | 2 new PPC landing pages for upload and QC". The supplied ticket shows two conversations, four time entries, and Closed status. The request and completion messages are dated 11 December 2026.

## Directly observed request

The Digital Marketing Manager supplied two HTML files for Google Ads campaigns and asked the website/content operations team to QC and upload them the same day:

| File | Requested URL | Campaign use |
|---|---|---|
| `resort-in-pondicherry.html` | `https://www.oceanspray.in/resort-in-pondicherry.html` | Non-brand ads |
| `ocean-spray-book-direct.html` | `https://www.oceanspray.in/ocean-spray-book-direct.html` | Brand ads |

The requester specified these constraints:

1. Upload each file as a standalone page, exactly as supplied, with its own header, footer, and styling. Do not place it inside the regular site template.
2. Do not edit the code. The booking buttons, phone links, WhatsApp links, and form are connected to Google Ads conversion tracking; changes to class names or link formats could break tracking.
3. Keep the supplied GTM and GA4 code.
4. Keep the pages out of site navigation, footer links, and sitemap. The pages are intended for ads and are set to noindex.
5. Use only the attached updated files.
6. If the requested page addresses cannot be used, communicate the replacement URLs before upload because the canonical tag must match.
7. Leave the existing `/beach-resort-in-pondicherry.html` page unchanged: no deletion, redirect, noindex, or content edits. It is an existing organic-search page.
8. The Google Ads team will switch the campaign destinations only after the new pages are live and conversion tracking has been tested.

## Directly observed completion

The Content Operations lead replied that:
- QC of the supplied HTML pages was completed.
- Forms were integrated with the backend on the respective pages.
- Live links were shared for the two pages.
- The pages were not added to the website sitemap, as requested.

The supplied reply asks the requester to reach out for further assistance. It does not say that the Digital Marketing team completed live conversion tests or switched Google Ads destinations.

## Workflow represented

**DM prepares campaign-specific HTML → sends files, exact URL requirements, and implementation constraints → Content Operations performs QC and upload → forms are integrated with backend → live URLs are returned → DM tests conversion tracking → DM changes Google Ads final URLs.**

The last two steps are specified in the request as the intended next steps, not confirmed as completed in this ticket.

## Important operational controls visible in this case

- Preserve supplied HTML and tracking-related markup.
- Confirm URL/canonical consistency before upload.
- Keep paid landing pages separate from the regular site navigation and sitemap.
- Respect noindex instructions for campaign-only pages.
- Protect the existing organic landing page from unintended changes.
- Treat form/backend integration and live conversion validation as separate checks.
- Do not switch ad destinations until the campaign owner has tested the live conversion path.

## What this does not establish

- Whether Content Operations has a standard QC checklist for all PPC landing pages.
- Whether backend form integration is always part of the upload team's responsibility.
- How form submissions are routed, stored, notified, or tested.
- Whether noindex and sitemap exclusion are verified through a standard checklist.
- Whether the two pages' live conversion tracking was subsequently tested successfully.
- Whether Google Ads final URLs were changed after the ticket was closed.
- Whether this ticket is linked to the campaign setup/optimization ticket.

## Questions to investigate

1. What exact checks are included in the HTML landing-page QC?
2. Who validates canonical URL, noindex, sitemap exclusion, and navigation exclusion?
3. What does "forms integrated with backend" mean operationally, and who verifies successful lead delivery?
4. Who performs the final live conversion test, and where is the result recorded?
5. Is there a formal handoff from Content Operations back to the Digital Marketing campaign owner?
6. Is the Google Ads URL change tracked in a separate ticket?
7. How are source HTML versions and later changes controlled to prevent accidental tracking regressions?

## Evidence boundary

The ticket establishes the requested implementation constraints and the Content Operations completion statement. The attached HTML files were not inspected here. The supplied conversation does not establish successful live conversion tests or the subsequent Google Ads destination change.
