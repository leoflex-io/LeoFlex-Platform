---
title: Smart lock log
summary: Under "Logs" › "Smart Locks", read every activity on a lock – who or what triggered it, with which result and which error text – and filter by job, manufacturer or result.
description: "Smart lock log: every activity on a lock with trigger, result and error text, including revealed emergency codes; filter by job, manufacturer or result."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Smart lock log

The log records every step LeoFlex carries out on a lock: job created, execution started, code created, code deleted,
errors. Every reveal of an emergency code is in it too, with the user's name. It answers why a code is missing or who
has seen an emergency code.

## Prerequisites

- Smart Locks is booked for the hotel.
- The user is an account administrator in apaleo.

## Steps

1. In the hotel context, open "Logs" › "Smart Locks".
2. In the search field "Search reservation, device, or event" (frame 1), enter a reservation number or a lock name.
3. Use "Filter" (frame 2) to narrow by "Provider" (NUKI, Tedee) or "Result" ("Success", "Failed").

![The smart lock log. Frame 1 marks the search field, frame 2 the "Filter" button, frame 3 the result "Failed" of the newest entry for the ski room. Further entries: Room 109 "Failed", Room 103 "Success" with "Triggered by Lena Moser", codes created and deleted for Rooms 101, 103 and 107.](bilder/logs-overview.png)

The newest entry is at the top. The result (frame 3) is "Success" or "Failed".

## Columns

| Column | Content |
| --- | --- |
| Occurred | Date and time of the activity. |
| Target | The lock, below it the manufacturer. |
| Activity | What happened, see the table below. |
| Job | The shortened ID of the job from the [task queue](status.md), below it the run ("Run …"). A job with several attempts has several runs. |
| Reservation | The reservation number from apaleo, below it the room's ID. |
| Result | "Success" or "Failed". |
| Details | The system's note, often with the manufacturer's error text. If a person triggered the activity, "Triggered by …" is shown below it. A long text opens in the "Details" dialog through the button with the magnifying glass. |

In a window of usual width, the arrow on the left of the row expands "Activity", "Job" and "Reservation".

![The expanded row of the entry for Room 109 with result "Failed" and the text "Queued job execution failed. Tedee: 428 Lock is disconnected."; below it "Activity: Execution failed", "Job" with a shortened ID and run, "Reservation: MUSTER07-1" with "INN-109".](bilder/logs-row-detail.png)

## Activities

| Activity | Meaning |
| --- | --- |
| Job created | LeoFlex created a job, for example after a new reservation. |
| Execution started | An attempt of the job begins. |
| Execution completed | The attempt succeeded. |
| Execution failed | The attempt failed; the details give the reason. |
| Retry scheduled | After the failure, the next attempt is scheduled. |
| Job cancelled | The job was cancelled, for example because the reservation is cancelled or the lock was switched off. |
| Connection not found | The lock's connection no longer exists. |
| Code created, Code updated, Code deleted | The lock accepted, changed or removed the code. |
| Code deletion skipped | The code was already gone or is protected against deletion. |
| Emergency code revealed | Someone revealed an emergency code; "Triggered by" names the user. |
| Code deletion requested | LeoFlex told the lock to delete the code; the check follows. |
| Code deletion failed | The deletion could not be confirmed even after several checks. |
| Code reconciled with the lock | The lock had not confirmed a change; LeoFlex found the code on the lock and aligned it. |
| Guest code requested, prepared, released, delivered | The steps with which the AI concierge sends a verified guest their code. |
| Guest code refused, Guest code sending refused | The AI concierge was not allowed to hand out the code, for example because the guest is not verified. |
| Guest code delivery failed | The channel did not accept the message with the code. |
| Help with a code that does not work started, Replacement code requested, Replacement code set up, Emergency code retrieved for the guest | A guest reports that their code does not work; the AI concierge gives them an emergency code or a new code. |
| Handed over to the team | The AI concierge handed the case over to the team. |

## From the job to the log

In the [task queue](status.md), "Open log" in a job's menu leads here. The log then shows only the entries of this job;
above the table the filter appears as the chip "Job: …". The cross on the chip removes it.

## Retention

Entries stay in the log for a limited time. LeoFlex deletes successful entries earlier than failures. LeoFlex sets the
periods.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "No entries yet." | No activity on a lock yet. | – |
| "No log entries match the current filters." | Search or filters exclude everything. | "Remove all filters". |
| "Could not load activity log." | The connection to LeoFlex is interrupted. | "Retry". |

## What this function does not do

- It does not show PIN codes, not even for "Emergency code revealed".
- It does not record the guest opening the door; that is in the manufacturer's app.
- Entries cannot be changed or deleted.

## Related pages

- [Status](status.md) – the jobs behind the entries
- [Codes](codes.md) – reservation, emergency and housekeeping codes
