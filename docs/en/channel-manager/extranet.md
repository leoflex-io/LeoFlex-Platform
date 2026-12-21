---
title: Enable Channex at the portal
summary: Before LeoFlex can connect a portal, the hotel sets Channex as its channel manager in the portal's extranet – at Booking.com and Expedia by itself, at HRS, HyperGuest and Feratel through the portal's support.
description: "Set Channex as channel manager in the extranet of Booking.com, Expedia, HRS, HyperGuest and Feratel – the requirement for connecting a portal in LeoFlex."
audience: users
area: frontend
language: en
updated: 2026-12-21
---

# Enable Channex at the portal

LeoFlex connects the portals through Channex. A portal accepts the connection only after the hotel has set Channex as
its channel manager in the portal's extranet. Without this release, "Connect" in LeoFlex rejects the hotel ID.

::: warning Important: the previous channel manager is disconnected at once
Channex accepts the portal's request automatically. As soon as Channex is set in the extranet, the portal ends the
connection to the previous channel manager. From then on, prices, availability and bookings run through LeoFlex only –
and only once the portal is connected, mapped and activated in LeoFlex. Read [Before the switch](#before-the-switch)
first.
:::

## Overview

| Portal | Who releases | Where | Hotel ID for LeoFlex |
| --- | --- | --- | --- |
| Booking.com | The hotel itself | Extranet, "Account" › "Connectivity provider" | The property ID, digits only |
| Expedia | The hotel itself | Partner Central, "Rooms and rates" › "Connectivity settings" | Expedia's property ID |
| HRS | HRS support, at the hotel's request | Message in the HRS extranet | The HRS hotel ID |
| HyperGuest | HyperGuest support, at the hotel's request | Message to HyperGuest | The property ID from HyperGuest's reply |
| Feratel | Feratel support, at the hotel's request | Message in the Feratel extranet | The Feratel hotel ID |
| Airbnb | Not needed | Sign-in at Airbnb straight from LeoFlex, see [Airbnb](airbnb.md) | – |

The extranet menu names are given in English, as the portals name them in their guides. The extranets belong to the
portals and change without notice.

## Requirements

- The hotel has a contract with the portal and a login to its extranet.
- The login may manage the property's connections. Booking.com and Expedia ask for a sign-in with a confirmation code
  sent to a phone; this is why someone at the hotel releases Channex, not LeoFlex.
- The Channel Manager is set up in LeoFlex, see [Set up](setup.md).

## Before the switch

Applies when the portal runs through another channel manager today.

1. Decide which room category and rate in apaleo belongs to which room and rate of the portal. The
   [mapping](mapping.md) is then done in one go.
2. Delete in the extranet the rooms and rates the hotel no longer sells at the portal. LeoFlex activates a portal only
   when every rate of the portal is mapped.
3. Pick a quiet time and do the release, connecting, mapping and activating right after one another. What happens at
   the portal in between is described in the result for each portal.
4. Decide what happens to the previous channel manager's bookings in apaleo, see
   [Import future reservations](portals.md#import-future-reservations).

## Enable Channex at Booking.com

1. Sign in at [admin.booking.com](https://admin.booking.com) and select the property.
2. Note the property ID at the top of the navigation. It is the hotel ID in LeoFlex.
3. Click the "Account" icon at the top right and select "Connectivity provider".
4. Click "Search" and enter "Channex" as a whole word. The search does not find parts of the name.
5. Select "Channex.io" and click "Next" in the summary box.
6. In the "XML Service Agreement", tick the box to accept the terms and click "Yes, I accept". No other fields of this
   form are needed.

### Result

Channex accepts the request automatically. Booking.com disconnects the previous channel manager and deletes all
prices and availability of the property. They return only once the portal is activated in LeoFlex and LeoFlex sends
them in full. Until then, the hotel cannot be booked on Booking.com. Existing bookings at Booking.com remain.

Next, connect the portal in LeoFlex, see [Connect a portal](portals.md#connect-a-portal).

Tip: Booking.com sometimes changes settings of derived rates when a channel manager connects. After activating, check
the minimum stay and the other settings of the derived rates in the extranet.

## Enable Channex at Expedia

1. Sign in to [Expedia Partner Central](https://www.expediapartnercentral.com) and select the property.
2. Note the property ID. It is the hotel ID in LeoFlex.
3. Open "Rooms and rates" › "Connectivity settings". Expedia usually asks for a confirmation code for this.
4. Select "Channex" as provider for both areas: prices and availability ("Connectivity") and bookings ("Bookings"). If
   another provider is set, replace it with "Channex" in both areas.
5. Confirm the selection.

### Result

Channex accepts the request automatically, and Expedia disconnects the previous provider. The prices and availability
sent last stay at Expedia but no longer change until the portal is activated in LeoFlex. Overbookings can happen in
this time; carry on right away.

Next, connect the portal in LeoFlex, see [Connect a portal](portals.md#connect-a-portal).

## Enable Channex at HRS, HyperGuest and Feratel

These portals release Channex themselves, at the hotel's request.

1. Write to the portal's support: at HRS and Feratel through the messages in the extranet, at HyperGuest through the
   contact HyperGuest has given the hotel.
2. In the message, ask for the connection to the channel manager Channex and for the hotel ID. Example: "Please
   connect our property to the channel manager Channex (Channex.io) and tell us the hotel ID for the connection."
3. Wait for the reply. It confirms the release and names the hotel ID.
4. Connect the portal in LeoFlex, see [Connect a portal](portals.md#connect-a-portal).

The portal decides with the release when it disconnects the previous channel manager; agree on the time with its
support.

| Portal | Mind when mapping |
| --- | --- |
| HRS | Map only one rate per room category. HRS keeps availability per rate; several rates for the same room can cause overbookings. Map the single room to the HRS single room. |
| HyperGuest | Do not change the room and rate codes in the HyperGuest extranet after mapping. A changed code needs a new mapping. |
| Feratel | The connection works only once Feratel has created the property and released Channex for it. |

## Common errors

| Message or situation | Cause | Fix |
| --- | --- | --- |
| "Mit diesem Hotel kann keine Verbindung hergestellt werden. Aktivieren Sie bitte unter admin.booking.com den Channelmanager "Channex.io"." | Channex is not set at Booking.com for this property yet. The message is German in the English interface as well. | [Enable Channex at Booking.com](#enable-channex-at-booking-com), then connect again in LeoFlex. |
| "Channex rejected the … connection test: …" | The portal has not released Channex yet, or the hotel ID is wrong. | Check the release or wait for the support's reply; compare the hotel ID. |
| The search in the Booking.com extranet does not find Channex. | Only part of the name was entered. | Enter "Channex" as a whole word. |
| "Connectivity provider" or "Connectivity settings" is missing in the extranet. | The login may not manage connections, or the property is managed through another distribution partner. | Sign in with the property's main login or ask the contact person at the portal. |
| "The portal cannot be activated. Check whether the mapping is complete." | The portal has rooms or rates that are not mapped. | Map them or delete them in the extranet, see [Mapping](mapping.md). |

## What this page does not cover

- Contracts with the portals and all other settings of their extranets.
- Airbnb: the connection is made by signing in at Airbnb, see [Airbnb](airbnb.md).

## Related pages

- [Connect portals](portals.md) – connect and activate the released portal in LeoFlex
- [Mapping](mapping.md) – map the portal's rooms and rates
- [Import future reservations](portals.md#import-future-reservations) – take over bookings from the previous channel manager
