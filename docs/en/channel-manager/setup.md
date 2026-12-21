---
title: Set up the Channel Manager
summary: The order of the Channel Manager setup and every field of Settings › Channel Manager with its meaning, default and a tip – price format, payments, retries, synchronization, price adjustment.
description: "Set up the Channel Manager: the order of the setup and every settings field – price format, payments, retries, synchronization and price adjustment."
audience: users
area: frontend
language: en
updated: 2026-12-21
---

# Set up the Channel Manager

Once the module is activated, LeoFlex transfers the hotel's room categories and rates from apaleo by itself. The
hotel then decides how prices are passed on and how payments are recorded, connects the portals and maps their rooms.
Only an activated portal with a complete mapping sells.

## Requirements

- The Channel Manager is booked for the hotel, see [Activate and manage modules](../account/modules.md).
- The signed-in user is an account administrator in apaleo.
- For charging virtual credit cards automatically: apaleo Pay is set up for the hotel.

::: warning Important: booking channel "Channel Manager" in apaleo
LeoFlex transfers only rate plans whose booking channels in apaleo include "Channel Manager". A rate plan without
this channel is missing in the mapping; its prices and availability reach no portal.

The same applies to additional services: only services that apaleo sells as extras and whose booking channels
include "Channel Manager" can be chosen.

