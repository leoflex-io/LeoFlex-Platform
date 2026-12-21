---
title: The dashboard interface
summary: Where things are in the LeoFlex dashboard – context selector, navigation, top bar with help, notifications and the user menu.
description: "The LeoFlex dashboard interface: the account or hotel context, the navigation of each context, the top bar with help menu, notifications and user menu."
audience: users
area: frontend
language: en
updated: 2026-12-21
---

# The dashboard interface

The dashboard shows the navigation on the left and the open page on the right. Which pages the navigation offers
depends on the selected **context**: the whole account or a single hotel.

![The "Modules" page in the "Account" context. Frame 1 marks the "Context" field, frame 2 the navigation, frame 3 the path "Alpenblick Hotels GmbH / Modules", frame 4 the icons of the top bar, frame 5 the page title "Modules", frame 6 the "New module" button.](bilder/interface-overview.png)

| No. | Area | Purpose |
| --- | --- | --- |
| 1 | Context | Switches between the account and a hotel. |
| 2 | Navigation | The pages of the selected context. An entry with an arrow expands its sub-pages. |
| 3 | Path | Shows the context and the open page. |
| 4 | Top bar | Help, release notes, notifications and the user menu. |
| 5 | Page title | The name of the open page. |
| 6 | Page actions | The buttons of the page, here "New module". |

## Account and hotel

LeoFlex keeps what applies to the whole company apart from what concerns a single property.

| Context | What is managed there |
| --- | --- |
| Account | Hotels, the modules of all properties, Messaging (shared by all properties), billing, contract, permissions, API access, support |
| Hotel | The property's dashboard and the modules booked for this property: Channel Manager, Smart Locks, guest registrations, room assignment |

### Switch the context

1. Click the "Context" field at the top of the navigation.
2. Click the hotel. The "Account" entry leads back to the account.

![The open context selector with the "Account" entry and below it, under "Live", the hotels "Alpenblick Innsbruck" (ALPB-INN, frame 1) and "Alpenblick Salzburg" (ALPB-SZG).](bilder/context-switch.png)

With many hotels, the search field above the list filters by name or code. The hotels are grouped by their status
in apaleo: "Live" for properties in operation, "Test" for test properties.

## The navigation of the account

What a user sees depends on their role in apaleo. Entries marked "admin only" are shown only to users who are account
administrators in apaleo.

| Entry | Content | Shown to |
| --- | --- | --- |
| Dashboard | Overview with the widgets of the active modules | everyone |
| Hotels | The account's hotels from apaleo | everyone |
| Modules | All booked modules, plans and monthly amounts; activate new modules | admin only, once a module is booked |
| Webhook Queue | Incoming events from apaleo and their processing | admin only, once webhooks are set up |
| Messaging | Inbox and reservations of the Messaging module | admin only, once Messaging is booked |
| Account | "apaleo permissions", "Notifications", "Contract", "Privacy & Tracking", "Support approvals" | "Notifications" everyone, the rest admin only |
| Billing | "Billing profiles" and "Billing" (invoices) | admin only |
| API access | Access for your own programs to the LeoFlex API | admin only |
| Logs | The logs of the account modules, for example Messaging | once such a module is booked |
| Settings | The settings of the account modules, for example Messaging | once such a module is booked |
| Support | The account's support requests, including other users', with replies and history | everyone |

## The navigation of a hotel

![The navigation in the "Alpenblick Innsbruck" context with the entries Dashboard, Modules, Guest registrations, Smart Locks, Channel Manager, Logs and Settings.](bilder/hotel-navigation.png)

The navigation of a hotel always shows "Dashboard" and "Modules". Every module booked for the property adds its
entries: its pages under its own name, its log under "Logs", its settings under "Settings". A hotel without booked
modules shows only the two fixed entries.

## The top bar

The icons at the top right are on every page.

| Icon | Name | Purpose |
| --- | --- | --- |
| Question mark | Support | Opens the help menu. |
| Gift | Release Notes | What is new in LeoFlex. |
| Bell | Notifications | The latest notifications; the red number counts the unread ones. |
| Person | User menu | Account, user, language, sign out. |

### Help menu

![The open help menu on the "Modules" page with the entries "Help for this page", "User guide", "API documentation" and "Request support".](bilder/help-menu.png)

| Entry | Purpose |
| --- | --- |
| Help for this page | Opens the place in this guide that describes the open page, in a new window. Missing on pages the guide does not describe. |
| User guide | Opens this guide in a new window, in the language of the dashboard. |
| API documentation | The technical description of the LeoFlex API for developers. |
| Request support | Sends a request to LeoFlex support, optionally with a screenshot. See [Send a support request](../help/support-request.md). |

In dialogs and tabs, questions with an arrow icon, such as "How do I map rooms and rates?", lead straight to the
matching place in this guide.

### User menu

![The open user menu: account "Alpenblick Hotels GmbH" (ALPB), user "Lena Moser" with e-mail address and role "Account Admin", the browser time, below it "System status", "Choose language" and "Sign out from LeoFlex".](bilder/user-menu.png)

| Area | Purpose |
| --- | --- |
| Account | Name and code of the apaleo account. |
| User | Name, e-mail address and role of the signed-in user. |
| Browser time | Date, time and time zone the computer reports. |
| System status | Opens the status page [status.leoflex.io](https://status.leoflex.io) with the state of all LeoFlex services. |
| Choose language | Switches the dashboard between German and English. The choice is stored with the user and also applies to notifications. |
| Sign out from LeoFlex | Ends the dashboard session. The sign-in at apaleo itself stays. |

## Hide the menu

"Hide menu" at the bottom of the navigation shrinks it to its icons, which gives the page more room. "Show menu" in
the same place restores the full width. On a narrow screen the icon with three lines at the top left opens the
navigation.

## What this page does not cover

- The individual pages of the navigation: each has its own chapter, see the [contents](../).
- The roles themselves: they are assigned in apaleo, not in LeoFlex.

## Related pages

- [Sign in](sign-in.md) – into the dashboard with the apaleo account
- [Send a support request](../help/support-request.md) – ask for help, with a screenshot
