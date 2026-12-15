---
title: Messaging log
summary: The Messaging log – the task queue with the jobs of the AI concierge, their status and attempts, and the log of events with severity and result; search and filters.
description: "Messaging log: the task queue with the AI concierge's jobs, their status and attempts, and the event log with severity and result, plus search and filters."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Log

The log shows what the AI concierge did in the background and what went wrong. It is in the "Account" context under
**Logs › Messaging** and has two tabs: "Task queue" and "Log".

## Prerequisites

- Messaging is booked; the user is an account administrator.
- Jobs only arise with the "AI Concierge" plan.

## "Task queue" tab

Every reply and every cancellation settlement of the AI is a job. It waits, runs and ends with a status.

![The "Task queue" tab with four jobs: "AI reply (hotel)" for Alpenblick Salzburg "Completed" with "Reply to Jan Novák (WhatsApp)", "AI reply (account)" "Retry scheduled" in attempt 2 of 5 with "apaleo did not return the availability in time.", another "AI reply (hotel)" and a "Cancellation settlement", both "Completed". At the top the search field "Search jobs", "Filter" and "Refresh".](bilder/log.png)

| Column | Meaning |
| --- | --- |
| "Time" | When the job last changed. |
| "Hotel" | The hotel of the conversation; "Account" if it is assigned to no hotel. |
| "Job type" | What the job does, below it "Attempt … of …". |
| "Status" | Where the job stands, see below. |
| "Details" | What was done or why it failed. |

| Job type | Meaning |
| --- | --- |
| "AI reply (hotel)" | The AI answers a message in a conversation assigned to a hotel. |
| "AI reply (account)" | The same for a conversation without a hotel. |
| "Cancellation settlement" | A guest confirmed a cancellation with a fee to the AI. The job checks whether the fee is paid and then cancels the reservation in apaleo. |

| Status | Meaning |
| --- | --- |
| "Pending" | Waiting to be processed. |
| "Processing" | Running now. |
| "✦ AI Analysis" | The AI is working on the reply. |
| "Retry scheduled" | An attempt failed, for example because apaleo did not answer in time; LeoFlex tries again later. |
| "Completed" | Done. |
| "Completed (warning)" | Done, with a note in "Details". |
| "Failed" | All attempts failed. Answer the guest yourself in the inbox. |
| "Cancelled" | The job was not finished because it was no longer needed. |

## "Log" tab

The log records the events that occur during the jobs.

![The "Log" tab with three entries: "concierge.reply.sent" for Alpenblick Salzburg, "Information", "Succeeded", "The AI replied to Jan Novák via WhatsApp."; "concierge.reply.retry" for Account, "Warning", "Failed", "E203 – Reply to James Miller postponed: apaleo did not answer in time."; another "concierge.reply.sent" for Alpenblick Innsbruck.](bilder/log-entries.png)

| Column | Meaning |
| --- | --- |
| "Time" | When the event occurred. |
| "Hotel" | As in the task queue. |
| "Event" | The technical name of the event, for example `concierge.reply.sent` for a sent reply. |
| "Severity" | "Information", "Warning" or "Error". |
| "Result" | "Succeeded" or "Failed". |
| "Details" | The message, for an error preceded by the error code, for example "E203 – …". |

## Searching and filtering

The search field ("Search jobs" or "Search log") searches the text of the entries. "Filter" opens per tab:

| Tab | Filters |
| --- | --- |
| "Task queue" | "Status", "Job type", "Date range" |
| "Log" | "Severity", "Result", "Date range" |

Active filters appear as chips above the table; the cross on a chip removes it, "Remove all filters" removes all.
"Refresh" at the top right reloads the list.

## Common errors

| Message | Cause | Solution |
| --- | --- | --- |
| "The Messaging log could not be loaded." | LeoFlex was briefly unreachable. | Click "Refresh". |
| "No Messaging jobs have been queued yet." | The AI has not answered anything yet. | Not an error; see [When the AI answers](ai-concierge.md#when-the-ai-answers). |
| "No jobs match the current filters." | The filters exclude everything. | "Remove all filters". |
| Many jobs "Failed" | The AI cannot reach apaleo, or a connection does not send. | Check the apaleo access in the [advanced settings](ai-concierge.md#advanced-settings) and the [connections](settings.md); answer the affected guests yourself in the inbox. |

## What this function does not do

- The log shows no messages; they are in the [inbox](inbox.md).
- A job can neither be restarted nor stopped here.
- Replies of staff members do not appear here.

## Related pages

- [AI concierge](ai-concierge.md)
- [Reservations](reservations.md)
- [Inbox](inbox.md)
