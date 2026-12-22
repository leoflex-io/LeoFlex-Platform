---
title: Channel Manager – overview
summary: What the Channel Manager does, where it sits in the dashboard and which page covers which step – from setup through portals and mapping to bookings, payments and the log.
description: "LeoFlex Channel Manager: availability, prices and restrictions from apaleo to portals such as Booking.com or Airbnb, bookings into apaleo; plans and pages."
audience: users
area: frontend
language: en
updated: 2026-12-22
---

# Channel Manager

The Channel Manager sells a hotel's rooms through booking portals such as Booking.com, Expedia or Airbnb. It sends
availability, prices and restrictions from apaleo to the portals and writes the portals' bookings into apaleo as
reservations. It is booked per hotel.

## Pages of this chapter

| Page | Content |
| --- | --- |
| [How it works](how-it-works.md) | What travels between apaleo, Channex and the portals, and when. |
| [Set up](setup.md) | The order of the setup and every field of the Channel Manager's "Settings" page. |
| [Enable Channex at the portal](extranet.md) | Overview: where each portal releases Channex, and how to prepare a switch. |
| [Connect Booking.com](booking-com.md) | Set Channex in the Booking.com extranet and connect the portal. |
| [Connect Expedia](expedia.md) | Select Channex in Expedia Partner Central or switch provider and connect the portal. |
| [Connect HRS](hrs.md) | Authorise Channex in the Hotel Service Portal, connect the portal and the HRS mapping rules. |
| [Connect HyperGuest](hyperguest.md) | Select Channex as ARI source at HyperGuest and connect the portal. |
| [Connect Feratel](feratel.md) | Set up the interface to Channex in the feratel WebClient and connect the portal. |
| [Connect portals](portals.md) | Connect, edit, deactivate and disconnect Booking.com, Expedia, HRS, HyperGuest and Feratel. |
| [Mapping](mapping.md) | Map a portal's rooms and rates to the room categories and rates in apaleo. |
| [Bookings](bookings.md) | The booking list, the rooms of a booking, assignment, cancellation and no-show. |
| [Payments](payments.md) | Virtual credit cards, portal payments, refunds – what LeoFlex does and what the hotel does. |
| [Airbnb](airbnb.md) | Connect Airbnb by signing in, map listings, share a connection, Performance Dashboard. |
| [Log and jobs](logs.md) | The task queue and the log of the Channel Manager. |

## Where the Channel Manager is in the dashboard

All pages belong to the context of a hotel (the "Context" field, see [The interface](../getting-started/interface.md)).

| Navigation | Page |
| --- | --- |
| Channel Manager › Portals | The hotel's connected portals |
| Channel Manager › Bookings | The bookings that came from the portals |
| Channel Manager › Task queue | The jobs LeoFlex runs in the background |
| Logs › Channel Manager | The log of the Channel Manager |
| Settings › Channel Manager | Price format, payments, price adjustment |

Only users who are account administrators in apaleo see these pages.

## Plans

| Plan | Scope |
| --- | --- |
| Basic | Connect portals, mapping, send availability and prices, write bookings into apaleo, record payments, log |
| Communication | Basic plus the guests' messages from the portals. They appear in the inbox of the Messaging module, see [Inbox](../messaging/inbox.md). |

The plan is chosen when the module is activated, see [Activate and manage modules](../account/modules.md).

## Related pages

- [Activate and manage modules](../account/modules.md) – book the Channel Manager for a hotel
- [Notifications](../account/notifications.md) – which Channel Manager events trigger a notification
