---
title: Smart lock status
summary: The "Task Queue" page – connections, reachable locks and every job LeoFlex sends to a lock, with status, filters and actions; plus where battery and connection are shown elsewhere.
description: "Smart lock status on the Task Queue page: connections, reachable locks and every job sent to a lock with status, filters and actions; battery and connection."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Smart lock status

Every change on a lock is a job: create code, update code, delete code, verify deletion. The "Smart Locks" › "Task
Queue" page shows the state of the connections and locks at the top and all of the hotel's jobs below. Here you can see
whether a code has reached the lock, and here a failed job can be retried.

## Prerequisites

- Smart Locks is booked for the hotel and at least one connection exists ([Set up](setup.md)).
- The user is an account administrator in apaleo.

## The key figures

![The "Task Queue" page. Frame 1 marks the "Connections" tile with 2 and the names "NUKI: Main building" and "Tedee: Annex", frame 2 "Smart locks" with 11, frame 3 "In progress" with 1, frame 4 "Planned" with 3, frame 5 "Failed" with 1. Below them the search field, "Filter" and the table of jobs.](bilder/status-overview.png)

| No. | Tile | Meaning |
| --- | --- | --- |
| 1 | Connections | Number of active connections; next to it the manufacturer and name of the first two, "+ 1 more" etc. for all others. |
| 2 | Smart locks | Number of locks that can be reached right now. If the tile is wide enough, "online" and how many locks are activated, deactivated and offline appear next to it. |
| 3 | In progress | Jobs LeoFlex is executing right now or that are due. |
| 4 | Planned | Jobs with a later date, plus jobs whose next attempt is scheduled. |
| 5 | Failed | Jobs that failed after all attempts. |

A tile with a value above 0 is colored. The page updates itself as soon as a job changes; "Refresh" at the top right
reloads it at once.

## The jobs

| Column | Content |
| --- | --- |
| Received | When the job was created. The table is sorted by it, newest at the top. |
| Target | The lock and below it the manufacturer and name of the connection. |
| Type | "Create code", "Update code", "Delete code", "Verify deletion" (for NUKI: whether the code is really gone from the lock), "Cleanup check". |
| PIN type | "Reservation code", "Emergency code" or "Housekeeping code", below it the name of the code (starts with `LF_`). |
| Reservation | The reservation number from apaleo. |
| Status | see below |

In a window of usual width, "PIN type" and "Reservation" are not in the table: the arrow on the left of the row expands
them.

| Status | Meaning |
| --- | --- |
| Planned | The job waits for its date, for example a guest code two days before arrival. Hovering shows "Planned execution:" with the date. |
| Pending | The job is due and comes next. |
| Processing | LeoFlex is writing to the lock right now. |
| Retry scheduled | An attempt failed; the next one is scheduled (time on hover). |
| Completed | The lock carried out the job. |
| Failed | All attempts failed. Hovering shows the manufacturer's error text. |
| Cancelled | Someone cancelled the job, or it became unnecessary, for example because the reservation was cancelled. |

Every job has three attempts. If creating a guest code fails after all attempts, LeoFlex takes it up again every hour
until the code's validity begins. If the code is still not on the lock two hours before that, LeoFlex informs the team
([Notifications](../account/notifications.md)).

## Act on a job

1. In the job's row, click the menu with the three dots.
2. Choose the entry.

![The expanded row of a "Create code" job for Room 109 with status "Failed" and the open menu with "Open log", "Retry" and "Mark as complete"; below it the expanded fields "PIN type" and "Reservation" begin.](bilder/status-job-menu.png)

| Entry | Shown for | Effect |
| --- | --- | --- |
| Open log | every job | Opens the [log](logs.md), filtered to this job. |
| Execute now | Planned, Pending, Retry scheduled | Executes the job at once instead of at its date. |
| Retry | Failed, Cancelled | Executes the job again, with new attempts. |
| Cancel | Planned, Pending, Retry scheduled | The job is not executed. |
| Mark as complete | Failed | Marks the job as done without touching the lock. After confirming in the "Mark job as complete" dialog with "Mark as complete", this is final. Tip: only when the problem at the lock was solved by hand, for example the code was created in the manufacturer's app. |

## Search and filter

- The search field "Search reservation, device, or error" finds reservation numbers, lock names and error texts.
- "Filter" narrows by "Status", "Action type" and "Provider". Chosen filters appear as chips above the table; the cross
  on a chip removes it, "Remove all filters" removes all.

The "Provider" filter offers the manufacturers LeoFlex offers the hotel: NUKI and Tedee on the Standard plan, Seam on
the Premium plan.

## Battery and connection

| What | Where |
| --- | --- |
| Battery per lock, keypad battery | "Mapping" tab, "Battery level" column ([Mapping](mapping.md#battery-level)); tab on the reservation in apaleo ([In apaleo](apaleo.md)) |
| Lock reachable or not | "Mapping" tab, "Status" column; "Smart locks" tile here |
| Connection to the manufacturer | "Connections" tab ([Set up](setup.md#manage-connections)); "Connections" tile here |
| Message about a weak battery, a lock gone offline, an expired connection | [Notifications](../account/notifications.md) |

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "No pending jobs." | There is no job yet – no reservation with a mapped room yet. | – |
| "No jobs match the current filters." | The filters exclude everything. | "Remove all filters". |
| "This job no longer exists. The list has been refreshed." | The job was already done or removed. | – |
| "Could not retry job." | LeoFlex could not accept the job. | Refresh the page and try again. |
| Status "Failed" with "Lock is disconnected" or similar | The lock or its bridge is offline. | Check lock and bridge in the manufacturer's app, then "Retry". |

## What this page does not do

- It does not open or lock doors.
- It does not show PIN codes; they are under [Codes](codes.md).

## Related pages

- [Log](logs.md) – every single step of a job
- [Codes](codes.md) – the codes these jobs write
