---
title: Messaging in apaleo
summary: Showing Messaging in apaleo – the inbox as the "Messages" app in the apaleo account menu and the conversation as a tab on the reservation; activating, access by apaleo role, use inside apaleo.
description: "Messaging in apaleo: the inbox as the Messages app in the account menu, the conversation as a tab on the reservation, access by apaleo role."
audience: users
area: frontend
language: en
updated: 2026-12-14
---

# In apaleo

The front desk mostly works in apaleo. Messaging can be shown there in two places, so nobody has to switch to LeoFlex
to answer a guest:

| Integration | In apaleo | Content |
| --- | --- | --- |
| "Inbox in the apaleo account menu" | "Messages" app in the account menu | The whole inbox with the tabs "Conversations" and "Archive" |
| "Conversation as a tab on the reservation" | "Messages" tab on every reservation | The conversations of this booking |

Both apply to all hotels of the account, also to hotels added later.

## Prerequisites

- Messaging is booked for the account; the user is an account administrator in LeoFlex.

## Activating an integration

1. In the "Account" context, open **Settings › Messaging**, tab "apaleo integration".
2. Open the menu (three dots) on the card of the integration and choose "Activate".
3. In the "Access to …" dialog, choose the apaleo roles that see the integration and click "Save".

![The "apaleo integration" tab with two cards: "Inbox in the apaleo account menu" ("Active", "Access: All roles") and "Conversation as a tab on the reservation" ("Active", "Access: Front Desk, Front Desk Senior, Reservation Manager"), each with a menu of three dots.](bilder/apaleo-settings.png)

The card then shows "Active" and under "Access" which roles see the integration. A new integration appears in apaleo
after the page is reloaded.

| Menu entry | When | Effect |
| --- | --- | --- |
| "Activate" | Integration not active | Opens the "Access to …" dialog and registers the integration with apaleo. |
| "Edit access" | Integration active | Changes the roles. |
| "Deactivate" | Integration active | Removes the integration from apaleo. Messages and conversations stay in LeoFlex. |

## Access by role

![The "Access to Conversation as a tab on the reservation" dialog with the hint "Choose which apaleo roles see the integration. …", the switch in the "Role" header row (off) and the roles Account Admin, Property Admin, Reservation Manager (on), Front Desk (on), Front Desk Senior (on) and Revenue Manager, below them "Close" and "Save".](bilder/apaleo-access.png)

| Switch | Effect |
| --- | --- |
| Switch in the "Role" header row | On: all roles see the integration; the switches below are grey then. |
| Switch of a role | Only the roles switched on see the integration. |

The list shows the roles that exist in the apaleo account. Typical: the tab on the reservation for Front Desk, Front
Desk Senior and Reservation Manager, the whole inbox for everyone who answers guests.

## In apaleo: inbox

In apaleo, open the account menu and choose the "Messages" app.

![The "Messages" app in apaleo with the tabs "Conversations" and "Archive", the search field "Search conversations", the list of conversations (Sophie Martin, Max Mustermann, Jan Novák, James Miller, Giulia Rossi, Erika Musterfrau) with channel, hotel and number of unread messages, and "New e-mail" at the bottom. On the right "Select a conversation on the left to view its messages."](bilder/apaleo-account-menu.png)

The app is the LeoFlex [inbox](inbox.md) without the "Mailbox explorer" tab. Replying, archiving, linking a booking and
new e-mail work as there, see [Conversation](conversation.md).

## In apaleo: tab on the reservation

In apaleo, open a reservation and choose the "Messages" tab.

![The tab on the reservation of Sophie Martin: at the top left the arrow that expands the list, next to it "Sophie Martin" with "WhatsApp (WhatsApp Alpenblick) · +43 660 000 00 10", on the right the hotel "Alpenblick Innsbruck" and "Archive conversation". Below that the history with the guest's question and two replies from Lena Moser, and at the bottom the reply field with "Switch the AI on", "Add attachments" and "Send reply".](bilder/apaleo-reservation-tab.png)

The tab shows only the conversations of the booking the reservation belongs to: the guest's and the e-mail
conversations a staff member linked to the booking. The newest opens at once. The arrow at the top left expands the
list of all conversations of this booking.

If the guest never wrote, it says "No conversation" with "The guest has not written about this reservation yet." That
is the normal case, not an error.

## Common errors

| Message | Cause | Solution |
| --- | --- | --- |
| "The integration could not be activated." | apaleo refused the registration. | Try again later; if it remains, check under "Account" › ["apaleo permissions"](../account/apaleo-permissions.md) whether the plan's app is connected. |
| "The apaleo session does not match the signed-in LeoFlex account. Please reload inside apaleo." | apaleo and LeoFlex belong to different accounts, or the session has expired. | Reload the page in apaleo. |
| "The messages could not be loaded." | LeoFlex was briefly unreachable. | Reload the page in apaleo. |
| "This call did not include a reservation." | apaleo opened the integration without a reservation. | Open the reservation in apaleo again. |
| The app or the tab is missing in apaleo | The integration is not active, the user's role is not allowed, or apaleo has not been reloaded since. | Check card and access, reload apaleo. |

## What this function does not do

- The integration shows no Messaging settings; they stay in LeoFlex.
- An integration cannot be limited to individual hotels.

## Related pages

- [Inbox](inbox.md)
- [Conversation](conversation.md)
- [Settings](settings.md)
