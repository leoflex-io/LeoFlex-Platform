---
title: Guest registration log
summary: Read, search and filter the guest registration log – every transmission to the provider with dispatch, process step, registration sheet, status and message.
description: "Guest registration log: read, search and filter every transmission to the provider with its dispatch, process step, registration sheet, status and message."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Guest registration log

The log shows every transmission to the provider: automatic at check-in and check-out, sent, updated or cancelled by
hand. Here you see what the provider answered to a registration.

## Requirements

- Guest registration is booked for the hotel.
- The user is an account administrator in apaleo.

## Open the log

1. In the navigation, choose the hotel as context.
2. Click "Logs" › "Guest registration".

From the page "Guest registrations", "Show protocol" in a reservation's action menu leads straight here, already
filtered. The newest entries are at the top.

![The log "Guest registration" of Alpenblick Innsbruck. Frame 1 marks the search field "Search logs" and the button "Filter", frame 2 the opened area of a row with "Dispatch: Manual send, Check-in" and "Registration sheet: 120245", frame 3 the status "Completed" of the same row, frame 4 the log text "The provider did not answer in time." with "Check-in / Reservation/Send" of the first row.](bilder/logs-overview.png)

| No. | Area | Purpose |
| --- | --- | --- |
| 1 | Search and filter | Search entries; filter by status and dispatch. |
| 2 | Dispatch and registration sheet | How the transmission was triggered, and under which number. In a narrow window behind the arrow at the start of the row. |
| 3 | Status | The result of the transmission. |
| 4 | Log | The provider's message or the process step, below it step, event and error code. |

## Columns

| Column | Content |
| --- | --- |
| Occurred | Date and time of the transmission. |
| Dispatch | Who triggered it, see the next table; below it the process step: "Check-in", "Check-out", "Check-in reverted" or "Pre-registration". |
| Reservation | The reservation number; for a travel group its ID below. |
| Primary guest | The primary guest's name. |
| Registration sheet | The registration number; "-" if none was given out. |
| Status | "New", "Completed", "Warning" or "Failed". |
| Log | The provider's message; without one, the process step. Below it step, event from apaleo and, if any, an error code. |

Providers and processing mostly write their messages in English.

### Dispatch

| Dispatch | Meaning |
| --- | --- |
| "Webhook" | Automatic, because apaleo reported an event, for example a check-in. |
| "Manual send" | Someone clicked "Send registration", "Register" or "Pre-registration". |
| "Manual resend" | A registration was sent again. |
| "Manual update" | Someone clicked "Update registration". |
| "Manual cancellation" | Someone clicked "Cancel registration". |
| "Automatically registered on its own" | LeoFlex registered the last remaining member of a travel group on its own, because the others did not arrive or cancelled. |
| "Automatic update" | LeoFlex updated a travel group's registration without no-shows or cancelled reservations. |
| "Automatic cancellation" | LeoFlex cancelled a registration because the reservation became a no-show or was cancelled. |

### Status

| Status | Meaning | What to do |
| --- | --- | --- |
| "New" | The transmission is still running. | Wait. |
| "Completed" | The provider accepted the transmission. | Nothing. |
| "Warning" | Processed, but with a note, for example the event of a travel group member for which nothing is sent because the group is registered together. | Read the text under "Log". |
| "Failed" | The provider rejected or could not be reached. LeoFlex repeats automatic transmissions about every 30 minutes. | Fix the reason, then "Send registration" under [Guest registrations](status.md). |

## Search and filter

1. In "Search logs" type a reservation number, a name or a registration number.
2. For filters click "Filter" and choose "Status" or "Dispatch".
3. Click the values you want. "Select all" and "Clear selection" apply to the open filter.

Every active filter shows as a chip below the search; "Remove all filters" removes all.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "There is currently no active guest-registration module for this property." | The module is not active for the hotel. | Check under "Modules", see [Activate and manage modules](../account/modules.md). |
| "The guest-registration logs could not be loaded." | LeoFlex could not be reached. | Click "Retry". |
| "No guest-registration logs match the current filter." | The filters exclude every entry. | Click "Remove all filters". |

## What this function does not do

- The log sends nothing; registrations are sent under [Guest registrations](status.md).
- It shows no guest data apart from the primary guest's name.

## Related pages

- [Guest registrations](status.md) – registration state and actions
- [Notifications](../account/notifications.md) – be told about failed registrations
