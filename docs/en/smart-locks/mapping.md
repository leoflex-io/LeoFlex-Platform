---
title: Map locks to rooms
summary: On the "Mapping" tab, map every lock to an apaleo room or a shared area, switch it on and understand why a lock cannot be mapped.
description: "Map smart locks to rooms: assign each lock to an apaleo room or a shared area, switch it on, read the battery level, locks that accept no PIN codes."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Map locks to rooms

The mapping tells LeoFlex which lock belongs to which apaleo room. Only mapped locks that are switched on receive
codes. A lock on a shared door (main entrance, ski room, garage) is mapped as a shared area and then receives the code
of every guest.

## Prerequisites

- At least one connection to a manufacturer exists ([Set up](setup.md)).
- The settings are unlocked ([Lock and unlock the settings](setup.md#lock-and-unlock-the-settings)).
- The rooms exist in apaleo. LeoFlex reads them from there.

## Steps

1. Open "Settings" › "Smart Locks". The "Mapping" tab is preselected.
2. In the row of a lock, under "Assignment mode", choose "Room" or "Inherited general area".
3. For "Room": choose the room under "Room (apaleo)".
4. For "Inherited general area": check "Start time" and "End time".
5. Switch on "Active".

LeoFlex saves every change half a second after the entry; there is no save button.

![The "Mapping" tab with twelve locks. Frame 1 marks the status "Locked" of Room 101, frame 2 the fields "Assignment mode" (Room) and "Room (apaleo)" (101), frame 3 the fields "Start time" 06:00 and "End time" 23:00 of the main entrance, frame 4 the notice about the missing Smart Hosting subscription for Room 106, frame 5 the "Active" switch of Room 101. Further down are an Opener without a keypad and the unreachable Room 109.](bilder/mapping-overview.png)

| No. | Column | Meaning |
| --- | --- | --- |
| 1 | Status | What the lock last reported, see [Status of a lock](#status-of-a-lock). |
| 2 | Assignment | Assignment mode and room. |
| 3 | Assignment of a shared area | The times at which the guest code opens this door. |
| 4 | Notice instead of an assignment | The lock does not accept PIN codes; the notice gives the reason. |
| 5 | Active | Whether LeoFlex creates codes for this lock. |

Below the name of every lock is the manufacturer's "Smart Lock Id".

## Fields

| Field | Required | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| Assignment mode | yes | "Room", "Inherited general area" | Room | "Room": the lock belongs to exactly one apaleo room and receives the code of that room's guests. "Inherited general area": the lock is on a shared door and receives the code of every guest of the hotel – the same PIN as on the room. |
| Room (apaleo) | for "Room" | the rooms from apaleo, as "Name (ID)", and "— No room assigned —" | — No room assigned — | The lock's room. A room that already has another lock is not offered. |
| Start time | for a shared area | time HH:mm | "Activation time on arrival day" from the configuration | From this time on the guest code opens this door on the arrival day. Tip: earlier than on the room, so the guest can drop off luggage or use the ski room. |
| End time | for a shared area | time HH:mm | "Deactivation time on departure day" from the configuration | Until this time the guest code opens this door on the departure day. Tip: later than on the room, so the guest can get to skis or luggage after check-out. |
| Active | – | on, off | off | On: LeoFlex creates codes for this lock. Off: no new codes; LeoFlex removes emergency and housekeeping codes from the lock. The switch is missing for locks without PIN support and greyed out for unreachable locks. |

Which shared areas receive the code of a single reservation can be changed per code
([Codes](codes.md#show-dependencies)).

## Confirmations

When someone changes a lock that is already working (switched on and mapped), LeoFlex asks first:

| Dialog | When | Confirm with |
| --- | --- | --- |
| Change room mapping | a different room is chosen | "Change mapping" |
| Remove room mapping | "— No room assigned —" is chosen | "Remove mapping" |
| Change assignment mode | from "Room" to "Inherited general area" or back | "Change mode" |
| Deactivate smart lock | "Active" is switched off | "Deactivate" |

"Cancel" leaves everything as it was.

## Status of a lock

| Display | Meaning |
| --- | --- |
| Locked, Unlocked | State of the bolt at the last check. |
| Door open, Door closed | State of the door, if the lock has a door sensor. |
| Online | The device can be reached; it reports no bolt state. |
| Offline | The lock cannot be reached. Mapping and the "Active" switch cannot be changed then; instead of the fields it reads "This device is currently unreachable." |
| Calibrating, Locking, Unlocking, Updating, Booting | The lock is busy. |
| Uncalibrated, Blocked, Deactivated, Removed, Not paired | The lock needs attention in the manufacturer's app. |

## Battery level

The "Battery level" column shows the lock's battery in percent and the state of the keypad battery ("OK" or
"Critical"). The icon is green above 40 %, orange from 21 to 40 % and red up to 20 %. The value comes from the last sync
with the manufacturer. For an unreachable lock it is the last known level.

![Section of the "Mapping" tab in a wide window with the "Battery level" column. Frame 1 marks "Battery: 18 %" with a red icon and "Keypad battery: OK" for Room 103.](bilder/mapping-battery.png)

The column appears only when the window is wide enough for all columns, for example on a large screen in full screen.
In a narrower window the arrow on the left of the row shows it in the expanded part. The tab on the
reservation in apaleo also shows the battery level of the room lock ([In apaleo](apaleo.md)). When a battery drops
below 20, 10 or 5 %, LeoFlex reports it as a notification ([Notifications](../account/notifications.md)).

## Locks that cannot be mapped

Instead of the fields, a notice appears when the lock does not accept PIN codes:

| Notice (shortened) | Cause | Remedy |
| --- | --- | --- |
| "An active Smart Hosting subscription is required for this Nuki SmartLock. …" | The NUKI connection was made automatically, and the lock has no Smart Hosting subscription. | Buy the subscription from Nuki via "here" and enter the given Smart Lock Id there. Or connect NUKI manually with an API token ([Set up](setup.md#connect-nuki-manually-api-token)). |
| "No Nuki Keypad is paired with this Nuki device. …" | No keypad on the lock; a Nuki Opener never has one. | Pair a keypad in the Nuki app, then synchronize the connection. |
| "No Tedee Keypad is paired with this Tedee lock. …" | No keypad on the lock. | Pair a keypad in the Tedee app, then synchronize. |
| "According to Seam, this device cannot store access codes." | The device has no code function. | – |
| "This device can only issue offline codes …" | The device calculates its codes itself; LeoFlex writes codes online. | – |
| "This device assigns its PIN codes itself. …" | LeoFlex gives a room and its shared areas the same PIN; the device does not allow that. | – |
| "This device does not support PIN codes." | General case. | – |

A lock without PIN support still counts as a connected lock for billing as long as its connection exists.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "No smart lock devices found. Connect a provider first." | No connection, or the account at the manufacturer holds no locks. | Connect ([Set up](setup.md)), or add locks at the manufacturer and synchronize. |
| Room missing from the list | It is already mapped to another lock. | Remove the mapping from the other lock. |
| Fields greyed out | The settings are locked, or the lock cannot be reached. | Unlock, or check the lock in the manufacturer's app. |
| "Please correct the times before saving the mappings." | "Start time" or "End time" is incomplete. | Enter the full time. |
| "Could not save mappings." | The connection to LeoFlex is interrupted, or the settings were locked in the meantime. | Reload the page. |

## What this function does not do

- It does not create rooms; they come from apaleo.
- It does not rename locks; the name comes from the manufacturer's app.
- It does not map two locks to one room. For a second door of a room, "Inherited general area" is the way; that door
  then receives the code of every guest, unless the dependencies are narrowed per code.

## Related pages

- [Set up](setup.md) – connection, configuration, lock
- [Codes](codes.md) – which codes mapped locks receive
- [Status](status.md) – locks online and offline at a glance
