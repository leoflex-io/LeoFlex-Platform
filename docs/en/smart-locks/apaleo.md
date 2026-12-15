---
title: Smart Locks in apaleo
summary: Activate the three Smart Locks views in apaleo – tab on the reservation, hotel menu, dashboard tile – and work with the code directly on the reservation.
description: "Smart Locks in apaleo: activate the reservation tab, the hotel menu and the dashboard tile, access by role, and working with the code on the reservation."
audience: users
area: frontend
language: en
updated: 2026-12-14
---

# Smart Locks in apaleo

The front desk mostly works in apaleo. LeoFlex shows Smart Locks there in three places: as a tab on every reservation,
as a menu item of the hotel and as a tile on the hotel's dashboard. Which of them appear, and for which apaleo roles, is
set on the "apaleo integration" tab of the settings.

## Prerequisites

- Smart Locks is booked and set up for the hotel ([Set up](setup.md)).
- The user is an account administrator in apaleo.
- For the tab on the reservation: the locks are mapped ([Mapping](mapping.md)).

## Activate the views

1. Open "Settings" › "Smart Locks" and choose the "apaleo integration" tab.
2. On the card of the view, open the menu with the three dots and choose "Activate".
3. In the dialog, choose the roles, see below, and click "Save access".

![The "apaleo integration" tab with three cards: frame 1 "Smart lock status" with status "Inactive", frame 2 "Smart Locks" with status "Active" and "Access: All roles", frame 3 "Reservation access" with status "Active" and "Access: Property Admin, Front Desk, Front Desk Senior".](bilder/apaleo-settings.png)

