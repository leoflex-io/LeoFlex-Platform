---
title: Messaging settings
summary: The Messaging settings – connections with status and menu, conversation window, context of a connection, usage, one-time codes and the other tabs.
description: "Messaging settings: connections with status and menu, the conversation window, the context of a connection, usage per area and one-time codes."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Messaging settings

The settings are in the "Account" context under **Settings › Messaging**. They have four tabs:

| Tab | Content | Page |
| --- | --- | --- |
| "Connections" | Mailboxes and WhatsApp numbers, conversation window, usage | this page |
| "Signature" | The signature per language | [Signatures](signatures.md) |
| "AI concierge" | The AI assistant; only with the "AI Concierge" plan | [AI concierge](ai-concierge.md) |
| "apaleo integration" | Showing Messaging in apaleo | [In apaleo](apaleo-tab.md) |

## Prerequisites

- Messaging is booked; the user is an account administrator.
- For new connections at least one hotel is active.

## "Connections" tab

![The "Connections" tab. Frame 1 marks the tabs, frame 2 the "Add connection" button, frame 3 the "Conversation window" with "14 days", frame 4 the card of the Microsoft 365 connection rezeption.innsbruck@example.com, frame 5 the "Usage" bar. Next to it the cards "Reservierung Salzburg" (IMAP) and "WhatsApp Alpenblick", all "Active".](bilder/settings-connections.png)

| No. | Area | Purpose |
| --- | --- | --- |
| 1 | Tabs | The four areas of the settings. |
| 2 | "Add connection" | New connection; the tile with the plus does the same. |
| 3 | "Conversation window" | How far back mailboxes are read, see below. |
| 4 | Card of a connection | Status and details; the menu with three dots offers the actions. |
| 5 | "Usage" | How many connections are used and allowed. |

### Conversation window

| Values | Default | Effect |
| --- | --- | --- |
| 7, 14, 21, 30 or 45 days | 14 days | How far back LeoFlex reads the mailboxes. If a guest writes again later, a new case starts instead of the old conversation. WhatsApp conversations that stay silent that long move to the archive automatically. |

The choice applies at once; "Conversation window saved." confirms it. 14 days is typical: long enough for an enquiry
before arrival, short enough that a guest from last year does not end up in their old conversation. Older mails stay
reachable in the inbox with "Load older".

### The card of a connection

| Detail | Meaning |
| --- | --- |
| Title | For Microsoft 365 the address that sends; otherwise the "Label" of the connection. |
| Status | "Active": sends and receives. "Not verified": not tested yet, does not send. "Reconnect required": the sign-in has expired. |
| "Account" | Microsoft 365 only: the Microsoft account used to sign in. |
| "Mailbox" | Microsoft 365 only: "Personal mailbox" or "Shared mailbox". |
| "Address" | IMAP only: the sender address. |
| "Number" | WhatsApp only: the phone number. |
| "Context" | "Whole account" or the hotel the connection belongs to, see below. |
| "Verified" | When the last test succeeded; "Not verified yet" if never. |
| Note at the bottom | "Inactive – test the connection to activate it." or the last error message. |

### The menu of a connection

![The open menu of the Microsoft 365 connection with "Test connection", "Change context", "Sender mailbox", "Admin consent", "Re-authenticate" and "Disconnect".](bilder/connection-menu.png)

