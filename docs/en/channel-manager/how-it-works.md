---
title: How the Channel Manager works
summary: What the Channel Manager transfers between apaleo, Channex and the portals – availability, prices and restrictions out, bookings and payments in – and what it does not do.
description: "How the Channel Manager works between apaleo, Channex and the portals: availability, prices and restrictions go out, bookings and payments come in."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# How the Channel Manager works

apaleo stays the only place where the hotel maintains rooms, prices and reservations. The Channel Manager carries this
data to the portals and brings the portals' bookings back into apaleo. Between them sits Channex, a service that holds
the connection to each portal.

## Who is involved

| Who | Role |
| --- | --- |
| apaleo | The hotel software. It holds room categories, rates, prices, availability, restrictions, reservations and invoices. |
| LeoFlex | Reads from apaleo, sends to Channex, writes the bookings into apaleo and records the payments. |
| Channex | The distributor between LeoFlex and the portals. The hotel does not deal with Channex; LeoFlex sets everything up. |
| Portals | Booking.com, Expedia, Airbnb, HRS, HyperGuest, Feratel. This is where guests book. |

## What goes out: from apaleo to the portals

| Data | What exactly |
| --- | --- |
| Availability | How many rooms of a category are still free on a night. |
| Prices | The price of each rate per night and, where the portal asks for it, per number of guests. |
| Restrictions | Minimum stay, maximum stay, closed to arrival, closed to departure and stop sell – as they are set in apaleo. |

On the way, LeoFlex applies the price adjustments: first the global one from the settings, then the portal's own. See
[Set up](setup.md#price-adjustment) and [Connect portals](portals.md#price-adjustment-of-a-portal).

### When LeoFlex sends

| Occasion | What happens |
| --- | --- |
| A change in apaleo | apaleo reports changed prices, availability or restrictions with a short delay; LeoFlex forwards them at once. |
| Every night | LeoFlex compares all prices, availability and restrictions in full. |
| Saving the settings | After every save of the settings, LeoFlex sends everything again, because the price format or price adjustment may have changed. |
| "Refresh prices and availability" | The same by hand, under Settings › Channel Manager. |
| "Synchronize master data" | New room categories and rates from apaleo are taken over and can then be chosen in the mapping. |

A portal sells only what the [mapping](mapping.md) links to a room category and rate in apaleo.

## What comes in: from the portals into apaleo

| Event at the portal | What LeoFlex does in apaleo |
| --- | --- |
| New booking | Creates a booking with one reservation per room. Guest, stay, rate, nightly prices and extras come from the portal. The portal's booking number is stored as the external number of the reservation. |
| Change | Brings the booking up to the portal's state: stay, guests, prices, added or removed rooms. After check-in LeoFlex changes only what apaleo still allows, see [Bookings](bookings.md#changes-after-check-in). |
| Cancellation | Cancels the reservations. If the cancellation arrives after the arrival day, LeoFlex sets them to no-show. LeoFlex posts the fee the portal reports on the invoice, as long as "Automatically process cancellations & no-shows" is on for the portal. |
| Payment | Records the portal's payment or charges the virtual credit card, see [Payments](payments.md). |
| Guest message | Communication plan only: the message appears in the [Inbox](../messaging/inbox.md) of the Messaging module. |

The bookings are then listed under Channel Manager › Bookings, see [Bookings](bookings.md).

## What the Channel Manager does not do

- It keeps no prices or availability of its own. What the portal shows comes from apaleo.
- It converts no currency. Portal and hotel must work in the same currency; LeoFlex does not write a booking in
  another currency into apaleo.
- It cannot cancel a booking at the portal when the hotel cancels it in apaleo. The hotel then also cancels it in the
  portal's extranet.
- It keeps no copy of guest data or credit cards. The data is in apaleo; LeoFlex stores the reference to the
  reservation.

## Related pages

- [Set up](setup.md) – the order of the setup and all settings
- [Mapping](mapping.md) – what a portal may sell
- [Payments](payments.md) – virtual credit cards, bank transfers, refunds
