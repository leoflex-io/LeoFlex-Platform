---
title: Room assignment settings
summary: Set the rules of room assignment Plus – timing, clean rooms on the arrival day, retries, excluded integrations, services with unit attributes and the room order.
description: "Room assignment Plus settings: timing, clean rooms on the arrival day, excluded integrations, services that require a unit attribute and the room order."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Room assignment settings

With the Plus plan each hotel decides when LeoFlex assigns a room, which rooms qualify and in which order they are
given out. The page has three tabs: "Assignment", "Services" and "Order".

The Standard plan has no settings: there, apaleo picks the room. The difference is described in the
[overview](./).

## Requirements

- The hotel has booked room assignment on the Plus plan.
- The user is an account administrator in apaleo.
- Categories, rooms, unit attributes and services exist in apaleo. LeoFlex reads them from there.

## Open the settings

1. In the navigation, choose the hotel as context, for example "Alpenblick Innsbruck".
2. Click "Settings" › "Automatic room assignment".

If the hotel does not have Plus, the page shows only "Room Assignment Plus is currently not active for this
property."

## The "Assignment" tab

![The "Assignment" tab of the page "Automatic room assignment". Frame 1 marks the tabs "Assignment", "Services" and "Order", frame 2 the section "When rooms are assigned" with "Before arrival" and 7 hours, frame 3 the section "Clean rooms on the arrival day" with 6 hours, "Every 30 minutes" and "30 minutes before", frame 4 the section "Integrations without automatic assignment" with the integration ALPB-SP-KIOSK, frame 5 the "Preview" with arrival 15:00, assignment 08:00 and last attempt 14:30.](bilder/settings-assignment.png)

| No. | Area | Purpose |
| --- | --- | --- |
| 1 | Tabs | Switch between "Assignment", "Services" and "Order". |
| 2 | When rooms are assigned | When a reservation gets its room. |
| 3 | Clean rooms on the arrival day | From when on only clean rooms are given out, and how often LeoFlex tries again. |
| 4 | Integrations without automatic assignment | Reservations from these programs get no room from LeoFlex. |
| 5 | Preview | What the values mean, in clock times, for an arrival at the hotel's check-in time. |

### Fields

| Field | Required | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| When rooms are assigned | yes | "When the reservation arrives", "Before arrival" | "When the reservation arrives" | "When the reservation arrives": the room is assigned as soon as the reservation is created in apaleo. "Before arrival": only a set number of hours before arrival. |
| Hours before arrival | yes, with "Before arrival" | 1 to 336 | 7 | Counted from the reservation's arrival time in apaleo. LeoFlex checks every 15 minutes which reservations are due, so the room comes up to 15 minutes later, never earlier. Reservations that arrive after this point get a room right away. |
| Clean rooms only: hours before arrival | yes | 0 to 24 | 6 | From this point on LeoFlex only assigns rooms that are clean, not occupied and free for the whole stay. 0 means: only from the arrival time. |
| No suitable room free – retry | yes | "No automatic retry", "Every 15 minutes", "Every 30 minutes", "Every hour", "Every 2 hours", "Every 3 hours" | "Every 15 minutes" | If no clean room is free once "clean rooms only" applies, the reservation is deferred, not failed. LeoFlex tries again at this interval. |
| Last attempt before arrival | yes | "No last attempt", "15 minutes before", "30 minutes before", "1 hour before" | "30 minutes before" | One last attempt this many minutes before the arrival time; retries never run later. |
| Integrations | no | integrations from the list or typed client IDs, at most 50 | none | If one of these integrations creates a reservation in apaleo, LeoFlex assigns it no room. |

On the first failure the team is notified ("No clean room available"). Further attempts run without new
notifications and end as soon as a room is assigned – also if someone assigns one by hand in apaleo – or the guest
has left.

### How LeoFlex picks the room

Only rooms of the booked category qualify that apaleo reports as free for the whole stay. Then the phase decides:

| Phase | When | Which room |
| --- | --- | --- |
| Order only | before the arrival day | the first free room of the hotel's order |
| Condition first | on the arrival day, until "clean rooms only" applies | clean first, then to be inspected, then dirty, occupied last; within each step the hotel's order |
| Clean rooms only | from "Clean rooms only: hours before arrival" | only clean and unoccupied rooms, in the hotel's order |

