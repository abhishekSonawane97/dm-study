# Workflow: Issue investigation and escalation

## Purpose of this note

Capture the issue-handling sequence visible in ticket #757254. It is an example, not a confirmed universal escalation SOP.

## Observed issue

An internal stakeholder reported that the booking form and live booking engine were not returning availability for searches with three or more adults, even when two rooms were selected. The stakeholder warned that the issue could cost the hotel bookings and asked the team to investigate.

The execution owner investigated and reported that the behavior was configured on the Wyndham reservation system. The website-side booking bar was simplified so that the Check Rates button sent guests directly to the Wyndham booking page, where they could choose dates, rooms, and guests.

A manager then instructed the team to notify the hotel, explain that the issue had been found during testing, and offer to connect with the hotel's provider if the hotel's point of contact needed help.

## Sequence reconstructed

1. Detect or receive a report of a potential booking-flow issue.
2. Investigate the behavior and reproduce the issue.
3. Identify the likely source/root cause.
4. Determine what can be changed on the website side.
5. Implement or propose a mitigation.
6. Receive internal direction on customer communication.
7. Notify the hotel and offer further coordination with its provider.
8. Track the outcome and confirm whether the issue is resolved.

The source ticket shows the sequence through the customer-communication instruction; it does not show the final hotel response or confirmed closure of the issue.

## Observed versus unknown

### Observed

- The issue was raised internally.
- The behavior was investigated.
- A third-party reservation system was identified as the source.
- A website-side mitigation was made.
- Internal direction was given on how to notify the hotel.
- The team was asked to offer provider coordination.

### To investigate

- How issues are detected (customer report, internal testing, monitoring, or alerts).
- Whether severity/impact levels exist.
- Who owns root-cause investigation across internal and external systems.
- When management approval is needed before customer communication.
- How the hotel and third-party provider are contacted.
- How customer impact is documented.
- What evidence is required before closure.
- How the team tracks issues that depend on an external provider.

## Do not automate yet

Do not automatically send customer-facing incident messages or promise fixes. First clarify severity rules, approval authority, messaging standards, and escalation ownership.
