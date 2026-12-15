---
title: Smart lock codes
summary: How reservation, emergency and housekeeping codes come about, how long they are valid, how they reach the guest and what access management can do with them.
description: "Smart lock codes: how reservation, emergency and housekeeping codes come about, how long they are valid, how they reach the guest, and access management."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Smart lock codes

LeoFlex knows three kinds of PIN codes. LeoFlex creates and deletes the reservation code itself, triggered by the
reservation in apaleo. Emergency and housekeeping codes are kept ready by LeoFlex when they are switched on in the
configuration ([Set up](setup.md#configuration)). The "Smart Locks" › "Access Management" page shows the codes and
allows changes.

## The three kinds of codes

| Code | For whom | How many | Valid | Where to see it |
| --- | --- | --- | --- | --- |
| Reservation code | the guest of a reservation | one per reservation, the same PIN on the room and the shared areas | from the arrival day at the activation time until the departure day at the deactivation time | "Access Management" › "Reservation codes"; tab on the reservation in apaleo |
| Emergency code | when the reservation code does not open or is missing | three per lock, different for each lock | until the next rotation; without rotation without end | "Access Management" › "Emergency code", on request only |
| Housekeeping code | housekeeping and maintenance | one for all locks of the hotel | without end or until the next rotation | "Housekeeping code" button |

## How a reservation code comes about

LeoFlex plans the code as soon as a reservation in apaleo has a room and a switched-on lock is mapped to that room
([Mapping](mapping.md)). A reservation with only a category assigned does not get a code yet.

| Event in apaleo | What LeoFlex does |
| --- | --- |
| Room assigned | Plans the code for the arrival day at the "Activation time on arrival day", minus the "Code lead time (days)". If that date has already passed, LeoFlex writes the code at once. |
| Date reached | Writes the code to the room lock and the same digits to every shared-area lock, there with its start and end time. |
| Arrival or departure moved | Adjusts the validity; the PIN stays the same. |
| Room changed | Writes the same PIN to the new room's lock and deletes it from the old one. |
| Cancelled, no-show | Deletes the code from all locks. A code that is still planned is not written. |
| Check-out | Deletes the code at the "Deactivation time on departure day". |

Before LeoFlex writes a planned code, it asks apaleo whether the stay is still going ahead. A code that could not be
written is tried again every hour until its validity begins; two hours before that, LeoFlex informs the team if it is
still missing. LeoFlex keeps deleting until the manufacturer confirms the deletion.

### What a PIN looks like

| Rule | Reason |
| --- | --- |
| only the digits 1 to 9 | The Nuki Keypad has no 0. |
| does not start with 12 | Nuki refuses such codes. |
| at least three different digits, no continuously rising or falling sequence | Tedee refuses them; 111111 or 234567 are also easy to guess. |
| 6 digits for NUKI, 5 to 8 for Tedee, per device for Seam | manufacturers' requirements |
| no second identical PIN in the hotel at the same time | A guest must not open someone else's door with their code. |

The name of a code starts with `LF_`, for the reservation code followed by the reservation number (`LF_MUSTER01_1`).
This is how LeoFlex recognizes its codes in the manufacturer's app.

## How the code reaches the guest

LeoFlex does not send the code to the guest on its own. Two ways:

- The hotel copies the code from "Access Management" or from the tab on the reservation in apaleo and sends it through
  its own channels.
- The AI concierge of the Messaging module hands out the code when the hotel has switched on "Allow sending the door
  code": only to the guest of the reservation and not before the arrival day ([AI concierge](../messaging/ai-concierge.md)).

## Access management

Open "Smart Locks" › "Access Management". The "Reservation codes" tab is preselected.

![The "Access Management" page with five reservation codes. Frame 1 marks the tabs "Reservation codes" and "Emergency code", frame 2 the "Housekeeping code" button, frame 3 the search field "Search reservation codes", frame 4 the code 384915 of reservation MUSTER01-1, frame 5 the menu of this row. The row MUSTER02-1 is greyed out, with a progress circle.](bilder/codes-reservation.png)

| No. | Element | Purpose |
| --- | --- | --- |
| 1 | Tabs | "Reservation codes" and "Emergency code" |
| 2 | Housekeeping code | shows the shared housekeeping code, see [below](#housekeeping-code) |
| 3 | Search field | searches code, room, code name and reservation number |
| 4 | Code | the PIN; hovering shows an icon for copying next to it |
| 5 | Menu | the actions on this code |

The table shows the codes of the room locks; the copies on the shared areas are not listed separately. Columns:
"Reservation", "Room", "Smart lock", "Code", "Valid from", "Valid until". In a window of usual width, the arrow on the
left of the row expands "Smart lock" and "Valid from".

A greyed-out row has a job on its way: the code is being changed or deleted, on the departure day for example from
check-out until the deactivation time. Meanwhile a progress circle turns in place of the menu's three dots.

### Menu of a reservation code

![The open menu of the code of MUSTER01-1 with the entries "Change code", "Edit access", "Show dependencies", "Enable deletion protection" and "Delete code".](bilder/codes-room-menu.png)

| Entry | Effect |
| --- | --- |
| Change code | Creates a new PIN for the reservation and writes it to the room and the shared areas. The previous PIN no longer opens afterwards; the validity stays. Message: "Reservation code queued for regeneration." Tip: when the guest passed the code on to others. |
| Edit access | Changes validity, weekdays and daily times, see below. |
| Show dependencies | Defines which shared areas receive this code, see below. |
| Enable deletion protection / Disable deletion protection | Protects the code from deletion, see below. |
| Delete code | Queues the deletion of the code from all locks. After "Delete code" in the dialog this cannot be undone; the tab on the reservation in apaleo creates a new code. Blocked while deletion protection is on. |

### Edit access

![The "Edit access" dialog with the "Always valid" switch, the fields "Valid from date", "Valid from time", "Valid until date", "Valid until time", the access days Monday to Sunday, the fields "Daily access from" and "Daily access until" and the "Save" button.](bilder/codes-edit-access.png)

| Field | Required | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| Always valid | – | on, off | on if the code has no end and no restriction | On: the code opens from its start without an end; end date, access days and daily times are dropped. LeoFlex then deletes it only when apaleo reports the check-out or a cancellation. Tip: only for long-stay guests. |
| Valid from date, Valid from time | yes | from today | start of the code | When the code starts to open. The icon with the dot sets today's date or the current time. |
| Valid until date, Valid until time | yes, except with "Always valid" | from the day after the start | end of the code | Until when the code opens. Tip: enter a late check-out here. |
| Access days | yes, at least one day | Monday to Sunday | all | On which weekdays the code opens. |
| Daily access from, Daily access until | no | time | empty | The daily period in which the code opens. Empty: around the clock. Tip: for day guests or tradespeople. |

"Access days" and "Daily access" are missing for locks connected through Seam: Seam codes know only a start and an
end. "Save" queues the change; message: "Reservation-code access queued for update." The change also applies to the
shared areas of this code.

### Show dependencies

Without a selection of its own, every code goes to all switched-on shared areas. The "Dependent smart locks" dialog
narrows this for the room of this code.

![The "Dependent smart locks" dialog for LF_MUSTER01_1: on the left "Available smart locks" empty, on the right "Assigned smart locks" with "Main entrance" (NUKI: Main building) and "Ski room" (Tedee: Annex), each with a minus sign, below "Save".](bilder/codes-dependencies.png)

1. Remove a shared area from "Assigned smart locks" with the minus sign, add one from "Available smart locks" with the
   plus sign.
2. Click "Save".

A removed shared area loses the code. The selection belongs to the room lock: it also applies to the following guests
of this room. Tip: a room in the annex may not need the main building's entrance.

### Deletion protection

A code with deletion protection stays on the lock until the protection is lifted – also after departure and also when
apaleo reports a cancellation.

- Enable: in the menu "Enable deletion protection", then "Yes, enable deletion protection".
- Disable: in the menu "Disable deletion protection", then "Yes, disable deletion protection"; in the "Confirm
  disabling deletion protection" dialog, request and enter a one-time code that arrives by e-mail.

Tip: only for exceptions, for example a guest whose extension is not yet booked in apaleo. Lift the protection
afterwards, otherwise the code keeps opening.

## Emergency codes

The "Emergency code" tab lists every lock with emergency codes ready: "Smart lock" with the name of the connection,
"Room", "Valid from", "Valid until". Shared areas have no room ("Not set").

![The "Emergency code" tab with Room 101 to 109 and the main entrance, each with "Valid from" Nov 20, 2026 and "Valid until" Dec 20, 2026. Frame 1 marks the menu of the first row.](bilder/codes-emergency.png)

### Reveal an emergency code

1. In the lock's row, click the menu (frame 1) and choose "Reveal emergency code".
2. Confirm the question "Request an emergency code for Room 101 now. …" with "Reveal emergency code".
3. The "Emergency code ready" dialog shows one of the three codes and "Valid until". Hovering shows an icon for copying.

![The "Emergency code ready" dialog with the code 915372 and "Valid until Dec 20, 2026, 10:00 AM".](bilder/codes-emergency-reveal.png)

LeoFlex picks the code at random among the three and writes every reveal with the user's name to the [log](logs.md)
("Emergency code revealed"). After closing, the code can no longer be seen; a new request shows one of the three codes
again. An emergency code opens regardless of any reservation until it is rotated. Tip: hand it out only when the
reservation code does not open, and check the reservation code afterwards.

## Housekeeping code

"Housekeeping code" at the top right shows the shared code of all mapped locks with "Valid until" ("Never expires" or
a date). The code can also be shown while the settings are locked.

![The "Housekeeping code" dialog with the code 736152 and "Valid until: Never expires".](bilder/codes-housekeeping.png)

If housekeeping codes are switched off, "Housekeeping access is disabled" appears with the "Go to settings" button,
which leads to the "Configuration" tab.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "No active smart lock module" | Smart Locks is not booked for this hotel. | Book the module ([Modules](../account/modules.md)). |
| "No reservation codes are currently available." | No reservation with a room and a mapped lock has a code at the moment. | Check the mapping ([Mapping](mapping.md)); planned codes are shown in the [task queue](status.md). |
| "No emergency codes are currently available. …" | Emergency codes are switched off or not written yet. | Switch them on in the configuration. |
| "Could not reveal an emergency code." | No emergency code is ready for the lock, or emergency codes were switched off in the meantime. | Check the task queue. |
| "Code not found in Nuki" | When changing the code, LeoFlex no longer found it on the Nuki lock, for example because someone deleted it in the Nuki app. | "Yes" deletes the entry in LeoFlex; then create a new code in apaleo. "No" keeps it. |
| "Could not update the reservation-code access." | A required field is empty, or the lock (Seam) refuses weekdays and daily times. | Check the fields. |
| Row stays greyed out | The job fails at the lock. | Check the job in the [task queue](status.md). |

## What this function does not do

- It does not create a reservation code without a reservation. A code for a reservation is created by the tab in apaleo
  ([In apaleo](apaleo.md)).
- It does not show codes the hotel created itself in the manufacturer's app.
- It does not send a code to the guest.

## Related pages

- [Set up](setup.md#configuration) – lead time, times, emergency and housekeeping codes
- [In apaleo](apaleo.md) – the code on the reservation
- [Status](status.md) – the jobs behind every code
