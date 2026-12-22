---
title: Connect HRS
summary: Authorise Channex in the HRS Hotel Service Portal under Hotel Self-Administration › Channel Manager, enter the HRS hotel number as hotel ID and mind the HRS rules when mapping.
description: "Connect HRS to LeoFlex: authorise Channex in the Hotel Service Portal under HSA › Channel Manager, HRS hotel number as hotel ID, mapping rules, common errors."
audience: users
area: frontend
language: en
updated: 2026-12-22
---

# Connect HRS

HRS accepts the connection only after the hotel has authorised Channex as its channel manager in the HRS Hotel Service
Portal. The hotel does this itself, without HRS support; then the portal is connected, mapped and activated in LeoFlex.

::: warning The previous channel manager is disconnected at once
As soon as Channex is selected in the Hotel Self-Administration, the switch is complete: from then on HRS accepts data
from Channex only. Until the portal is activated in LeoFlex, HRS receives no current prices and availability. Read
[Before the switch](extranet.md#before-the-switch) first.
:::

## Requirements

- A contract with HRS and a login to the [Hotel Service Portal](https://hotelservice.hrs.com/portal/).
- The Channel Manager is set up in LeoFlex, see [Set up](setup.md).

## Enable Channex at HRS

1. Sign in to the Hotel Service Portal.
2. Note the HRS hotel number at the top right. It is the hotel ID in LeoFlex.
3. Open "Hotel Self-Administration" (HSA); it is under "Prices & Availability".
4. Open the "Channel Manager" menu at the top.
5. In the list, click the pencil next to "Channex", authorise Channex as channel manager and accept the participation
   conditions.

## Result

Channex is the property's channel manager at HRS; the previous one is replaced. No switch e-mail to HRS is needed. A
channel manager is removed later in the same menu with the trash icon and "Revoke".

## Connect in LeoFlex

Right after, connect the portal under Channel Manager › Portals, see [Connect a portal](portals.md#connect-a-portal).
Enter the HRS hotel number from step 2 as hotel ID. Then create the [mapping](mapping.md) and activate the portal.

## Mind when mapping

- HRS keeps availability per rate, not per room. Map only one rate per room category; several rates for the same room
  can cause overbookings.
- Map the single room to the HRS single room.
- If the hotel changes rate types or categories at HRS, update the mapping in LeoFlex as well.

## Common errors

| Message or situation | Cause | Fix |
| --- | --- | --- |
| "Channex rejected the … connection test: …" | Channex is not authorised in the HSA yet, or the hotel ID is not the HRS hotel number. | [Enable Channex at HRS](#enable-channex-at-hrs); compare the hotel number. |
| Prices or availability do not arrive at HRS although the portal is active. | Someone is signed in to the Hotel Self-Administration at the same time; meanwhile HRS accepts no updates. | Sign out of the HSA; the next transfer arrives. |
| "The portal cannot be activated. Check whether the mapping is complete." | HRS has rates that are not mapped. | Map them, see [Mapping](mapping.md). |

## What this page does not cover

- The contract with HRS and all other settings of the Hotel Service Portal.
- HRS Destination Solutions: a different offer from HRS that is not connected here.

## Related pages

- [Enable Channex at the portal](extranet.md) – overview of all portals and how to prepare a switch
- [Connect portals](portals.md) – connect and activate the portal in LeoFlex
- [Mapping](mapping.md) – map rooms and rates