| Entry | Connection | Effect |
| --- | --- | --- |
| "Test connection" | all | E-mail: sends a test e-mail, see [Connect e-mail](connect-email.md#test-e-mail). WhatsApp: checks the connection with Meta. If the connection is fine afterwards, it counts as "Active". |
| "Edit settings" | IMAP, WhatsApp | Change servers, credentials or keys without setting up the connection again. Needs a one-time code. |
| "Change context" | all | "Whole account" or a hotel. Needs a one-time code. |
| "Sender mailbox" | Microsoft 365 | Choose a personal or shared mailbox, see [Microsoft 365](microsoft-365.md#setting-up-the-sender-mailbox). |
| "Admin consent" | Microsoft 365 | Obtain the consent of a Microsoft administrator for the whole organization, see [Microsoft 365](microsoft-365.md#admin-consent). |
| "Re-authenticate" | Microsoft 365 | Sign in to Microsoft again when the status shows "Reconnect required". Needs a one-time code. |
| "Disconnect" | all | Disconnects the connection and deletes its credentials, after a confirmation and with a one-time code. Messages from this channel no longer arrive. Within 7 days LeoFlex support restores the connection on request. |

### Context of a connection

The context decides who the messages of a connection belong to.

| Context | Effect |
| --- | --- |
| "Whole account" | Messages stay account-wide at first; a staff member assigns them to a hotel in the inbox. Typical for a shared number or a central reservations mailbox. |
| A hotel | Every message on this connection belongs to this hotel at once and is answered in its name – with its signature details and hotel knowledge. Typical for the front desk mailbox of one hotel. |

A change applies to messages arriving from now on; conversations already assigned keep their hotel.

### One-time code

Credentials, servers, sender and context of a connection only change with a one-time code, a new one for each
change. That way nobody with an open session can redirect a mailbox unnoticed.

1. Enter the change and confirm it. The "Confirm the connection change" dialog appears.
2. Click "Request code". LeoFlex sends a six-digit code to the e-mail address of the signed-in user; the dialog names
   it.
3. Enter the code under "One-time code" and click "Confirm change".

The code applies to this one change only and only briefly; the remaining time is shown in the dialog. "Request a new
code" sends a new one. If the change fails, your entries are kept; the next attempt needs a new code.

No code is needed for: a new connection, the signature, the conversation window and the "apaleo integration" tab. The AI
concierge settings have a lock of their own, see [AI concierge](ai-concierge.md#locking-the-settings).

### Usage

The bar at the bottom counts the connections per area: "E-mail (IMAP + Microsoft 365)" and "WhatsApp", for example
"2 of 4". Each area allows two connections per active hotel; test hotels from apaleo count too. When the limit is
reached no further connection can be added; disconnecting one or activating another hotel makes room. With no hotel
active it says "No hotel is active: connections are allowed per active hotel. Activate a hotel under Hotels first."

## Adding a connection

1. Click "Add connection".
2. Choose the connection type.

![The "Choose a connection type" dialog with "IMAP / SMTP – Any mailbox via IMAP + SMTP (TLS).", "Microsoft 365 – Microsoft 365 mailbox via OAuth." and "WhatsApp – WhatsApp Business Cloud API."](bilder/connection-types.png)

| Type | Continue on |
| --- | --- |
| "IMAP / SMTP" | [Connect e-mail](connect-email.md) |
| "Microsoft 365" | [Microsoft 365](microsoft-365.md) |
| "WhatsApp" | [WhatsApp](whatsapp.md) |

## Unsaved changes

Leaving the "AI concierge" tab with unsaved changes shows "Unsaved changes" with "Leave without saving" and "Save and
continue". The "Connections" and "Signature" tabs do not ask: connections save at once, the signature with "Save".

## Common errors

| Message | Cause | Solution |
| --- | --- | --- |
| "The connection test failed." | Server, credentials or keys are no longer correct. | "Edit settings" or "Re-authenticate", then test again. |
| "The e-mail connection limit is reached …" or "The WhatsApp connection limit is reached …" | Usage is full. | Disconnect a connection or activate a hotel. |
| "The code has expired. Request a new code." | The one-time code is too old. | "Request a new code". |
| "The context could not be saved." | The change was refused. | Try again with a new one-time code. |

## What this function does not do

- A connection always belongs to the whole account or to exactly one hotel, never to several hotels.
- The same address or number cannot be connected twice.

## Related pages

- [Connect e-mail](connect-email.md), [Microsoft 365](microsoft-365.md), [WhatsApp](whatsapp.md)
- [Inbox](inbox.md) – where the messages arrive
