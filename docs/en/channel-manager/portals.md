---
title: Connect portals
summary: Connect Booking.com, Expedia, HRS, HyperGuest and Feratel to the Channel Manager, edit a portal's settings, activate it, import future reservations and take it out again.
description: "Connect portals to the Channel Manager: Booking.com, Expedia, HRS, HyperGuest and Feratel, settings, price adjustment, activation, importing reservations."
audience: users
area: frontend
language: en
updated: 2026-12-21
---

# Connect portals

Under Channel Manager › Portals, every portal the hotel is connected to stands as a card. A portal becomes ready to
sell in three steps: connect, map rooms and rates ([Mapping](mapping.md)), activate. Airbnb is connected by signing
in at Airbnb and has a page of its own: [Airbnb](airbnb.md).

## Requirements

- The Channel Manager is booked for the hotel and the hotel is selected in the "Context" field.
- The hotel has a contract with the portal and knows its hotel ID there.
- Channex is set as channel manager in the portal's extranet, see [Enable Channex at the portal](extranet.md). This
  applies to Booking.com, Expedia, HRS, HyperGuest and Feratel; Airbnb does not need it.

::: warning The previous channel manager is disconnected at once
As soon as Channex is set in the extranet, the portal disconnects the previous channel manager. Until the portal is
connected, mapped and activated here, it receives no current prices and availability. Booking.com even deletes them
until LeoFlex sends them.
:::

## The "Portals" page

![The "Portals" page of Alpenblick Innsbruck with four cards: Booking.com, Expedia and Airbnb with "Activated", HRS with "Deactivated". Frame 1 marks the Booking.com card, frame 2 its status "Activated", frame 3 its menu button with the three dots. Frame 4 marks the tile with the plus for connecting another portal.](bilder/portals-overview.png)

