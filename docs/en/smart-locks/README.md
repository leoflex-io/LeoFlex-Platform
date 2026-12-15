---
title: Smart Locks
summary: What the Smart Locks module does, which manufacturers the Standard and Premium plans connect, where the module's pages are and in which order it is set up.
description: "Smart Locks in LeoFlex: PIN codes per apaleo reservation on the locks, the Standard plan with NUKI and Tedee, Premium with Seam, and the setup order."
audience: users
area: frontend
language: en
updated: 2026-12-08
---

# Smart Locks

The Smart Locks module connects a hotel's PIN-capable locks to apaleo. For every reservation with an assigned room,
LeoFlex writes a PIN code to the room's lock and to the locks of the shared areas (main entrance, ski room …). The code
opens from the arrival day until the departure day; afterwards LeoFlex deletes it from the lock again. In addition
there are emergency codes per lock and one shared housekeeping code.

The module is booked per hotel. Only account administrators in apaleo see the module's pages in the dashboard.

## Plans

The plan decides which manufacturers can be connected.

| Plan | Manufacturers | Connection methods |
| --- | --- | --- |
| Standard | NUKI, Tedee | NUKI: automatic (Nuki Web) or manual with an API token; Tedee: automatic |
| Premium | Seam – through Seam, the locks of 15 manufacturers, among them Yale, Schlage and TTLock ([list](setup.md)) | automatic through Seam's sign-in page |

Premium offers Seam only, not NUKI and Tedee in addition. A hotel with NUKI or Tedee locks books Standard.

Both plans bill per connected lock and month, at least the plan's minimum. Every lock of a connection counts, also one
that is not mapped to a room. Prices and booking: [Modules](../account/modules.md).

## Where the module is in the dashboard

All entries are in the hotel context (the "Context" field at the top of the navigation).

| Navigation | Page | Content |
| --- | --- | --- |
| Smart Locks › Task Queue | [Status](status.md) | Connections, locks and the jobs sent to the locks |
| Smart Locks › Access Management | [Codes](codes.md) | Reservation codes, emergency codes, housekeeping code |
| Logs › Smart Locks | [Log](logs.md) | Every activity on a lock with its result |
| Settings › Smart Locks | [Set up](setup.md), [Mapping](mapping.md), [In apaleo](apaleo.md) | Tabs "Mapping", "Configuration", "Connections", "apaleo integration" |

## Set up in this order

1. Book Smart Locks for the hotel ([Modules](../account/modules.md)).
2. Prepare at the manufacturer and create the connection ([Set up](setup.md)).
3. Map every lock to a room or a shared area ([Mapping](mapping.md)).
4. Set the lead time, the times, emergency and housekeeping codes ([Set up](setup.md#configuration)).
5. Lock the settings ([Set up](setup.md#lock-and-unlock-the-settings)).
6. Activate the views in apaleo ([In apaleo](apaleo.md)).

## Pages of this chapter

- [Set up](setup.md) – prepare at the manufacturer, connect, configuration, lock the settings
- [Mapping](mapping.md) – map locks to rooms and shared areas
- [Status](status.md) – connections, locks, batteries and the jobs sent to the locks
- [Codes](codes.md) – how guest, emergency and housekeeping codes come about, how long they are valid and how they reach the guest
- [In apaleo](apaleo.md) – the tab on the reservation, the menu and the dashboard tile in apaleo
- [Log](logs.md) – every activity on a lock, with the error text

## What the module does not do

- It does not open or lock doors remotely: the dashboard has no button for it.
- It does not send the code to the guest by itself. The code is ready to copy in apaleo and in LeoFlex; the hotel sends
  it, or the AI concierge of the Messaging module does if it is allowed to ([AI concierge](../messaging/ai-concierge.md)).
- It does not manage key cards or locks without a keypad.

## Related pages

- [Modules](../account/modules.md) – book and cancel plans
- [Notifications](../account/notifications.md) – which smart lock events are reported by e-mail
