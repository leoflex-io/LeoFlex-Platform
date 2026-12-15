---
title: Webhook Queue
summary: Check the events apaleo reports to LeoFlex, restart or complete failed ones and reconcile the account's webhooks with apaleo.
description: "Webhook Queue in LeoFlex: check the events apaleo reports to LeoFlex, restart or complete failed entries and reconcile the account's webhooks with apaleo."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Webhook Queue

apaleo reports every change that concerns a module – a new reservation, a check-in, a closed folio – to LeoFlex as a
webhook. The "Webhook Queue" shows these messages and whether LeoFlex has processed them. It helps when searching for
errors: a failed entry explains why a module did not react to a reservation.

## Requirements

- Account administrator in apaleo.
- Webhooks are set up in apaleo for the account. Otherwise the entry is missing from the navigation.

## The page

1. Click "Webhook Queue" in the navigation.

![The "Webhook Queue" page with six entries of Nov 27, 2026, for example Reservation/reservation-created for Alpenblick Innsbruck with status "Completed" and Reservation/reservation-checked-in with status "Failed". Frame 1 marks "Reconcile webhooks" and "Refresh", frame 2 the status "Failed", frame 3 the menu with three dots in that row.](bilder/webhooks-overview.png)

| Column | Meaning |
| --- | --- |
| Occurred | When the message arrived; the list is sorted by it, newest first. |
| Webhook | Area and event, for example `Reservation/reservation-created`, below it the sender (apaleo). |
| Hotel | The hotel of the message, or "Account-wide". |
| Module | The module that processes the message, or "Core". |
| Signature | "Signed", "Unsigned" or "Signature error": whether the message carried LeoFlex's signature. |
| Status | "New" (waiting), "In Progress", "Completed" or "Failed". Hovering over "Failed" shows the reason. |

In a narrow window, "Module" and "Signature" are behind the arrow at the left of the row. New messages appear on their
own; "Refresh" reloads the list. The search and "Filter" (status, provider, hotel) narrow the list.

## Handle a failed entry

1. Click the three dots in the row (frame 3).
2. "View payload" shows the message as apaleo sent it: provider, event, external event ID and content.
3. "Restart" puts the entry back into the queue; LeoFlex processes it again.
4. "Mark complete" closes an entry that should not be processed any more, for example because the reservation was
   handled manually in the meantime. The "Mark webhook as complete" dialog asks again; "Mark as complete" is final.

![The menu of a failed entry with "View payload", "Restart" and "Mark complete".](bilder/webhooks-row-menu.png)

"Restart" and "Mark complete" exist only for "Failed". For room assignment entries, "Open log" leads to the room
assignment log with this reservation.

## Reconcile webhooks

"Reconcile webhooks" (frame 1) checks the account's webhooks in apaleo: LeoFlex creates missing ones, removes obsolete
ones and signs the rest for future deliveries. LeoFlex then reports "The apaleo webhooks were reconciled: …".

Start the reconciliation when entries show "Unsigned" or "Signature error", or when a module does not react to
reservations and no messages about them arrive in the list.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "The webhook could not be restarted." | The entry could not be queued again. | Try again later. |
| "The apaleo webhooks could not be reconciled." | apaleo could not be reached, or rights are missing. | Check [apaleo permissions](apaleo-permissions.md) and reconcile again. |
| "No payload is stored for this webhook." | The message's content is no longer stored. | Nothing to do; status and reason stay visible. |
| An entry stays "Failed" after "Restart" | The cause persists, for example a missing setting in the module. | Read the reason by hovering and fix it in the module; otherwise [send a support request](../help/support-request.md). |

## What this function does not do

- Create webhooks in apaleo manually: "Reconcile webhooks" does that.
- Change the reservation itself: use apaleo.

## Related pages

- [apaleo permissions](apaleo-permissions.md) – the rights LeoFlex needs in apaleo
- [Notifications](notifications.md) – notices for unsigned webhooks
