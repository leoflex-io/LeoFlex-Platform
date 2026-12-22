---
title: Enable Channex at the portal
summary: Before LeoFlex can connect a portal, the hotel sets Channex as its channel manager at the portal. Overview of all portals, each with a page of its own, and how to prepare a switch.
description: "Set Channex as channel manager at Booking.com, Expedia, HRS, HyperGuest and Feratel – overview per portal and how to prepare a switch of channel manager."
audience: users
area: frontend
language: en
updated: 2026-12-22
---

# Enable Channex at the portal

LeoFlex connects the portals through Channex. A portal accepts the connection only after the hotel has set Channex as
its channel manager there. Without this release, "Connect" in LeoFlex rejects the hotel ID. How it is done is described
for each portal on a page of its own.

::: warning Important: the previous channel manager is disconnected at once
Channex accepts the portal's request automatically. As soon as Channex is set at the portal, the portal ends the
connection to the previous channel manager. From then on, prices, availability and bookings run through LeoFlex only –
and only once the portal is connected, mapped and activated in LeoFlex.
:::

## The portals

| Portal | Where the hotel releases Channex | Hotel ID for LeoFlex | Guide |
| --- | --- | --- | --- |
| Booking.com | Extranet, "Account" › "Connectivity provider" | Property ID | [Connect Booking.com](booking-com.md) |
| Expedia | Partner Central, "Rooms and rates" › "Connectivity settings" | Property ID | [Connect Expedia](expedia.md) |
| HRS | Hotel Service Portal, "Hotel Self-Administration" › "Channel Manager" | HRS hotel number | [Connect HRS](hrs.md) |
| HyperGuest | HyperGuest extranet, Channex as ARI source | Property ID | [Connect HyperGuest](hyperguest.md) |
| Feratel | feratel WebClient, "Erweiterte Einstellungen" › "Schnittstellen-Wartung" | feratel hotel ID | [Connect Feratel](feratel.md) |
| Airbnb | Not needed – sign-in at Airbnb straight from LeoFlex | – | [Airbnb](airbnb.md) |

The extranets belong to the portals and change without notice; the menu names are given as the portals name them.

## Before the switch

Applies when the portal runs through another channel manager today.

1. Decide which room category and rate in apaleo belongs to which room and rate of the portal. The
   [mapping](mapping.md) is then done in one go.
2. Delete at the portal the rooms and rates the hotel no longer sells there. LeoFlex activates a portal only when every
   rate of the portal is mapped.
3. Pick a quiet time and do the release, connecting, mapping and activating right after one another. What happens at
   the portal in between is described on the portal's page.
4. Decide what happens to the previous channel manager's bookings in apaleo, see
   [Import future reservations](portals.md#import-future-reservations).

## What this page does not cover

- The steps per portal: they are on the portals' pages.
- Contracts with the portals and all other settings of their extranets.

## Related pages

- [Connect portals](portals.md) – connect and activate the released portal in LeoFlex
- [Mapping](mapping.md) – map the portal's rooms and rates
- [Import future reservations](portals.md#import-future-reservations) – take over bookings from the previous channel manager
