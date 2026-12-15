---
title: Payments in the Channel Manager
summary: How LeoFlex processes the payments of portal bookings – charging virtual credit cards, posting the portals' payments, fees and refunds on cancellation and no-show –, what the hotel does itself and how card data is protected.
description: "Payments in the Channel Manager: charge virtual credit cards through apaleo Pay, post the portals' payments, cancellation and no-show, card data protection."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Payments

With every booking the portal reports who collects the money: the portal itself or the hotel. If the portal collects,
LeoFlex posts the payment on the invoice in apaleo or charges the virtual credit card the portal issues to the hotel.
If the hotel collects, LeoFlex does nothing. All of this happens only while the switches for it are on.

## The switches

| Switch | Where | Default | Effect |
| --- | --- | --- | --- |
| Process bank transfers automatically | Settings › Channel Manager › Basic settings | on | Main switch for posting the payments a portal has collected. |
| Post this portal's payments automatically | Portals › Edit › Configuration | on | The same switch per portal; only for Booking.com, Expedia and Airbnb. Both must be on. |
| Process virtual credit cards automatically | Settings › Channel Manager › Basic settings | off | Charges virtual credit cards through apaleo Pay. |
| Automatically process cancellations & no-shows | Portals › Edit › Configuration | on | Posts the fee on cancellation and no-show and refunds the rest. |

