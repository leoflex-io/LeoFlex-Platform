---
title: Reservations of the AI concierge
summary: The "Bookings" page under Messaging – every booking the AI concierge created in apaleo, with its rooms, the status from apaleo and the payment status.
description: "Reservations of the AI concierge under Messaging › Bookings: every booking the AI created in apaleo, with rooms, status from apaleo and payment status."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Reservations of the AI concierge

**Messaging › Bookings** lists every booking the AI concierge created in apaleo for a guest. One row is one booking;
its rooms (the reservations in apaleo) are listed below it when expanded. LeoFlex reads status and payment from
apaleo each time the page opens.

## Prerequisites

- Messaging with the "AI Concierge" plan. Without it the "Bookings" entry is missing.
- The AI concierge may make reservations: "Allow new reservations" is switched on for the hotel, see
  [AI concierge](ai-concierge.md#actions-permissions).

## The list

![The "Bookings" page with three bookings. Frame 1 marks the search field, frame 2 the expanded arrow of booking LF-2511-0039 of Erika Musterfrau with two rooms, frame 3 the payment status "Link sent", €1,236.00 open, of the booking of Max Mustermann, frame 4 the arrow "Open booking in apaleo".](bilder/reservations.png)

Frame 1 marks the search, frame 2 the arrow that expands a booking, frame 3 the payment status, frame 4 the way to
apaleo.

| Column | Meaning |
| --- | --- |
| "Booked at" | When the AI concierge booked. |
| "Reference" | The number LeoFlex keeps the booking under. |
| "apaleo booking" | The booking number in apaleo. |
| "Guest" | The guest the booking was made for. |
| "Arrival", "Departure" | Earliest arrival and latest departure of the rooms. |
| "Rooms" | Number of rooms. |
| "Price" | Total price of the booking. |
| "Status" | Status of the rooms in apaleo; if the rooms have different statuses, each status is preceded by its count, for example "1 × Cancelled". |
| "Payment" | Payment status and amount, see below. |
| Arrow on the right (frame 4) | "Open booking in apaleo". |

In a narrow window "Booked at", "apaleo booking", "Departure" and "Rooms" only appear after expanding.

Expanded (frame 2), each booking shows its rooms:

| Column | Meaning |
| --- | --- |
| "apaleo reservation" | The reservation number in apaleo. |
| "Arrival", "Departure", "Price", "Status" | The details of this room. |
| "Adults (children)" | Occupancy, for example "2 (+1)". |
| "Payment" | Payment status of this room; "Payment through the booking" if it is paid with the whole booking. |
| Arrow on the right | "Open reservation in apaleo". |

## Searching and filtering

| Control | Effect |
| --- | --- |
| "Search" | Reference, apaleo number or guest name. |
| "Filter" › "Arrival" | Only bookings arriving in the chosen "Arrival range". |
| Column headers "Booked at", "Guest", "Arrival", "Departure" | Sort. |

Active filters appear as chips above the list; the cross on a chip removes it.

## Status

| Status | Meaning |
| --- | --- |
| "Confirmed" | The reservation stands; the guest has not arrived yet. |
| "In house" | The guest is checked in. |
| "Checked out" | The guest has checked out. |
| "Cancelled" | The reservation was cancelled. |
| "No-show" | The guest did not show up. |
| "Unknown" | apaleo returned no status. |

## Payment

LeoFlex reads the payment status from the folios in apaleo. LeoFlex reads refunds twice a day, at 5:00 am and 5:00
pm.

| Payment status | Meaning |
| --- | --- |
| "Paid" | The amount is paid in full. |
| "Partially paid" | Part is paid; the open rest is shown below. |
| "Open" | Due and not paid. |
| "Link sent" | The AI concierge sent the guest a payment link. |
| "Link prepared" | A payment link has been created but not sent yet. |
| "Due, link pending" | The payment is due, a link is still missing. |
| "Nothing due now" | Under the rate's conditions nothing has to be paid yet. |
| "Nothing to pay" | There is no amount. |
| "Credit" | The guest paid more than was charged. |
| "Refunded", "Partly refunded" | apaleo refunded the amount fully or partly. |
| "Payment requirement unknown" | LeoFlex cannot determine whether anything is due. |
| "Not checked in apaleo" | LeoFlex was not allowed to read the folios and shows the AI concierge's own status. |

### Checking a payment again

If a room has an open amount, its row shows "Check payment and prepare link".

1. Expand the booking.
2. Click "Check payment and prepare link". LeoFlex reads the payment again from apaleo and creates a payment link if
   one is due.
3. If a link is due, "Open payment link" appears. Pass the link on to the guest yourself if needed.

## Common errors

| Message | Cause | Solution |
| --- | --- | --- |
| "No bookings yet — as soon as the AI concierge books, they appear here." | The AI concierge has not booked yet. | – |
| "Payment could not be checked again. Check your permissions and the reservation in apaleo." | apaleo refused the check. | Check the [apaleo permissions](../account/apaleo-permissions.md); look at the reservation in apaleo. |

## What this function does not do

- The list shows no bookings that a staff member or a portal created; those are in apaleo or in the
  [Channel Manager](../channel-manager/bookings.md).
- A booking cannot be changed or cancelled here; the arrow leads to apaleo for that.

## Related pages

- [AI concierge](ai-concierge.md) – what the AI may book
- [Conversation](conversation.md) – where the guest booked
