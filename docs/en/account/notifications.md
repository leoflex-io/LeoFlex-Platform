---
title: Notifications
summary: Choose which events LeoFlex reports in the dashboard and by email, and read and delete the notifications under the bell.
description: "Set up notifications in LeoFlex: choose per event whether it arrives in the dashboard or by email, and read and delete the notifications under the bell icon."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Notifications

LeoFlex reports events such as a new booking, a failed guest registration or a weak lock battery in two ways: under
the bell in the dashboard and by email. On the "Notifications" page every user chooses for themselves which events
they receive in which way.

## Requirements

- Signed in. Every user sees the page; the settings apply only to the signed-in user.

## Settings

1. In the navigation, expand "Account" and click "Notifications".
2. Click a group to see its notifications. One group is always expanded.
3. In a notification's row, switch "Dashboard" and "Email" on or off. LeoFlex saves every change at once.

![The "Notifications" page with the expanded group "Core notifications" (11 of 11 notifications) and rows such as "Billing profile created" and "API key created", each with a switch for Dashboard and Email. Frame 1 marks the search field, frame 2 the group's header, frame 3 the "Dashboard" column, frame 4 the "Email" column.](bilder/notifications-settings.png)

| No. | Area | Purpose |
| --- | --- | --- |
| 1 | Search | Filters the notifications by name and description. |
| 2 | Group | "Core notifications" for platform events, plus one group per active module. On the right: how many of the group's notifications the search shows. |
| 3 | Dashboard | On: the notification appears under the bell. |
| 4 | Email | On: LeoFlex sends it by email. |

A grey, locked switch means: this notification does not exist on this channel.

### The groups

| Group | Examples |
| --- | --- |
| Core notifications | Billing profile created, updated or deleted; payment method assigned; API key created, updated or deleted; new support ticket and reply to it; unsigned webhook payload or signature error. |
| Channel Manager | Unknown OTA service, manual refund pending, virtual credit card charge failed, reservation cancelled directly in apaleo. |
| Smart Locks | PIN could not be set, low battery, lock offline. |
| Automatic room assignment | Assignment failed or finished with a warning. |
| Guest registration | Transmission failed, registration number block running low. |

Each group's list names its notifications; every row describes below the name when it is sent. A module's group
appears once the module is active.

## The bell

The bell at the top right shows the unread notifications with a red number.

1. Click the bell. The list "Notifications" opens on the right, newest first.
2. Click a notification: LeoFlex opens the page it concerns, if there is one.

![The open list "Notifications" with "1 unread": "New booking from Booking.com" (33 minutes ago, highlighted) and "Invoice for November 2026 created" (1 day ago); at the bottom "Clear all" and "Open settings".](bilder/notifications-inbox.png)

| Element | Purpose |
| --- | --- |
| Highlighted row | An unread notification. Five seconds after the list opens, all count as read. |
| Bin at the end of a row | "Delete notification": removes that one notification. It appears when hovering over the row. |
| Clear all | Empties the list. |
| Open settings | Opens the "Notifications" page. |

Notifications appear in the language set under "Choose language" in the user menu.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "The notification setting could not be saved." | The change did not arrive. | Click the switch again. |
| "The notification settings could not be loaded." | The page could not be retrieved. | Click "Retry" or reload the page. |
| "No notification settings match the current filter." | The search matches nothing. | Clear the search field. |

## What this function does not do

- Set notifications for other users: each user sets their own.
- Notify guests: messages to guests go through the Messaging module.

## Related pages

- [The dashboard interface](../getting-started/interface.md) – bell and user menu in the top bar
