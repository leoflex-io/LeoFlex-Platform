---
title: Connect Booking.com
summary: Set Channex as channel manager in the Booking.com extranet, what happens at the switch, which hotel ID LeoFlex needs and what to check after activating.
description: "Connect Booking.com to LeoFlex: set Channex under Connectivity provider in the extranet, property ID as hotel ID, what the switch does, common errors."
audience: users
area: frontend
language: en
updated: 2026-12-22
---

# Connect Booking.com

Booking.com accepts the connection only after the hotel has set Channex as its channel manager in the extranet. The
hotel does this itself; then the portal is connected, mapped and activated in LeoFlex.

::: warning The previous channel manager is disconnected at once
Channex accepts the request automatically. Booking.com disconnects the previous channel manager and deletes all prices
and availability of the property until LeoFlex sends them after activating. Until then, the hotel cannot be booked on
Booking.com. Read [Before the switch](extranet.md#before-the-switch) first.
:::

## Requirements

- A contract with Booking.com and an extranet login that may manage the property's connections.
- A phone for the sign-in confirmation code.
- The Channel Manager is set up in LeoFlex, see [Set up](setup.md).

## Enable Channex at Booking.com

1. Sign in at [admin.booking.com](https://admin.booking.com) and select the property.
2. Note the property ID at the top of the navigation. It is the hotel ID in LeoFlex.
3. Click the "Account" icon at the top right and select "Connectivity provider".
4. Click "Search" and enter "Channex" as a whole word. The search does not find parts of the name.
5. Select "Channex.io" and click "Next" in the summary box.
6. In the "XML Service Agreement", tick the box to accept the terms and click "Yes, I accept". No other fields of this
   form are needed.

## Result

Channex accepts the request automatically. Booking.com disconnects the previous channel manager and deletes the prices
and availability until LeoFlex sends them. Existing bookings at Booking.com remain.

## Connect in LeoFlex

Right after, connect the portal under Channel Manager › Portals, see [Connect a portal](portals.md#connect-a-portal).
Enter the property ID from step 2 as hotel ID. Then create the [mapping](mapping.md) and activate the portal.

After activating, check the minimum stay and the other settings of the derived rates in the extranet: Booking.com
sometimes changes them when a channel manager connects.

## Common errors

| Message or situation | Cause | Fix |
| --- | --- | --- |
| "Mit diesem Hotel kann keine Verbindung hergestellt werden. Aktivieren Sie bitte unter admin.booking.com den Channelmanager "Channex.io"." | Channex is not set at Booking.com for this property yet. The message is German in the English interface as well. | [Enable Channex at Booking.com](#enable-channex-at-booking-com), then connect again in LeoFlex. |
| The extranet search does not find Channex. | Only part of the name was entered. | Enter "Channex" as a whole word. |
| "Connectivity provider" is missing in the extranet. | The login may not manage connections. | Sign in with the property's main login or ask the contact person at Booking.com. |
| "The portal cannot be activated. Check whether the mapping is complete." | Booking.com has rooms or rates that are not mapped. | Map them or delete them in the extranet, see [Mapping](mapping.md). |

## What this page does not cover

- The contract with Booking.com and all other settings of the extranet.

## Related pages

- [Enable Channex at the portal](extranet.md) – overview of all portals and how to prepare a switch
- [Connect portals](portals.md) – connect and activate the portal in LeoFlex
- [Mapping](mapping.md) – map rooms and rates
