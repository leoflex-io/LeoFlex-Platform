---
title: The dashboard
summary: The start page of the account and of each hotel – add, arrange, rename, configure and remove the widgets of the modules; which widgets exist and what they show.
description: "The LeoFlex dashboard for the account and each hotel: add, arrange, rename, configure and remove module widgets, and which widgets exist and what they show."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# The dashboard

The dashboard is the first page after signing in. It shows tiles, the widgets, with figures and lists of the active
modules. Every user decides which widgets stand there: separately for the account and for each hotel.

## Requirements

- At least one active module. Without a module the dashboard shows "No modules active yet" and the "Activate new module"
  button, see [Activate and manage modules](../account/modules.md).
- A widget of a hotel module exists only for hotels that have the module booked.

## Account and hotel

| Context | What the widgets show |
| --- | --- |
| Account | The figures of all hotels together, or of the hotels chosen as data sources in the widget. Plus the widgets of the account modules, for example Messaging. |
| Hotel | Only the figures of this hotel. The widgets of the account modules are not available here. |

The hotel's dashboard opens when the hotel is selected in the "Context" field and "Dashboard" is clicked in the
navigation. How to switch the context: [The interface](interface.md).

## Add widgets

1. Click "Add widgets": at the top right (frame 1) or on the empty dashboard (frame 2).

   ![The empty dashboard in the "Account" context: "This dashboard is still empty". Frame 1 marks "Add widgets" at the top right, frame 2 the same button in the middle.](bilder/dashboard-empty.png)

2. In the "Manage widgets" dialog, click the module (frame 1). Next to the name is the number of its widgets, below it the
   booked plan.
3. Point at the widget and click "Add" (frame 2). The arrows on the left and right page through the module's widgets.

   ![The "Manage widgets" dialog with the modules Automatic Room Assignment, Channel Manager, Guest registration, Messaging and Smart Locks. Frame 1 marks the open module "Channel Manager" with "6 widgets" and the plan "Communication", frame 2 the widget "Booking sources" with the "Add" button.](bilder/dashboard-widget-library.png)

4. Add further widgets, then close the dialog with the cross at the top right.

An added widget appears on the dashboard at once, in the first free place. In the dialog it then carries the "Remove"
button.

## Arrange and edit widgets

![The dashboard in the "Account" context with four widgets: Booking sources, Upcoming arrivals, Read and unread, Unread messages. Frame 1 marks the handle to the left of the title "Booking sources", frame 2 the button with the three dots on the right of the widget, frame 3 "Add widgets".](bilder/dashboard-widgets.png)

| No. | Control | Purpose |
| --- | --- | --- |
| 1 | Handle (six dots) | Drag the widget to another place with the mouse button held down. The other widgets make room. |
| 2 | Three dots | Opens the widget's menu. The button appears while the mouse is over the widget. |
| 3 | Add widgets | Opens the "Manage widgets" dialog. |

The widget's menu:

![The open menu of a widget with "Rename", "Open settings" and "Hide widget".](bilder/dashboard-widget-menu.png)

| Entry | Effect |
| --- | --- |
| Rename | Opens "Rename widget". Enter a title of your own in the "Widget title" field, then "Save title". An empty field restores the default title. |
| Open settings | Opens "Widget settings", see below. |
| Change widget size | Switches between the widget's sizes, for example from one to two columns. Only for widgets with several sizes. |
| Hide widget | Takes the widget off the dashboard. "Add widgets" brings it back, with the default settings. |

LeoFlex saves every change at once, for the signed-in user and the selected context. Other users see their own
dashboard.

## Configure a widget

1. Click "Open settings" in the widget's menu.
2. Set the fields.
3. Click "Save settings". "Close" discards the changes.

![The "Widget settings" dialog of the Booking sources widget with the fields "Data sources" (Alpenblick Innsbruck, Alpenblick Salzburg), "Time period" (Last 30 days) and the switch "Show legend", below it "Close" and "Save settings".](bilder/dashboard-widget-settings.png)

