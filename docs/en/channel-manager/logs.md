---
title: Channel Manager log and jobs
summary: The task queue (jobs LeoFlex runs in the background) and the log of the Channel Manager – columns, statuses, job types, search, filters, retrying and cancelling.
description: "Channel Manager task queue and log: background jobs with their status and job type, search and filters, retry or cancel a job, and the events in the log."
audience: users
area: frontend
language: en
updated: 2026-12-16
---

# Log and jobs

LeoFlex does the work of the Channel Manager in the background: writing bookings into apaleo, sending prices,
charging cards. Each of these jobs stands in the task queue (Channel Manager › Task queue). What happened, LeoFlex
writes into the log (Logs › Channel Manager). Both pages help when a booking does not arrive in apaleo or a price is
wrong.

## The task queue

![The task queue of Alpenblick Innsbruck. Frame 1 marks the search field "Search jobs" and "Filter", frame 2 the note "Successful jobs stay visible here for 7 days, failed ones for 30 days. After that they are deleted automatically." Below it the jobs with time, job type, status and details, at the top a VCC payment charge with "Planned" (frame 3) and its menu (frame 4). Further down booking imports with a shield icon, one of them "Failed".](bilder/jobs-overview.png)

| No. | Area | Meaning |
| --- | --- | --- |
| 1 | Search and filter | Searches the text of the "Details" column; filters by status, job type and time. |
| 2 | Retention | How long LeoFlex shows completed and failed jobs. LeoFlex sets these periods. |
| 3 | Status | The state of the job, see below. |
| 4 | Menu | "Show payload", "Retry job", "Cancel job", depending on the state. Grey if none of these is possible. |

| Column | Content |
| --- | --- |
| Time | When the job last changed. |
| Job type | The kind of job, see below. A shield in front means: the job processes card data and runs in the shielded service ("PCI worker required"). |
| Status | See below. With "Planned", the tooltip names the time: "Planned execution: …". |
| Details | What the job did or why it failed. The text comes from the system and is in English. If it is longer, "More" shows the whole text on hover. |

The list is sorted by the planned execution, the latest first. A job for a day in the future, such as the charge of a
virtual card, therefore stands at the top.

### Status of a job

| Status | Meaning |
| --- | --- |
| Pending | Waiting to run. |
| Planned | Runs at a set time in the future. |
| Processing | Running right now. |
| Retry scheduled | Failed; LeoFlex tries again. |
| ✦ AI Analysis | The AI is working on the job. The status belongs to the jobs of the AI concierge, which are in the Messaging module; it is in the filter but hardly ever appears here. |
| Completed | Done. |
| Completed (warning) | Done, but a part did not work, for example a change after check-in. The reason is under "Details". |
| Failed | All attempts failed. The reason is under "Details". |
| Cancelled | Cancelled by hand, or ended because the hotel deleted a failed import. |

LeoFlex retries a failed job by itself. "Failed" appears only once all attempts are used up.

### Job types

