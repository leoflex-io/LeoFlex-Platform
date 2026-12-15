---
title: Room assignment
summary: What automatic room assignment does, how the Standard and Plus plans differ, and where its settings and log are.
description: "Room assignment in LeoFlex: new reservations from apaleo get a room automatically; how the Standard and Plus plans differ, and where settings and log are."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Room assignment

Automatic room assignment gives every new reservation of a hotel a room from the booked category. It works as soon
as apaleo reports the new reservation to LeoFlex; nobody at the front desk has to pick a room by hand. The module is
booked per hotel.

## Standard and Plus

| | Standard | Plus |
| --- | --- | --- |
| Who picks the room | apaleo, with its own automatic assignment | LeoFlex, following the hotel's rules |
| When | as soon as the reservation is created | as soon as the reservation is created, or a set number of hours before arrival |
| Room order | – | the hotel's own order of rooms |
| Room condition | – | on the arrival day clean rooms first, from a set time on clean rooms only |
| Services | – | a booked service (for example a dog) requires a room with an attribute (for example dog-friendly) |
| Excluded integrations | – | reservations from, for example, a check-in terminal get no room from LeoFlex |
| Settings | none | "Settings" › "Automatic room assignment" |
| Log | "Logs" › "Automatic room assignment" | "Logs" › "Automatic room assignment" |

Both plans assign a room only to reservations with the status "Confirmed" in apaleo. If a reservation already has a
room, the module changes nothing.

The plan is chosen and changed under "Modules", see [Activate and manage modules](../account/modules.md).

## Who sees the pages

Settings and log are in the hotel's navigation. Only users who are account administrators in apaleo see them.

## Pages of this chapter

| Page | Content |
| --- | --- |
| [Settings](settings.md) | Plus: timing, clean rooms, retries, excluded integrations, services and room order |
| [Log](logs.md) | Every assignment with result, room and details, for Standard and Plus |

## Notifications and widgets

- Under "Account" › "Notifications" each user decides which room-assignment events they are told about, for example
  "Assignment failed" or "No clean room available". See [Notifications](../account/notifications.md).
- The dashboard offers the widgets "Statistics", "Assignment trend" and "Assignment list". See
  [The dashboard](../getting-started/dashboard.md).

## What this module does not do

- It does not change a room a reservation already has, and it does not swap rooms between reservations.
- It does not create categories, rooms, attributes or services. These are maintained in apaleo.
- It never assigns a room of a category other than the booked one.