| No. | Area | Meaning |
| --- | --- | --- |
| 1 | Card | A connected portal with its logo and the name of the connection. |
| 2 | Status | "Activated": the portal receives prices and availability and sends bookings. "Deactivated": it sells nothing. |
| 3 | Menu | All actions of the portal, see [The menu of a card](#the-menu-of-a-card). |
| 4 | Plus | Connect another portal. |

Each card shows:

| Item | Meaning |
| --- | --- |
| Portal | The portal, for example Booking.com. |
| Hotel ID | The number under which the portal lists the hotel. For Airbnb it reads "Airbnb account" with the number of the Airbnb account. |
| Connection ID | The number of the connection at Channex. Support asks for it. |
| Last sync | When LeoFlex last fully compared the connection. |
| Mappings | How many of the portal's rates are mapped; for Airbnb, the mapped listings. |
| "Global price adjustment" or "Portal price adjustment" | Which price adjustment applies: only the global one from the settings, or an own one of the portal on top. |

If a portal reports an error, the text stands in red at the bottom of the card.

## Connect a portal

1. On the "Portals" page, click the tile with the plus. Without any portal, the middle of the page shows
   "Create portal".
2. In the dialog "Connect portal", click the portal.

   ![The dialog "Connect portal" with the six portals Booking.com, Airbnb, Expedia, HRS, HyperGuest and Feratel, each with logo and arrow.](bilder/portal-select.png)

3. In the dialog "Connect Booking.com" (for the other portals with their name), check the name and enter the hotel ID
   (frame 1).
4. Click "Connect" (frame 2).

![The dialog "Connect Booking.com". Below the introduction the link "How do I enable Channex at Booking.com?", below it the field "Name" with "Booking.com - Alpenblick Innsbruck". Frame 1 marks the field "Hotel ID" with 1234567, frame 2 the button "Connect".](bilder/portal-connect-booking.png)

"Connect" checks at once whether the portal accepts the hotel ID. The link below the introduction, such as "How do I
enable Channex at Booking.com?", opens the steps for this portal under [Enable Channex at the portal](extranet.md);
Airbnb has none.

| Field | Required | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| Name | yes | text | "Portal - Hotel", for example "Booking.com - Alpenblick Innsbruck" | The name of the connection on the card, in lists and in notifications. |
| Hotel ID | yes | Booking.com: digits only; otherwise letters, digits, hyphen, underscore | empty | The hotel's number at the portal, from the portal's extranet. A hotel ID can be connected in LeoFlex only once. |

Tip: If the hotel has two contracts with one portal (two hotel IDs), create one connection for each. The name tells
them apart, for example "Booking.com - Alpenblick Innsbruck Groups".

### Result

The message "The portal connection was created." appears. The portal stands as a card with "Deactivated", and the
portal's settings open on the right. Next, create the [mapping](mapping.md).

### The portals compared

| Portal | Connection | Record the portal's payment | Virtual credit card | Guest messages | Report no-show |
| --- | --- | --- | --- | --- | --- |
| <img class="guide-logo" src="../../assets/logos/booking.svg" alt="Booking.com"> | Hotel ID, digits only | yes | yes | yes | yes |
| <img class="guide-logo" src="../../assets/logos/expedia.svg" alt="Expedia"> | Hotel ID | yes | yes | yes | no |
| <img class="guide-logo" src="../../assets/logos/airbnb.svg" alt="Airbnb"> | Sign-in at Airbnb, see [Airbnb](airbnb.md) | yes (payout) | no | yes | no |
| <img class="guide-logo" src="../../assets/logos/hrs.svg" alt="HRS"> | Hotel ID | no | no | no | no |
| <img class="guide-logo" src="../../assets/logos/hyperguest.svg" alt="HyperGuest"> | Hotel ID | no | no | no | no |
| <img class="guide-logo" src="../../assets/logos/feratel.svg" alt="Feratel"> | Hotel ID | no | no | no | no |

"Record the portal's payment" and "Virtual credit card" are explained under [Payments](payments.md). Guest messages
exist only in the Communication plan. "Report no-show" is covered under [Bookings](bookings.md#report-no-show).

## The settings of a portal

In the card's menu, click "Edit". The settings open on the right with the tabs "Configuration", "Mapping",
"Additional services" and "Price adjustment"; Airbnb also has "Listings".

![The settings of "Booking.com - Alpenblick Innsbruck", tab "Configuration". Frame 1 marks the tabs, frame 2 the locked field "Hotel ID" with 1234567, frame 3 the switch "Post this portal's payments automatically", frame 4 the switch "Automatically process cancellations & no-shows", frame 5 the button "Save".](bilder/portal-drawer-configuration.png)

| No. | Field | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| – | Name | text | as when connecting | The name of the connection. |
| 2 | Hotel ID | locked | – | The hotel ID cannot be changed. For another hotel ID, disconnect the portal and connect it again. |
| 3 | Post this portal's payments automatically | on, off | on | Booking.com, Expedia and Airbnb only. Records the payment the portal collected from the guest on the invoice in apaleo. Works only while "Process bank transfers automatically" is on in the settings. |
| 4 | Automatically process cancellations & no-shows | on, off | on | On a cancellation or no-show, posts the fee the portal reports and refunds the rest. Off: LeoFlex only records the cancellation; the hotel handles fee and refund. |

"Save" (frame 5) stores the tabs "Configuration" and "Price adjustment". What switches 3 and 4 do in detail is
described under [Payments](payments.md).

### Price adjustment of a portal

A portal's price adjustment calculates on the price after the global price adjustment (Settings › Channel Manager ›
Price adjustment). It applies to this portal only.

![The "Price adjustment" tab of "Expedia - Alpenblick Innsbruck". At the top the note that the adjustments are added on top of the price after the global price adjustment. Frame 1 marks the row "Surcharge – Percentage – 3.00", frame 2 the preview: base price 117.00, after 3% 120.51, result 120.51.](bilder/portal-price-adjustment.png)

The rows work like the global price adjustment, see [Set up](setup.md#price-adjustment). The preview's base price is
the result of the global price adjustment for 100.00, here 117.00. If a portal has rows of its own, its card shows
"Portal price adjustment".

Tip: An own price adjustment pays off for a portal with a higher commission. The global adjustment stays the same for
all other portals.

The tabs "Mapping" and "Additional services" are described under [Mapping](mapping.md).

## The menu of a card

![The open menu of the Booking.com card with "Edit", "Full synchronization", "Import future reservations", below in red "Remove mapping", locked "Deactivate portal" with the hint "Remove the mapping first" and locked "Disconnect" with the hint "Deactivate the portal first".](bilder/portal-card-menu.png)

| Entry | When shown | What it does |
| --- | --- | --- |
| Activate | portal deactivated | Switches the portal on. Locked while the mapping is incomplete. |
| Edit | always | Opens the portal's settings. |
| Full synchronization | portal activated | Sends the portal's settings, mapping and price adjustment again and compares the status. |
| Performance Dashboard | Airbnb, activated | See [Airbnb](airbnb.md#performance-dashboard). |
| Re-authenticate | Airbnb | See [Airbnb](airbnb.md#re-authenticate). |
| Import future reservations | portal activated | Fetches all future bookings of the portal into apaleo, see below. |
| Remove mapping | portal has a mapping | Deletes every mapping of the portal, in LeoFlex and at Channex. |
| Deactivate portal | portal activated | Switches the portal off. Locked while it has a mapping ("Remove the mapping first"). |
| Disconnect | always | Deletes the connection. Locked while the portal is activated ("Deactivate the portal first"). |

## Activate a portal

1. Create and save the complete mapping, see [Mapping](mapping.md).
2. In the dialog "Activate now?", click "Yes". Later it works through the "Activate" entry in the card's menu.

The message "The portal connection was activated." appears, and the card shows "Activated". From now on LeoFlex sends
prices and availability to the portal, and the portal sends bookings.

## Import future reservations

When switching from another channel manager, the stays already booked at the portal are often in apaleo already.
"Import future reservations" fetches all future bookings of the portal and creates each one as a new booking in
apaleo.

1. In apaleo, cancel every future booking of this portal that the previous channel manager created. Otherwise it
   exists twice in apaleo.
2. In the card's menu, click "Import future reservations".
3. Read the note and click "Start import".

![The dialog "Import future reservations" with the warning that all future bookings of the portal are transferred to apaleo as new bookings, that the previous channel manager's bookings must be cancelled in apaleo first, and that this cannot be undone. At the bottom "Cancel" and "Start import".](bilder/portal-future-reservations.png)

The message "The future-reservation import was started." appears. The bookings arrive one by one under
Channel Manager › Bookings. The import cannot be undone.

To keep the previous channel manager's bookings in apaleo, do not import them. LeoFlex then links each change or
cancellation to the existing booking one at a time, see [Bookings](bookings.md#assign-a-booking).

## Take a portal out

A portal is taken out in three steps, in this order. Each step asks first.

1. **Remove mapping:** In the menu, "Remove mapping", then in the dialog "Remove mapping?" click "Remove mapping".
   Without a mapping the portal sells nothing.
2. **Deactivate:** In the menu, "Deactivate portal", then in the dialog "Deactivate portal?" click
   "Deactivate portal". LeoFlex no longer sends prices and availability, and no new bookings arrive.
3. **Disconnect:** In the menu, "Disconnect". In the dialog "Confirm disconnect", click "Request code", enter the
   six-digit one-time code from the e-mail and click "Delete".

After disconnecting, the connection is deleted at LeoFlex and at Channex. The bookings stay in apaleo and in the
booking list.

## Lost connection

If someone deletes the connection outside LeoFlex, the dialog "Portal connection lost" appears when the page opens:
"The Channel Manager lost the portal connection … Would you like to delete the portal now?"

| Button | Effect |
| --- | --- |
| Yes | Removes the card. Then connect the portal again. |
| No | Closes the dialog; it appears again the next time the page opens. |
| Get support | Opens a support request with the portal's name and connection ID. |

## Common errors

| Message | Cause | Fix |
| --- | --- | --- |
| "Mit diesem Hotel kann keine Verbindung hergestellt werden. Aktivieren Sie bitte unter admin.booking.com den Channelmanager "Channex.io"." | Booking.com does not know Channex for this hotel yet. The message is German in the English interface as well. | Set Channex in the Booking.com extranet, see [Enable Channex at Booking.com](extranet.md#enable-channex-at-booking-com), then connect again. |
| "Channex rejected the … connection test: …" | The portal rejected the hotel ID, or the hotel is not released there yet. | Check the hotel ID; check the release, see [Enable Channex at the portal](extranet.md). |
| "This … hotel is already connected in LeoFlex. A hotel can belong to one connection only; remove the other connection first." | This hotel ID already belongs to a connection in LeoFlex, also in another hotel or account. | Disconnect the other connection or check the hotel ID. |
| "… trades in USD for this hotel, but the property books in EUR. …" | The portal lists the hotel in another currency than apaleo. | Have the portal switch to the hotel's currency. |
| "For Booking.com the hotel ID currently accepts digits only." | The hotel ID contains letters or other characters. | Enter only the digits of the hotel ID. |
| "The portal cannot be activated. Check whether the mapping is complete." | At least one rate of the portal is not mapped. | Complete and save the [mapping](mapping.md). |

## What this page does not cover

- Airbnb: sign-in, listings, shared connections, see [Airbnb](airbnb.md).
- The portals' contracts and extranets themselves: they belong to the portal.

## Related pages

- [Enable Channex at the portal](extranet.md) – the requirement in the portal's extranet
- [Mapping](mapping.md) – map rooms and rates
- [Payments](payments.md) – what the payment switches do
- [Bookings](bookings.md) – what arrives after activation
