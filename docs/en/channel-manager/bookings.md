---
title: Channel Manager bookings
summary: The booking list under Channel Manager › Bookings – columns, statuses, search and filters, the rooms of a booking with their status in apaleo, the actions, assigning a booking to an apaleo booking, and cancellation and no-show.
description: "Channel Manager bookings: status and filters, rooms with their status from apaleo, assigning an apaleo booking, failed imports, cancellation and no-show."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Bookings

Channel Manager › Bookings lists every booking a portal sent to LeoFlex, with its state in apaleo. Here the hotel sees
whether a booking has arrived in apaleo, how it is paid and what is still to do. The list updates by itself as soon
as a booking arrives.

## The booking list

![The "Bookings" page of Alpenblick Innsbruck. Frame 1 marks the note "1 booking needs an assignment" with the button "Show only these", frame 2 the search field "Search bookings" and "Filter". Below it the list with the columns Time, Guest, Amount, Payment and Status. Frame 3 marks the arrow on the left of the first row, frame 4 its status "Imported", frame 5 the button "Assign" in the row of James Miller with the status "Assignment required". In the last row, "Not imported into apaleo" stands in red below Lukas Bauer.](bilder/bookings-overview.png)

| No. | Area | Meaning |
| --- | --- | --- |
| 1 | Assignment note | Appears while bookings wait for an assignment. "Show only these" filters the list to them. See [Assign a booking](#assign-a-booking). |
| 2 | Search and filter | Searches for the portal's booking number, the reservation number in apaleo or the guest name; filters by status, source, time, arrival and departure. |
| 3 | Arrow | Expands the row: source, booking numbers and the rooms of the booking, see [The rooms of a booking](#the-rooms-of-a-booking). |
| 4 | Status | The booking's state in LeoFlex, see the table below. |
| 5 | Assign | Only with "Assignment required": opens the dialog "Assign booking". |

| Column | Content |
| --- | --- |
| Time | When the portal's last message about this booking arrived (new, change, cancellation). The newest is on top. |
| Source | The portal. |
| OTA booking | The portal's booking number. |
| apaleo booking | The booking number in apaleo; empty while the booking is not in apaleo. |
| Guest | The guest's name and the number of reservations (rooms) that still apply. |
| Amount | What the hotel gets for the booking: the sum of its rooms, see [The rooms of a booking](#the-rooms-of-a-booking). "not available" when apaleo does not answer right now. |
| Payment | How it is paid and how far the payment has got, see [Payments](payments.md#payment-state-in-the-booking-list). |
| Status | See below. |

In a narrower window, "Source", "OTA booking" and "apaleo booking" move into the expanded part of the row.

### Status of a booking

| Status | Meaning |
| --- | --- |
| Pending | LeoFlex is writing the booking into apaleo. |
| Imported | The booking is in apaleo. |
| Modified | The portal changed the booking; LeoFlex has applied the change in apaleo. |
| Cancelled | The portal cancelled the booking. |
| No-show | The guest did not arrive: set to no-show in apaleo, or the portal cancelled after the arrival day. |
| Assignment required | LeoFlex found no unique apaleo booking for a change or cancellation. See [Assign a booking](#assign-a-booking). |
| Failed | The booking is not in apaleo. The reason stands in red below the guest: "Not imported into apaleo: …". |
| Mapping required | Older bookings that waited for a service to be mapped. New bookings no longer get this status. |

## Search and filter

1. In the field "Search bookings", enter a booking number, a reservation number or a name.
2. Click "Filter" and choose an area: "Status", "Source", "Time", "Arrival" or "Departure".
3. Tick values or choose a date range.

Every filter set appears as a field above the list; its cross removes it, "Remove all filters" removes all of them.
Under "Source", the list shows the bookings of every portal ticked.

## The rooms of a booking

The arrow on the left expands a booking. Each room has a row; LeoFlex reads its status fresh from apaleo when the
booking is expanded, and again as soon as the booking changes while it is expanded – for example when the portal
cancels it.

![The expanded booking of Giulia Rossi with the amount €575.00 and "2 reservations": source Booking.com, OTA booking 4711000097, apaleo booking ALPBAAAD. Below it three rooms from 26 Nov to 28 Nov 2026, each "Single Room · Flexible": Giulia Rossi and Marco Rossi with status "In house" at €230.00 each and an arrow, Lucia Rossi greyed out with "No-show", €115.00 and no arrow.](bilder/booking-rooms.png)

| Column | Content |
| --- | --- |
| Arrival, Departure | The room's stay. Rooms of one booking can have different dates. |
| OTA reservation | The room's number at the portal. "OTA" on narrow screens. |
| apaleo reservation | The reservation number in apaleo. "apaleo" on narrow screens. |
| Guest | The guest of this room. |
| Room / Rate | Room category and rate in apaleo. |
| Status | The status in apaleo: "Confirmed", "In house", "Checked out", "Cancelled" or "No-show". A dash when apaleo does not answer right now ("The status from apaleo is not available right now."). |
| Amount | What the hotel gets for the room: for a room that applies its amount according to the portal, for a cancelled or no-show room the cancellation or no-show fee on its folio in apaleo, €0.00 without a fee. |
| Arrow | Opens the reservation in apaleo in a new window. |

A room's status can differ from that of the booking. In the picture the booking is "Imported", but one room is
"No-show": if one room of several is cancelled or set to no-show in apaleo, the booking stays active and the room
stays in the list.

### Greyed-out rooms

A room that no longer applies is shown greyed out. It has no action, not even the arrow to apaleo, and does not count
towards the reservations under the guest. This applies to every room that

- was cancelled or set to no-show in apaleo,
- was cancelled by the portal with the whole booking, also after a no-show reported to Booking.com,
- was taken out of the booking by the portal in a modification.

The status shows what apaleo says about the reservation right now. Rooms a portal took out of a booking before
27 Nov 2026 are not listed.

### The amount

The amount shows what the hotel gets. A room that applies shows its amount, a greyed-out room the cancellation or
no-show fee on its folio in apaleo – no matter whether LeoFlex, the portal or the hotel posted it. The booking's amount
is the sum of its rooms; in the picture €230.00 + €230.00 + €115.00 no-show fee = €575.00. LeoFlex reads the fees
directly from apaleo; a fee the hotel posts or changes in apaleo shows up within a minute. When apaleo does not answer
right now, "not available" is shown. What happened to the money is shown in the "Payment" column, see
[Payments](payments.md#payment-state-in-the-booking-list).

## The menu of a booking

The three dots at the end of a row open the menu. What is not possible for the booking is shown in grey.

![The menu of Max Mustermann's booking: "Charge payment now", grey "Run refund now", "View in apaleo", grey "Report no-show" and "Report invalid card".](bilder/booking-menu.png)

| Entry | When possible | What it does |
| --- | --- | --- |
| Run import again | The import failed. | Writes the latest state of the booking into apaleo again. |
| Charge payment now | A charge of the virtual credit card is planned. | Charges the card at once instead of at the planned time, see [Payments](payments.md#charge-payment-now). |
| Run refund now | A refund is waiting. | Runs the refund at once instead of after the waiting time. |
| View in apaleo | The booking is in apaleo. | Opens the booking in apaleo in a new window. |
| Report no-show | Booking.com only, from the arrival day until 48 hours later. | See [Report no-show](#report-no-show). |
| Report invalid card | Booking.com only, booking with a credit card. | Tells Booking.com that the guest's card cannot be charged. Booking.com decides what happens next. |
| Delete import | The import failed. | See [Import failed](#import-failed). |

For a cancelled booking and a no-show, none of these actions is possible except "View in apaleo" and
"Run refund now".

## Report no-show

"Report no-show" sets the reservations in apaleo to no-show and reports the no-show to Booking.com. Booking.com
answers with a cancellation that carries the no-show fee; LeoFlex then posts the fee as for any cancellation, see
[Payments](payments.md#cancellation-and-no-show).

The action does not ask first and cannot be undone. If the hotel or the night audit sets a whole Booking.com booking
to no-show in apaleo, LeoFlex reports it to Booking.com as well; the action is not needed for that.

## Assign a booking

After a change of channel manager, apaleo holds bookings that the previous channel manager created. When the guest
changes or cancels such a booking at the portal, LeoFlex looks for the matching booking in apaleo. If LeoFlex finds
no unique one, the booking waits with "Assignment required", and the hotel gets the notification "Booking could not
be assigned". LeoFlex always creates a new booking by itself.

1. Click "Assign" in the row, or "Show only these" in the note and then "Assign".
2. Check the portal's booking at the top (frame 1).
3. Under "Suggestions from apaleo", click the matching booking (number 3). If it is missing, enter at least
   3 characters in the field "Search apaleo" (frame 2) and press Enter.
4. If the booking has several rooms, check the reservation in apaleo for each room under "Assign rooms".
5. Click "Assign" (frame 5).

![The dialog "Assign booking". Frame 1 marks the Booking.com booking 4711000099 with "Change waiting", guest James Miller, arrival Dec 3, 2026, departure Dec 5, 2026, 1 × Double Room Standard · Flexible, 356.00 EUR. Below it the note that the portal booking counts and LeoFlex overwrites the stay, guests and prices of the chosen apaleo booking. Frame 2 marks the field "Search apaleo". Below it the "Suggestions from apaleo"; number 3 stands at the choice of the suggestion ALPBAAAA with "Booking number matches", "Stay differs", "Guest matches" and "Room count matches". Frame 4 marks "Create new in apaleo", frame 5 "Assign".](bilder/booking-assignment.png)

Each suggestion shows what matches: "Booking number matches", "Stay matches", "Guest matches", "Room count matches"
in green, differences as "… differs" in orange.

The portal booking counts. When assigning, LeoFlex overwrites the stay, guests and prices of the chosen apaleo
booking without charging anything. For a cancellation, LeoFlex cancels the chosen apaleo booking.

If the booking does not exist in apaleo:

| Button | When | Effect |
| --- | --- | --- |
| Create new in apaleo (frame 4) | change | LeoFlex creates the booking anew, with payment or card charge. Choose it only if the booking is really missing in apaleo – otherwise it becomes a double booking. |
| Not in apaleo – close | cancellation | LeoFlex marks the cancellation as done and changes nothing in apaleo. |

Both ask first.

## Import failed

If LeoFlex could not write a booking into apaleo even after several attempts, it stands in the list with "Failed",
and the reason stands below the guest: "Not imported into apaleo: …". The reason comes from the system.

| Approach | When |
| --- | --- |
| Fix the reason, then "Run import again" in the menu | The reason can be fixed, for example a missing mapping or a wrong currency at the portal. |
| "Delete import" in the menu | The hotel creates the booking in apaleo itself. LeoFlex removes it from the list and no longer imports it. |

"Delete import" asks first. If the guest changes or cancels the booking later, it comes back as a new booking.

## Cancellation and no-show

### Cancellation at the portal

| Situation in apaleo | What LeoFlex does |
| --- | --- |
| Reservation confirmed, arrival today or later | Cancels the reservation. On the arrival day itself apaleo allows neither cancellation nor no-show; LeoFlex then sets the reservation to no-show shortly after midnight. |
| Reservation confirmed, arrival passed | Sets the reservation to no-show. |
| Guest in house or checked out | Changes nothing. The hotel gets the notification "Cancellation could not be applied". |

LeoFlex then posts the portal's fee and refunds the rest, provided "Automatically process cancellations & no-shows" is
on for the portal, see [Payments](payments.md#cancellation-and-no-show).

### Cancellation or no-show directly in apaleo

If the hotel cancels a reservation in apaleo or sets it to no-show (also in the night audit), the hotel has
priority. LeoFlex waits five minutes and steps in only if nobody has settled it in apaleo yet, see
[Payments](payments.md#cancellation-or-no-show-in-apaleo). The hotel gets the notification "Reservation cancelled
directly in apaleo".

A cancellation in apaleo does not reach the portal. The hotel also cancels the booking in the portal's extranet,
otherwise it stays there.

### Changes after check-in

Once a guest has checked in, LeoFlex applies only:

| Change | What happens |
| --- | --- |
| New credit card | LeoFlex takes over the card; if nothing has been charged yet, LeoFlex plans the charge again. |
| Shorter stay | Applied, but not before today. |
| Longer stay | Applied, in the same room if it is free. |
| Guest data and everything else | Not applied. |

What cannot be applied is reported by the notification "In-house change needs attention". A change that arrives after
check-out or after a cancellation is not applied ("Booking change could not be applied").

## Common errors

| Message | Cause | Fix |
| --- | --- | --- |
| "Not imported into apaleo: The booking is in USD, but the property books in EUR. …" | The portal lists the hotel in another currency. | Have the portal change the currency, then "Run import again". |
| "The booking is being processed or has been settled in the meantime. The view has been refreshed." | A new message from the portal arrived during the assignment, or someone else assigned it. | Check the refreshed list. |
| "This apaleo booking cannot be linked – …" | The apaleo booking has changed or already belongs to another booking. | Choose another suggestion or search. |
| "Could not report the no-show." | Booking.com rejected the report. | Report the no-show in the Booking.com extranet. |

## What this page does not do

- Create or change bookings: that happens at the portal or in apaleo.
- Show guest messages: they are in the [Inbox](../messaging/inbox.md) of the Messaging module.

## Related pages

- [Payments](payments.md) – the "Payment" column, charge, refund
- [Connect portals](portals.md#import-future-reservations) – take over bookings from the previous channel manager
- [Log and jobs](logs.md) – what LeoFlex did with a booking in the background