| Field | Values | Default | Meaning |
| --- | --- | --- | --- |
| Data sources | the account's hotels, several can be chosen | all hotels | Account only: the hotels whose figures the widget adds up. The line below the widget names the selection, for example "All 2 properties". |
| Time period | "Last 7 days", "Last 14 days", "Last 30 days", "Last 180 days", "Last 360 days" | per widget, mostly 30 or 7 days | Which period goes into the figures. |
| Data density | "Daily", "Weekly", "Every 2 weeks", "Monthly" | "Daily" | Trend widgets only: how many days one point of the curve sums up. |
| Show legend | on, off | per widget | Shows the entries with their figures next to the chart. |

Which fields appear depends on the widget. List widgets have fields of their own, for example "Window" and "Maximum rows"
for "Upcoming arrivals".

## The widgets of the modules

The widgets read their figures again every 15 seconds. In a list, the arrow on the right of a row opens the entry in the
module.

| Module | Widget | Shows | Context |
| --- | --- | --- | --- |
| Channel Manager | Booking sources | Which portals delivered the bookings of the period, as a ring. | Account, hotel |
| Channel Manager | Booking trend | Bookings received per portal over time. | Account, hotel |
| Channel Manager | Upcoming arrivals | Bookings arriving within the next days, by arrival date. | Account, hotel |
| Channel Manager | Booking processing | How the portals' bookings were processed: succeeded, with warning, failed. | Account, hotel |
| Channel Manager | VCC charges | How the portals' virtual credit cards were charged: succeeded, waiting, failed. | Account, hotel |
| Channel Manager | Failed VCC charges | Bookings whose last card charge was declined for good. | Account, hotel |
| Messaging | Read and unread | How many guest messages are answered and how many are still waiting. | Account |
| Messaging | Channels | Which channels the guest messages arrived on. | Account |
| Messaging | Message trend | Guest messages per channel over time: portals, WhatsApp, Microsoft 365, email. | Account |
| Messaging | Unread messages | Conversations where a guest message is waiting for an answer. | Account |
| Messaging | AI hand-overs | Conversations the AI concierge handed over to the team. | Account |
| Smart Locks | PIN status | Successful and failed PIN creations and PIN deletions. | Account, hotel |
| Smart Locks | PIN activity | Generated, updated, deleted and failed PINs over time. | Account, hotel |
| Smart Locks | PIN code list | The latest active PIN codes of the reservations. | Account, hotel |
| Guest registration | Registration status | How the guest registrations of the period are distributed over their statuses. | Account, hotel |
| Guest registration | Registration statistics | Final registrations, initial registrations, pre-registrations, cancellations and failures over time. | Account, hotel |
| Guest registration | Open registrations | Open, failed or outdated guest registrations. | Account, hotel |
| Room assignment | Statistics | Which room categories were assigned most often. | Account, hotel |
| Room assignment | Assignment trend | Successful assignments per room category over time. | Account, hotel |
| Room assignment | Assignment list | The latest room assignments. | Account, hotel |

What the figures mean in detail is explained in the module's chapter.

## Common errors

| Observation | Cause | Remedy |
| --- | --- | --- |
| The "Manage widgets" dialog does not list a module. | The module is not active, or it is not booked for the hotel. | Activate the module, see [Activate and manage modules](../account/modules.md). |
| A Messaging widget is missing in the hotel. | Messaging applies to the whole account. | Add it in the "Account" context. |
| A widget shows no figures. | There was no data in the period, or a hotel without the module is chosen under "Data sources". | Extend the "Time period" or check the data sources. |
| The red dialog "An error occurred" | The figures could not be loaded, for example because the internet connection dropped. | Check the internet connection; if it persists, report it with "Get support", see [Error codes](../help/error-codes.md). |

## What this function does not do

- No shared dashboard for everyone: every user has their own.
- No editing of data: the widgets show, the work happens in the modules.

## Related pages

- [The interface](interface.md) – context and navigation
- [Activate and manage modules](../account/modules.md) – no widgets without an active module
- [Onboarding](onboarding.md) – what happens before the first dashboard