| Job type | What the job does |
| --- | --- |
| Booking import | Writes a new or changed booking of a portal into apaleo. |
| VCC payment charge | Charges a virtual credit card, see [Payments](payments.md#virtual-credit-cards). |
| VCC payment status check | Checks the result of a previous charge with apaleo. The check does not charge the card again. |
| Add missing booking services | Adds missing extras to a booking. |
| Booking payment | Posts a payment for a booking. |
| Booking refund | Refunds after a cancellation, a no-show or a lower amount. |
| ARI webhook processing | Sends changed prices, availability and restrictions from apaleo to the portals. |
| Full sync | Sends all prices, availability and restrictions again, for example every night. |
| Portal sync | The "Full synchronization" of a portal. |
| ARI subscription sync | Sets up at apaleo that apaleo reports changes to LeoFlex. |
| Property import | Transfers room categories and rates from apaleo. |
| apaleo connection check | Checks the access to apaleo. |
| Message sync | Fetches guest messages from the portals (Communication plan). |
| Webhook processing | Processes a message from apaleo or a portal. |
| Folio close after refund | Closes the folios of a booking once apaleo has booked a refund to the virtual credit card. |

Below a "Portal sync" stands the internal number of the connection.

### Search and filter

1. In the field "Search jobs", enter a text from the "Details" column, for example a booking number.
2. Click "Filter" and choose "Status", "Job type" or "Time".

### The menu of a job

![The menu of the failed booking import of Nov 24, 2026 with the entries "Show payload" and "Retry job".](bilder/job-menu.png)

| Entry | When | Effect |
| --- | --- | --- |
| Show payload | The job has stored technical details. | Shows them in the window "Job payload". Support asks for it when following up. Card data never appears there. |
| Retry job | "Failed" or "Retry scheduled" | Runs the job again at once. Message: "The job was re-queued." |
| Cancel job | "Pending", "Planned" or "Retry scheduled" | Cancels the job; it no longer runs. Message: "The job was cancelled in the queue." |

Tip: Before "Retry job", fix the reason under "Details". A booking import that failed because of the portal's
currency otherwise fails again. For a failed booking, "Run import again" under
[Bookings](bookings.md#import-failed) is the shorter way.

Take care with "Cancel job" for a VCC payment charge: the card is then not charged; the hotel collects the payment
itself.

## The log

Logs › Channel Manager lists the events of the Channel Manager, the newest first.

![The Channel Manager log of Alpenblick Innsbruck with the columns Time, Event (frame 1), Status (frame 2), Details and Result (frame 3). Entries such as "channelmanager.portal.synced" with "Information" and "Succeeded" or "channelmanager.ari.unresolvedReferences" with "Warning" and "Failed".](bilder/logs-overview.png)

| No. | Column | Content |
| --- | --- | --- |
| – | Time | When the event happened. |
| 1 | Event | The technical name of the event, for example `channelmanager.portal.synced`. |
| 2 | Status | "Information", "Warning" or "Error". |
| – | Details | The error code or the description, in English. |
| 3 | Result | "Succeeded" or "Failed". Independent of the status: an information can also report a failed result. |
| – | Correlation | A number that links entries that belong together. It stands in the expanded part of the row; support asks for it. |

Common events:

| Event | Meaning |
| --- | --- |
| `channelmanager.webhook.bookingImportQueued` | A portal booking has arrived; the import is planned. |
| `channelmanager.booking.assignmentRequired` | A change or cancellation waits for the [assignment](bookings.md#assign-a-booking). |
| `channelmanager.vcc.chargeScheduled` | The charge of a virtual card is planned. |
| `channelmanager.vcc.chargeAttempt` | An attempt to charge a virtual card, with its result. Without card data and without amount. |
| `channelmanager.booking.refund` | A refund has run. |
| `channelmanager.reservation.cancelledInApaleo` | A reservation was cancelled or set to no-show directly in apaleo. |
| `channelmanager.reservation.noShowReportFailed` | A no-show could not be reported to the portal; the hotel reports it in the extranet. |
| `channelmanager.portal.activated`, `channelmanager.portal.deactivated` | A portal was activated or deactivated. |
| `channelmanager.portal.mappingsUpdated` | A portal's mapping was saved. |
| `channelmanager.portal.synced` | A portal's full synchronization has run. |
| `channelmanager.ari.unresolvedReferences` | A room category or rate from apaleo is not yet known to the Channel Manager; LeoFlex skipped it. Click "Synchronize master data" under Settings › Channel Manager. |
| `channelmanager.job.failed` | A job failed for good. |

The log has no search and no filter. "Refresh" at the top right reloads the page; the pages are changed at the bottom.

## Common questions

| Question | Answer |
| --- | --- |
| A booking is missing in apaleo. | Search for the booking number under [Bookings](bookings.md). If it stands there with "Failed", the row gives the reason. If it is missing there, search the task queue for the number. |
| A price did not reach the portal. | In the task queue, filter for "ARI webhook processing" with "Failed" or "Retry scheduled". Otherwise "Refresh prices and availability" under Settings › Channel Manager. |
| An old job has disappeared. | When the period in the note has passed, LeoFlex deletes completed and failed jobs. |

## What these pages do not show

- The jobs of the AI concierge: they are in the log of the Messaging module, see [Log](../messaging/log.md).
- Technical sub-steps and internal retries: only the LeoFlex team sees them.

## Related pages

- [Bookings](bookings.md) – run import again, delete import
- [Payments](payments.md) – what a VCC payment charge does
- [Send a support request](../help/support-request.md) – with connection ID or correlation