The arrival day is the hotel's calendar day.

### Preview

The preview converts the values for an arrival at the hotel's standard check-in time in apaleo, for example:

| Line | Example | Meaning |
| --- | --- | --- |
| Arrival in apaleo | 15:00 | The hotel's check-in time in apaleo. |
| Assignment | 08:00 | 7 hours before 15:00. With "When the reservation arrives" it reads "on arrival of the reservation". |
| Clean rooms preferred | until 09:00 | Phase "condition first"; "not applicable" if no assignment can fall into this phase. |
| Clean rooms only | from 09:00 | 6 hours before 15:00. |
| Retry | every 30 min | "off" with "No automatic retry". |
| Last attempt | 14:30 | "off" with "No last attempt". |

If a point lies before the arrival day, the preview shows "Day before" or "… days before". Reservations with a
different arrival time, for example from a rate with a later check-in, use their own arrival time.

> **Tip:** A hotel with check-in at 15:00 and housekeeping from 08:00 works well with "Before arrival", 7 hours, and
> "clean rooms only" 6 hours before arrival: rooms are given out at 08:00, while the hotel's order and the room
> condition still count; from 09:00 only what is already clean.

### Exclude integrations

The list offers the integrations that created reservations in this hotel in the last 30 days, with the number of
their reservations. Further client IDs can be typed and confirmed with Enter. The cross on an integration removes it
again.

A typical case is a check-in terminal that creates walk-in guests and assigns their rooms itself. For an excluded
reservation LeoFlex writes only a log entry with the result "Warning" and sends no notification. The decision is
made when the reservation is created: a reservation that arrived before the integration was excluded and is still
waiting for its assignment time still gets its room.

## The "Services" tab

A booked service can require a room with a certain attribute: a guest who brings the dog gets a dog-friendly room.
Services and unit attributes come from apaleo; LeoFlex maps one to the other.

![The "Services" tab. Frame 1 marks the notice on the effect of the mapping, frame 2 the mappings "Dog" to "Dog-friendly" (4 rooms: 101, 102, 103, 104) and "Baby cot" to "Room for a baby cot" (8 rooms), frame 3 the buttons "Add row" and "Remove all mappings", frame 4 the section "If no room with the attribute is free" with the option "Assign no room and notify the team" selected.](bilder/settings-services.png)

| No. | Area | Purpose |
| --- | --- | --- |
| 1 | Notice | If a mapped service is booked, only rooms with the attribute qualify. If several are booked, the room must have all attributes. |
| 2 | Mappings | One service and one attribute per row. Below, the rooms that carry the attribute in apaleo. |
| 3 | Buttons | "Add row" appends an empty row; "Remove all mappings" clears the list after a confirmation. |
| 4 | If no room with the attribute is free | What happens if no room with the attribute is free. |

### Add a mapping

1. Click "Add row" if there is no empty row.
2. Under "Service (apaleo)" choose the service, for example "Dog".
3. Under "Unit attribute (apaleo)" choose the attribute, for example "Dog-friendly".
4. Below the row, check which rooms carry the attribute ("4 rooms with this attribute: 101, 102, 103, 104").
5. Click "Save" at the top right.

The red minus at the end of a row ("Remove mapping") deletes it. This change, too, applies only after "Save".

### Fields

| Field | Required | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| Service (apaleo) | yes, once the row has an attribute | the hotel's services in apaleo, with code | empty | The service that requires the attribute. |
| Unit attribute (apaleo) | yes, once the row has a service | the unit attributes in apaleo, with the number of rooms | empty | The attribute a room must have for this service. |
| If no room with the attribute is free | yes | "Assign another room of the same category, without the attribute", "Assign no room and notify the team" | "Assign no room and notify the team" | The first option assigns a room of the booked category without the attribute and notes it in the log. The second assigns nothing and notifies the team ("No room with the required attribute"). |

At most 50 mappings. An entirely empty row is skipped when saving, a duplicate is saved once. The hotel's room order
applies in both cases. If a room with the attribute is free but not clean yet, LeoFlex waits for housekeeping instead
of falling back.