Where the switches are is shown in [Set up](setup.md#basic-settings) and
[Connect portals](portals.md#the-settings-of-a-portal).

## Who collects

| Payment type | Portals | Who has the money | What LeoFlex does |
| --- | --- | --- | --- |
| Virtual credit card | Booking.com, Expedia | The portal collected from the guest and issues the hotel a card over the amount. | Charges the card as soon as it is valid, see [Virtual credit cards](#virtual-credit-cards). |
| Bank transfer | Booking.com and Expedia when they collect themselves | The portal transfers the money to the hotel later. | Posts the payment on the invoice in apaleo, see [Post the portals' payments](#post-the-portals-payments). |
| Airbnb payout | Airbnb | Airbnb pays the host. | As for the bank transfer. |
| Guest's credit card | HRS and HyperGuest (they supply only the guest's card); every portal when the guest pays at the hotel | The hotel collects on site. | Nothing. LeoFlex never charges a guest's card. |
| Pay at the property | HRS, HyperGuest, Feratel and every portal without prepayment | The hotel collects on site. | Nothing. |

### The amount

LeoFlex always posts and charges the amount the portal reported – that is, what the guest paid at the portal. The
balance of the invoice in apaleo does not count. What is added in apaleo stays open on the invoice and is collected at
the hotel: a city tax calculated by apaleo, or extras the hotel books later.

With Expedia, the virtual card is loaded with the amount after commission; LeoFlex charges only this amount.

## Payment state in the booking list

The "Payment" column under Channel Manager › Bookings shows with an icon how it is paid and with a label how far the
payment has got.

![The booking list with one booking per payment state: Max Mustermann "Scheduled", Helena Schmid "Card not active yet", Tomasz Nowak "Failed", Clara Weiss with the icon for pay at the property and no label, Erika Musterfrau "Charged", Sophie Martin "Recorded", Jan Novák with the card icon and no label, Giulia Rossi "Partly refunded" and Anna Berger "Refunded" with the status "Cancelled", both with the info icon beside it.](bilder/payments-states.png)

| Icon | Meaning |
| --- | --- |
| Card in a frame | Virtual credit card |
| Card | Guest's credit card |
| Bank with arrow | Bank transfer or Airbnb payout |
| Banknotes | Pay at the property |

| Label | Meaning |
| --- | --- |
| Scheduled | The charge of the virtual card is scheduled. |
| Charge in progress | apaleo is running the charge right now. |
| Card not active yet | The bank declined temporarily; the next attempt is scheduled. |
| Charged | The virtual card is charged. |
| Recorded | The portal's payment is posted on the invoice in apaleo. |
| Failed | The charge failed for good. The hotel collects the payment itself. |
| Partly refunded | Part of the charge went back to the card, for example for a cancelled room. The info icon beside it opens the [payment history](#payment-history). |
| Refunded | The whole charge went back to the card. The info icon beside it opens the [payment history](#payment-history). |
| no label | Nothing to do for LeoFlex, for example with pay at the property. |

### Payment history

The payment history shows when what was charged and when how much was refunded, and what the hotel retains. It shows
why a booking reads "Partly refunded" or "Refunded".

1. Under Channel Manager › Bookings, in the "Payment" column, click the info icon ("Show payment history") beside
   "Partly refunded" or "Refunded".
2. The "Payment history" dialog opens and reads the payments from apaleo at that moment.

![The "Payment history" dialog of booking 4711000097: three "Charged" rows of Nov 26, 2026, 6:00 AM, for rooms ALPBAAAD-1 to -3 with €230.00 each by Visa, one "Refunded" row of Nov 27, 2026, 3:36 AM, for ALPBAAAD-3 with €115.00. Below: Charged €690.00, Refunded €115.00, Retained €575.00.](bilder/payments-history.png)

| Column | Meaning |
| --- | --- |
| Date | When the payment or refund was posted in apaleo. |
| Room | The reservation in apaleo whose invoice carries it. "Booking": the invoice of the whole booking. |
| Transaction | "Charged": money taken. "Refunded": money given back. |
| Payment method | How apaleo records the payment, for example Visa or Airbnb. |
| Amount | The amount of this payment or refund. |

| Total | Meaning |
| --- | --- |
| Charged | All charges together. |
| Refunded | All refunds together. |
| Retained | Charged minus refunded: what the hotel keeps, for example the cancellation or no-show fee. |

In the picture, three rooms of €230 each are charged. One room was a no-show with a €115 fee; the rest of that room,
€115, went back to the card. €575 is retained – the same amount as in the "Amount" column.

- The history shows everything apaleo holds on the booking's invoices, including payments and refunds the hotel posted
  there itself.
- A payment moved to another invoice in apaleo is listed once.
- LeoFlex does not store the history. Every opening asks apaleo again.

| Message | Cause | What to do |
| --- | --- | --- |
| "The payment history is not available right now. LeoFlex reads it from apaleo when you open it – please open it again later." | apaleo did not answer, or not completely. The dialog then shows no amount. | Open it again later. If the message stays, look at the booking's invoices in apaleo. |
| "apaleo holds no payment for this booking." | There is no payment on the booking's invoices. | Check the booking's invoices in apaleo. |

## Virtual credit cards

### Requirements

- apaleo Pay is set up for the hotel.
- "Process virtual credit cards automatically" is on, see [Set up](setup.md#switch-on-virtual-credit-cards).
- The portal was connected when apaleo Pay was already set up. If apaleo Pay came later,
  [send a support request](../help/support-request.md).
- LeoFlex has enabled card processing for the account. There is no switch for this in the dashboard; support can tell.
- apaleo has stored a card with the booking.

### When LeoFlex charges

The first attempt runs at the latest of these times:

| Time | Why |
| --- | --- |
| 6:00 hotel time on the day from which the card is valid | Booking.com activates the card by the hotel's midnight; the money can come later. |
| the time the portal names for the card | Expedia names an exact time. |
| 30 minutes after the booking arrived | For a booking for today the portal needs some time to load the card. |

If the bank declines temporarily (card not active yet, insufficient balance, generic decline, bank not reachable),
LeoFlex tries again according to the settings "Retry failed charge" and "Delay between attempts", never after 8:00 on
the departure day. LeoFlex never retries a final decline (card expired, blocked, invalid). Each card is declined at
most five times; after that LeoFlex no longer tries it.

Every declined attempt triggers a notification. If the last attempt failed, the notification "Virtual credit card
charge failed" arrives, and "Failed" stands in the "Payment" column. The hotel then collects the payment itself and
checks the invoice in apaleo first.

### How LeoFlex charges

- LeoFlex has the card authorized once through apaleo Pay over the total amount and then posts each room's amount on
  that room's invoice.
- If someone at the front desk has already charged the card in apaleo, LeoFlex deducts it: every card payment on the
  invoice counts. If nothing is open any more, LeoFlex does not charge.
- If the portal changes the booking, LeoFlex charges a higher amount after five minutes and refunds a lower one to the
  card.
- If a room is cancelled before it is charged, LeoFlex does not charge it; what the authorization still holds for it
  LeoFlex releases.

### Charge payment now

In a booking's menu, "Charge payment now" runs the scheduled charge at once instead of waiting for the scheduled time.
It is the same charge: what is already paid by card is not charged again; a decline counts towards the five; the next
attempt stays at the scheduled time. The entry is possible only while a charge is scheduled.

## Post the portals' payments

If Booking.com, Expedia or Airbnb collects from the guest, LeoFlex posts the payment on the invoice of each
reservation in apaleo during the import, with the portal's payment method. This is a posting; no money moves. The
portal transfers the money to the hotel separately. Afterwards "Recorded" stands in the "Payment" column.

| Event | What LeoFlex does |
| --- | --- |
| New booking | Posts the portal's amount per reservation. |
| Import again without change | Posts nothing more. |
| Change with a higher amount | Posts the difference. |
| Change with a lower amount | Reverses the difference. |
| Cancellation | Reverses the payment as far as no fee remains, see below. |

Feratel, HRS and HyperGuest transfer nothing LeoFlex could post; there the hotel collects.

## Cancellation and no-show

If "Automatically process cancellations & no-shows" is on for the portal, LeoFlex settles a cancellation like this:

1. **Post the fee:** LeoFlex posts the cancellation or no-show fee the portal reports on the invoice – at most as much
   as LeoFlex has collected. If the portal reports no fee, LeoFlex keeps the whole amount for a no-show and nothing for
   a cancellation. LeoFlex never posts a fee of €0.
2. **Refund the rest:** Five minutes later LeoFlex refunds what was collected beyond the fee. A virtual card gets the
   money back; a portal's bank transfer LeoFlex reverses, and the portal refunds the guest itself.
3. **Correction:** If the portal reports a different fee later, LeoFlex reverses the old one and posts the new one.

"Run refund now" in the booking's menu runs the waiting refund at once. If apaleo rejects a refund, the notification
"Manual refund pending" arrives; the hotel then posts it itself.

If the switch is off, LeoFlex only records the cancellation. The hotel posts fee and refund itself.

### Cancellation or no-show in apaleo

If the hotel cancels a reservation in apaleo or sets it to no-show, also in the night audit, the hotel has priority.
After five minutes LeoFlex checks the invoice:

| State of the invoice | What LeoFlex does |
| --- | --- |
| A cancellation or no-show fee is posted, a refund is posted, or the balance is about zero | Nothing. Notification "Reservation already settled in apaleo". |
| None of these | Posts the fee apaleo provides for the rate – at most as much as LeoFlex has collected – and refunds the rest. |

For a whole Booking.com booking, LeoFlex reports a no-show to Booking.com and posts the fee Booking.com reports back
instead. LeoFlex settles only what LeoFlex itself has collected, and only while the switches are on.

## Card data

- LeoFlex stores no card number and no security code. Stored are at most the card brand, the last four digits and
  whether the card is virtual.
- Card data appears in no log, no job, no error message and no download. The entries about charge attempts name no
  amounts either.
- To charge, LeoFlex sends no card number. LeoFlex instructs apaleo to charge the card stored with the booking through
  apaleo Pay.
- Bookings with card data are processed by a separate, shielded service. In the job queue a badge marks these jobs.
- The dashboard shows no card number.

## What the hotel does

| Situation | What to do |
| --- | --- |
| The guest pays at the hotel | Collect as usual. |
| "Virtual credit card charge failed" or "Failed" in the "Payment" column | Check the invoice in apaleo, then collect the payment yourself. |
| "Manual refund pending" | Post the refund in apaleo yourself. |
| City tax or extras open on the invoice | Collect at the hotel. |
| The portal's transfer arrives on the account | Reconcile it in accounting; LeoFlex posts only on the invoice in apaleo. |
| Cancellation in apaleo | Cancel at the portal as well, see [Bookings](bookings.md#cancellation-or-no-show-directly-in-apaleo). |

## What payment processing does not do

- It charges no guest card and collects nothing the hotel collects on site.
- It converts no currency.
- It does not reconcile the portals' transfers with the bank account.
- It does not take into account what was refunded by hand in apaleo; the [payment history](#payment-history) only shows it.

## Related pages

- [Set up](setup.md) – the payment switches and retries
- [Bookings](bookings.md) – menu, cancellation, no-show
- [Notifications](../account/notifications.md) – who receives the payment notifications