| No. | Card | Appears in apaleo as |
| --- | --- | --- |
| 1 | Smart lock status | Tile on the hotel's dashboard, see [Dashboard tile](#dashboard-tile) |
| 2 | Smart Locks | Menu item of the hotel with access management, see [Menu "Smart Locks"](#menu-smart-locks) |
| 3 | Reservation access | Tab on every reservation, see [Tab on the reservation](#tab-on-the-reservation) |

The menu of an active card offers "Edit access" (the same dialog) and "Deactivate" (the view disappears from apaleo).

### Choose the roles

![The "Access in apaleo: Reservation access" dialog with the notice about the roles and one row with a switch each for Account Admin, Property Admin, Accountant, Revenue Manager, Reservation Manager, Front Desk, Front Desk Senior, Housekeeping and more; Property Admin, Front Desk and Front Desk Senior are switched on. At the bottom "Cancel" and "Save access".](bilder/apaleo-roles.png)

- The switch in the header next to "Role" stands for "Visible to every role". Switched on, every role with access to the
  hotel sees the view.
- Switched off: switch the roles on one by one. Below every role name it says what the role is meant for in apaleo.

Tip: grant reservation access to the front desk and management (Front Desk, Front Desk Senior, Property Admin), not to
housekeeping – the tab shows the guest's PIN.

## Tab on the reservation

The "Reservation access" tab shows the code of the open reservation and allows the same actions as
[access management](codes.md). It updates every 15 seconds.

![The tab on reservation MUSTER01-1. Frame 1 marks the access code 384915 with "Valid 11/25/26, 3:00 PM – 11/28/26, 11:00 AM", next to it room smart lock, provider, "Last programmed" and battery 86 %; frame 2 the "Create new code" button next to the status "Active", frame 3 the menu, frame 4 the validity section with "Always valid", date, time, access days and daily times, frame 5 "Available smart locks" and "Assigned smart locks" with main entrance and ski room. Below it "Action jobs".](bilder/apaleo-reservation-tab.png)

| No. | Area | Content |
| --- | --- | --- |
| 1 | Access code | The PIN and its validity period. Next to it: the room lock ("Room smart lock"), the "Provider", when the code was "Last programmed", and the "Battery" of the room lock (as of when, on hover; "Battery low" from the first warning threshold). |
| 2 | Create new code | Creates a new PIN for the room and the shared areas; the old one no longer opens afterwards. To its left the status of the code. |
| 3 | Menu | "Enable deletion protection" or "Disable deletion protection" ([Deletion protection](codes.md#deletion-protection)). "Copy access code". "Delete code". |
| 4 | Validity | The same fields as "Edit access" ([Codes](codes.md#edit-access)); the weekdays as chips "Mon" to "Sun". "Save" becomes active as soon as something is changed. |
| 5 | Additional smart locks | Which shared areas receive the same code ([Show dependencies](codes.md#show-dependencies)). The colored battery icon per lock shows charge and time of reading on hover. |

| Status of the code | Meaning |
| --- | --- |
| Active | The code opens now. |
| Valid from … | The code is on the lock and opens from the given day. |
| Programming | A change is on its way to the lock. |
| Expired | The validity is over. |

Below the code are "Action jobs" (expanded) and "Activity log" (collapsed): the jobs and activities of this reservation
only, as in the [task queue](status.md) and the [log](logs.md).

While a change is on its way to the lock, "Applying your change" covers the tab. It cannot be used meanwhile, so no
second change slips in.

### Without a code on the room lock

If the reservation has no code yet, the tab shows why:

| Display | Meaning | What to do |
| --- | --- | --- |
| Code planned – will be created on … | The code is planned and reaches the lock at the given time. | Nothing. "Create now" writes it at once; before that, "Create the code now?" asks, with the arrival and the regular time. |
| The code is being created … | LeoFlex is writing the code. | Wait; the view updates itself. |
| The code could not be created | All attempts failed, or the next attempt is due. Below it reason, time and, if applicable, "Next automatic attempt at …". | Fix the reason (table below), then "Try again". |
| No active access code | No code and no job. | "Create code". |
| No smart lock assigned | No lock is mapped to the reservation's room. | Map it ([Mapping](mapping.md)) if the room has a lock. |
| No room assigned | apaleo has not assigned a room to the reservation yet. | Assign a room in apaleo. |
| Room could not be determined | LeoFlex did not get an answer from apaleo just now. | Open it again later. |
| No access code possible any more | The reservation is cancelled, a no-show, or the stay is over. | – |

![The tab of a reservation with a planned code: "Code planned – will be created on 12/1/26, 3:00 PM", the notice that the code is created automatically, and the "Create now" button.](bilder/apaleo-reservation-planned.png)

![The tab of a reservation whose code failed: "The code could not be created", the reason "The lock Room 109 could not be reached or did not accept the code.", the time and the "Try again" button.](bilder/apaleo-reservation-failed.png)

| Reason | What to do |
| --- | --- |
| "The lock … refused the code." | Check whether the lock has room for another code; delete old codes in the manufacturer's app. |
| "The connection to the provider of … has to be set up again." | Reconnect the connection in the settings ([Set up](setup.md#manage-connections)). |
| "The connection to the provider of … is missing or switched off." | Check the connection in the settings. |
| "The code for … could not be prepared." | "Try again"; if it persists, contact support. |
| "The lock … could not be reached or did not accept the code." | Check lock, bridge and Wi-Fi in the manufacturer's app, then "Try again". |

## Menu "Smart Locks"

The hotel's menu item in apaleo opens access management with the tabs "Reservation codes" and "Emergency code" and the
"Housekeeping code" button. It works as in the dashboard: [Codes](codes.md).

![Access management in the "Smart Locks" menu in apaleo with the tabs "Reservation codes" and "Emergency code", the buttons "Refresh" and "Housekeeping code" and the table of reservation codes.](bilder/apaleo-property-menu.png)

## Dashboard tile

The "Smart lock status" tile on the hotel's dashboard in apaleo counts the successful and failed PIN creations and
deletions of the last seven days as a ring. A click on a legend entry hides it.

![The "Smart lock status" tile with a ring "4 Total" and the legend "PIN created 3" and "PIN deleted 1", below it "Last 7 days".](bilder/apaleo-dashboard-tile.png)

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "The embedded apaleo session does not match the signed-in LeoFlex account." | A different apaleo user or account is signed in to LeoFlex in this browser. | Reload the page in apaleo; if that does not help, sign out of LeoFlex and open the tab again. |
| "The referenced property could not be resolved." | The hotel is not released in LeoFlex or has not booked Smart Locks. | Check [Hotels](../account/hotels.md) and [Modules](../account/modules.md). |
| "No reservation was provided by apaleo." | The tab was opened without a reservation. | Open it from a reservation. |
| "The target context for this reservation could not yet be resolved to one room smart lock safely." | LeoFlex does not know the reservation's room lock for certain, for example after a room change. | Check the room in apaleo and the [mapping](mapping.md). |
| "Could not activate the integration." | apaleo refused the registration. | Try again later; if it remains, check under "Account" › ["apaleo permissions"](../account/apaleo-permissions.md) whether the plan's app is connected. |

## What this function does not do

- It does not open a door from apaleo.
- It does not send the code to the guest; "Copy access code" puts it on the clipboard.
- It does not show emergency codes on the reservation; they are in the "Smart Locks" menu.

## Related pages

- [Codes](codes.md) – the same actions in the dashboard
- [apaleo permissions](../account/apaleo-permissions.md) – LeoFlex's permissions in apaleo