> **Tip:** Common mappings are "Dog" to an attribute for dog-friendly rooms, "Baby cot" to the rooms a cot fits into,
> and a service for accessible rooms to the attribute "Accessible". If the row says "No room has this attribute in
> apaleo.", every reservation with this service would find no suitable room: first assign the attribute to rooms in
> apaleo.

### Services and attributes deleted in apaleo

If a mapped service or attribute is deleted in apaleo, the row stays with its saved name, is marked red and reads
"Deleted in apaleo".

| Note below the row | Meaning | What to do |
| --- | --- | --- |
| "The attribute "…" no longer exists in apaleo, …" | No room carries the attribute any more; every reservation with the service finds no suitable room. LeoFlex notifies the team per reservation ("Mapped attribute deleted in apaleo"). | Choose another attribute or remove the row, then "Save". |
| "The service "…" no longer exists in apaleo. …" | The service can no longer be booked; the row has no effect. | Remove the row. |
| "Neither the service nor the attribute exists in apaleo any more. …" | The row has no effect. | Remove the row. |

## Save

The tabs "Assignment" and "Services" save together with "Save" at the top right. The button becomes active as soon
as something has changed. Afterwards "The room assignment settings were saved." appears. The new rules apply to
every assignment from that moment on.

## The "Order" tab

The order decides which free room of a category is given out first. It applies in every phase, within each step.

![The "Order" tab with the notice "How sorting works" and four categories. The category "Superior Double" (12 rooms) is open and shows rooms 207 to 212, then 201 to 206. Frame 1 marks the handle for moving the category, frame 2 the buttons for sorting ascending and descending, frame 3 the rooms of the category, frame 4 the button "Save order".](bilder/settings-order.png)

| No. | Area | Purpose |
| --- | --- | --- |
| 1 | Handle | Drag the category up or down with the mouse. |
| 2 | Sort | "Sort room names ascending" or "descending": orders the category's rooms by name. |
| 3 | Rooms | The rooms of the open category in their order, read from left to right and top to bottom. |
| 4 | Save order | Saves the order. |

### Set the order

1. Click the "Order" tab.
2. Click a category to open it. Only one category is open at a time.
3. Drag the rooms into place with the mouse, or use the sort buttons.
4. Click "Save order" at the top right.

The message "The room order was saved." confirms it. The order saves independently of the other two tabs. Rooms that
were never ranked, for example a new room in apaleo, follow the ranked ones by name. Every saved change triggers the
notification "Sort order changed".

> **Tip:** Rooms the hotel prefers to give out – quiet courtyard side, newly renovated – go to the front; rooms that
> should stay free for late bookers go to the back.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "Room Assignment Plus is currently not active for this property." | The hotel has the Standard plan, or the module is not active. | Book the Plus plan under "Modules", see [Activate and manage modules](../account/modules.md). |
| "The room assignment settings could not be loaded." | LeoFlex could not reach apaleo. | Reload the page. If the message stays, [send a support request](../help/support-request.md). |
| "The room assignment settings could not be saved." | The values were not accepted, for example because apaleo does not know a service or attribute. | Check services and attributes and save again. |
| "Please choose a service and a unit attribute." | A row has only one of the two. When saving, the page therefore switches to "Services" and marks the row. | Choose the missing value or remove the row. |
| "apaleo has no check-in time for this property." | The preview has no time to calculate with. Assignment still works, with each reservation's arrival time. | Maintain the hotel's check-in time in apaleo. |
| "No rooms are currently available from apaleo for this property." | apaleo reports no rooms for the hotel. | Check in apaleo that rooms exist. |
| "The room order could not be saved." | The order was not accepted. | Save again; if the message stays, reload the page. |

## What this function does not do

- It does not assign a room to a single reservation by hand. That is done in apaleo.
- It does not create unit attributes, services or check-in times.
- It does not prefer one category over another: the booked category is always assigned.
- The rules do not apply retroactively to reservations that already have a room.

## Related pages

- [Log](logs.md) – every assignment with result and details
- [Notifications](../account/notifications.md) – who is told about warnings and failures
- [Activate and manage modules](../account/modules.md) – book the Standard or Plus plan
