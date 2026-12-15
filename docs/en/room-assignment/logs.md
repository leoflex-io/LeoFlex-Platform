---
title: Room assignment log
summary: Read, search and filter the log of automatic room assignment – result, plan, reservation, room and details of every assignment.
description: "Room assignment log: read and filter every attempt with result, plan, reservation, room and note; entries are kept 60 days after the guest's departure."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Room assignment log

The log shows every attempt of a hotel's automatic room assignment: which reservation got which room, and if not,
why. It covers both the Standard and the Plus plan.

## Requirements

- The hotel has booked room assignment, Standard or Plus.
- The user is an account administrator in apaleo.

## Open the log

1. In the navigation, choose the hotel as context.
2. Click "Logs" › "Automatic room assignment".

The newest entries are at the top.

![The log "Automatic room assignment" of Alpenblick Innsbruck with eight entries from 26 and 27 November 2026. Frame 1 marks the search field "Search logs" and the button "Filter", frame 2 the result "Warning" of a reservation, frame 3 the assigned room "209 (ALPB-INN-209)" of the category "Superior Double", frame 4 the note "No clean and vacant unit is currently available …", shortened to two lines.](bilder/logs-overview.png)

| No. | Area | Purpose |
| --- | --- | --- |
| 1 | Search and filter | Search entries by reservation number, room, category or details; filter by result and mode. |
| 2 | Result | "Assigned", "Warning" or "Failed". |
| 3 | Room | The assigned room with its ID in apaleo, below it the category. |
| 4 | Details | What happened during the assignment. A long note is shortened. |

## Columns

| Column | Content |
| --- | --- |
| Occurred | Date and time of the attempt, in the browser's time zone. |
| Result | "Assigned": the room is on the reservation. "Warning": no room assigned, for a known reason, often with a retry. "Failed": the attempt stopped with an error. |
| Mode | "Standard" or "Plus": the plan the assignment ran with. |
| Reservation | The reservation number in apaleo. |
| Room | Room name and ID, below it category and ID. "Not set" if no room was assigned. |
| Details | The note of the processing; "No additional details" for an assignment without anything special. |

## Read the full note

1. Move the mouse pointer onto a shortened note.
2. Click "More".

![The dialog "Details" with the full text "No clean and vacant unit is currently available for the arrival; a retry is scheduled."](bilder/logs-note-dialog.png)

The dialog "Details" shows the whole text. The cross at the top right closes it.

## Common notes

| Note (beginning) | Result | Meaning | What to do |
| --- | --- | --- | --- |
| "No clean and vacant unit is currently available for the arrival; a retry is scheduled." | Warning | Plus: once "clean rooms only" applied, no clean free room was available. A retry is scheduled. | Nothing, or bring the room's cleaning forward. |
| "… no automatic retry is set." | Warning | As above, but without a retry. | Assign the room in apaleo, or switch on retries in the [settings](settings.md). |
| "The reservation was created by the integration '…', which is excluded …" | Warning | Plus: the reservation came from an excluded integration. Nothing was changed. | Nothing. |
| "No unit with the attribute the booked services (…) ask for is free for the stay; no unit was assigned." | Warning | Plus: for the booked service no room with the attribute was free. | Assign a room in apaleo. |
| "No unit with the attribute … was free for the stay; another unit of the same category was assigned." | Assigned | Plus: no room with the attribute was free; as set, a room of the same category without the attribute was assigned. | Check whether the guest needs to be told. |
| "The unit attribute … no longer exists in apaleo …" | Warning or Assigned | Plus: the mapped attribute was deleted in apaleo. | Correct the mapping in the [settings](settings.md). |
| "Reservation status '…' is not assigned …" | Warning | The reservation was not "Confirmed", for example already cancelled. Nothing was changed. | Nothing. |
| "unit already assigned" | Warning | The reservation already had a room. | Nothing. |

With "Failed" the note holds the processing's error message, for example when apaleo did not answer. Then assign the
room in apaleo by hand. If the error repeats, [send a support request](../help/support-request.md).

## Search and filter

1. In "Search logs" type a reservation number, a room or category name, or a word of the note.
2. For filters click "Filter" and choose "Status" or "Mode".
3. Click the values you want. "Select all" and "Clear selection" apply to the open filter.

Every active filter shows as a chip below the search; the cross on the chip removes it, "Remove all filters" removes
all. The filters are part of the page address; a copied link opens the log with the same filters.

| Filter | Values |
| --- | --- |
| Status | "Assigned", "Warning", "Failed" |
| Mode | "Standard", "Plus" |

## Retention

An entry stays in the log for 60 days after the guest's departure; then LeoFlex deletes it. The widget figures are not
affected.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "There is currently no active automatic room assignment for this property." | The module is not active for the hotel. | Check under "Modules", see [Activate and manage modules](../account/modules.md). |
| "The logs could not be loaded." | LeoFlex could not be reached. | Click "Retry". |
| "No log entries match the current filter." | The filters exclude every entry. | Click "Remove all filters". |

## What this function does not do

- The log changes nothing: an assignment cannot be repeated or undone from here.
- It does not show assignments someone made by hand in apaleo.

## Related pages

- [Settings](settings.md) – the rules of room assignment Plus
- [Notifications](../account/notifications.md) – be told about warnings and failures