After a change to a rate plan, click "Synchronize master data", see [Basic settings](#basic-settings). The
"Additional services" tab reads the services again whenever it opens.
:::

## Steps

1. Under Settings › Channel Manager, check the basic settings and the price adjustment (this page).
2. Set Channex as channel manager in the portal's extranet, see [Enable Channex at the portal](extranet.md). Airbnb
   does not need this.
3. Under Channel Manager › Portals, connect the first portal, see [Connect portals](portals.md); for Airbnb see
   [Airbnb](airbnb.md).
4. In the portal's "Mapping" tab, map every room and every rate of the portal to a room category and rate in apaleo,
   see [Mapping](mapping.md).
5. Activate the portal. After the mapping is saved, LeoFlex asks: "Activate now?".
6. If the portal already holds future bookings, fetch them with "Import future reservations", see
   [Connect portals](portals.md#import-future-reservations).

## The "Settings" page

Settings › Channel Manager has two tabs: "Basic settings" and "Price adjustment". "Save" at the top right saves both
tabs together. After saving, LeoFlex sends all prices and availability to the portals again.

### Basic settings

![The "Basic settings" tab of Alpenblick Innsbruck. Frame 1 marks the fields "Price format for Channel Manager" and "Price format from bookings", both set to "Gross amount without city tax". Below them the switches "Send additional guest details on modifications", "Process bank transfers automatically" and "Process virtual credit cards automatically". Frame 2 marks the fields "Retry failed charge" (Retry 3×) and "Delay between attempts" (30 minutes), frame 3 the buttons "Synchronize master data" and "Refresh prices and availability".](bilder/settings-basic.png)

| No. | Field | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| 1 | Price format for Channel Manager | "Gross amount without city tax", "Gross amount with city tax", "Net amount without city tax" | Gross amount without city tax | Which price from apaleo goes to the portals: including VAT without city tax, including VAT and city tax, or without taxes. |
| 1 | Price format from bookings | the same three values | Gross amount without city tax | How apaleo reads the amounts of the bookings. LeoFlex passes the portals' amounts on unchanged; apaleo calculates the taxes from them. |
| – | Send additional guest details on modifications | on, off | on | Currently without effect: LeoFlex stores the switch but does not evaluate it. |
| – | Process bank transfers automatically | on, off | on | Main switch for recording the payments a portal has collected (bank transfer from Booking.com and Expedia, payout from Airbnb) as a payment on the invoice in apaleo. Each portal has its own switch as well; both must be on. See [Payments](payments.md). |
| – | Process virtual credit cards automatically | on, off | off | Charges the portals' virtual credit cards through apaleo Pay as soon as they are valid. Only with apaleo Pay; switching it on opens a confirmation dialog. See [Payments](payments.md#virtual-credit-cards). |
| 2 | Retry failed charge | "Do not retry", "Retry 1×", "Retry 2×", "Retry 3×" | Retry 3× | How often LeoFlex retries a charge the bank declined temporarily. Shown only while "Process virtual credit cards automatically" is on. |
| 2 | Delay between attempts | 30, 60, 90 or 120 minutes | 30 minutes | The time between two attempts. Locked with "Do not retry". |
| 3 | Synchronize master data | button | – | Transfers new or changed room categories and rates from apaleo. They can then be chosen in the [mapping](mapping.md). |
| 3 | Refresh prices and availability | button | – | Sends all prices, availability and restrictions from apaleo to the portals again. |

Tips:

- Set both price formats alike. Bookings bring the prices back as LeoFlex sent them; apaleo posts the taxes correctly
  only when both formats match.
- If apaleo calculates the city tax as a separate item on the invoice, choose "Gross amount without city tax". The
  city tax then stays open on the invoice and is collected at the hotel.
- Run "Synchronize master data" after every new room category or rate in apaleo, then map it in the portal's mapping.
- With 3 retries 30 minutes apart, LeoFlex tries a card that is not loaded yet at 6:00 four times, until 7:30.

#### Align the price formats

Changing one of the two price formats offers to set the other one alike.

![The dialog "Align the price formats?" explaining that bookings bring the prices back as they were sent to the portals and asking to set the price format from bookings to "Gross amount with city tax" as well. At the bottom the buttons "No" and "Yes, align".](bilder/settings-price-format-align.png)

"Yes, align" sets the other field. "No" leaves it as it is. Nothing is stored until "Save".

#### Switch on virtual credit cards

1. Click the switch "Process virtual credit cards automatically".
2. In the dialog "Enable virtual credit cards securely", read the text and click "OK".
3. Check the fields "Retry failed charge" and "Delay between attempts".
4. Click "Save".

![The dialog "Enable virtual credit cards securely": LeoFlex processes credit cards in a PCI-compliant flow and forwards them to apaleo Pay without intermediate storage; virtual credit cards are charged automatically as soon as they become valid. Below it the link "Learn more about PCI-DSS" and the buttons "Cancel" and "OK".](bilder/settings-vcc-confirm.png)

If apaleo Pay is not set up for the hotel, the switch is locked and below it reads "Virtual credit card automation
requires apaleo Pay for this property."

### Price adjustment

The global price adjustment changes every price before it goes to a portal. It applies to all portals of the hotel.
Each portal can have its own on top, see [Price adjustment of a portal](portals.md#price-adjustment-of-a-portal).

![The "Price adjustment" tab of Alpenblick Innsbruck. Frame 1 marks two rows: "Surcharge – Percentage – 15.00" and "Surcharge – Fixed amount – 2.00". Frame 2 marks the buttons "Add price adjustment" and "Clear all price adjustments". Frame 3 marks the preview: base price 100.00, after 15% 115.00, after the 2.00 surcharge 117.00, result 117.00.](bilder/settings-price-adjustment.png)

1. Click "Add price adjustment" (frame 2). A new row appears at the end.
2. In the row choose "Surcharge" or "Discount", then "Percentage" or "Fixed amount", then enter the value (frame 1).
3. Check the preview (frame 3). It calculates with a base price of 100.00.
4. Click "Save".

The rows apply in their order: each one calculates on the result of the row before. The minus at the end of a row
removes it; "Clear all price adjustments" removes all rows. A row without a value does not count.

| Field | Values | Default | Meaning |
| --- | --- | --- | --- |
| Type | "Surcharge", "Discount" | Surcharge | Raises or lowers the price. |
| Calculation | "Percentage", "Fixed amount" | Percentage | A percentage of the price so far or a fixed amount in the hotel's currency. |
| Value | 0 to 999.99, at most two decimals, point or comma | empty | The size of the adjustment. |

Tip: A 15% surcharge does not fully offset a 15% commission. For the apaleo price to remain after 15% commission, the
surcharge has to be 17.65% (commission ÷ (100 − commission) × 100).

## Common errors

| Message | Cause | Fix |
| --- | --- | --- |
| "Channel Manager is not active" | The Channel Manager is not booked for the selected hotel or no longer active. | Choose the right hotel in the "Context" field; book the Channel Manager under "Modules". |
| "Channel Manager settings could not be saved." | LeoFlex did not accept the change. The reason is shown in the error dialog that appears with it. | Fix the reason and save again. If the error stays, [send a support request](../help/support-request.md). |
| A new room is missing in the mapping | The room category was created in apaleo after the activation. | Click "Synchronize master data", then "Refresh" in the mapping. |
| A rate is missing in the mapping | The rate plan does not have the booking channel "Channel Manager" in apaleo. | In apaleo, add "Channel Manager" to the rate plan's booking channels, then click "Synchronize master data" and "Refresh" in the mapping. |

## What this page does not set

- The portals themselves: they are connected under Channel Manager › Portals, see [Connect portals](portals.md).
- E-mail and WhatsApp: the Messaging module sets up the connections (Microsoft 365, IMAP, WhatsApp) for the whole
  account, in the "Connections" tab, see [Messaging settings](../messaging/settings.md).
- Prices, rates and restrictions: they are maintained in apaleo.

## Related pages

- [How it works](how-it-works.md) – what LeoFlex transfers and when
- [Payments](payments.md) – what the payment switches do in detail
- [Connect portals](portals.md) – the settings of each portal
