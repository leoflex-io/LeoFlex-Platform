---
title: Inbox
summary: The Messaging inbox – all conversations from e-mail, WhatsApp and the portals, archive, search, hotel assignment, new e-mail and the mailbox explorer.
description: "The Messaging inbox: conversations from e-mail, WhatsApp and portals, archive, loading older e-mails, hotel assignment, new e-mail, mailbox explorer."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Inbox

The inbox shows all conversations of the account on the left, newest first, and the open conversation on the right.
It is in the "Account" context under **Messaging › Inbox**.

## Prerequisites

- The Messaging module is booked for the account.
- At least one connection is set up, see [Settings](settings.md). Without a connection the list stays empty: "No
  messages have been tracked yet."
- The user is an account administrator in apaleo.

## Layout

![The inbox with the open WhatsApp conversation with Sophie Martin. Frame 1 marks the tabs "Conversations", "Archive" and "Mailbox explorer", frame 2 the search field, frame 3 the row of Max Mustermann with the hotel "Alpenblick Innsbruck" and the number 1, frame 4 the conversation header, frame 5 the reply field.](bilder/inbox-overview.png)

| No. | Area | Purpose |
| --- | --- | --- |
| 1 | Tabs | "Conversations" shows the open conversations, "Archive" the archived ones, "Mailbox explorer" the folders of the connected mailboxes. |
| 2 | Search | "Search conversations" filters by name, subject and message text; matches are highlighted. |
| 3 | Conversation row | Channel, name, second line, preview, time, hotel and number of unread messages. |
| 4 | Conversation header | Name, channel and sender, info icon, hotel, actions. See [Conversation](conversation.md). |
| 5 | Reply field | Text, attachments, translation, AI writing aid, send. See [Conversation](conversation.md#replying). |

## The conversation row

| Part | Meaning |
| --- | --- |
| Icon on the left | The channel: WhatsApp, Microsoft 365, IMAP or the portal (for example "B." for Booking.com). A small robot sign on the icon means the AI concierge is currently answering this conversation ("AI Concierge" plan only). |
| Name | The guest; for e-mail, the sender. |
| Second line | For WhatsApp and portals the channel, for e-mail the label of the connection the mail came through. |
| Third line | The beginning of the last message. |
| Time | Date and time of the last message. |
| Hotel | The hotel the conversation is assigned to. If it is missing, the conversation belongs to the whole account. |
| Number | Unread messages, from 100 on shown as "99+". A row with unread messages has a colored border on the left. |

To open a conversation, click its row. Opening it marks it as read.

## Archive

"Archive conversation" in the header of a conversation moves it to the "Archive" tab.

| Channel | What archiving does | Bringing it back |
| --- | --- | --- |
| WhatsApp | The conversation is closed. | If the guest writes again within the "Conversation window", it is open again. After that a new conversation starts. |
| Portal | The conversation is closed. | – |
| E-mail | After the question "Archive conversation?" the mails move to the archive folder of the mailbox. | "Reactivate conversation" in the archive |

In the archive an e-mail conversation also offers "Move to trash", a WhatsApp conversation "Delete conversation".
Archived conversations are read-only; the reply field is missing.

"Delete conversation" removes a WhatsApp conversation with all messages and media from LeoFlex. Within 7 days
LeoFlex support can restore it on request; after that it is deleted for good. The guest keeps it in WhatsApp.

WhatsApp conversations that stay silent for longer than the "Conversation window" move to the archive by
themselves, see [Settings](settings.md#conversation-window).

## Loading older e-mails

LeoFlex reads e-mails directly from the mailbox each time, not from a copy. At first it reads the period of the
"Conversation window". At the end of the list there is then "Load older" with the date up to which it has read; a
click, or scrolling to the end, reads the next four weeks. When the start of the mailbox is reached, it says "Start
of the mailbox reached".

## Assigning a conversation to a hotel

A conversation through a connection of the whole account belongs to no hotel at first. The assignment decides which
hotel details fill the [signature](signatures.md) and which hotel knowledge the AI concierge uses.

1. Open the conversation.
2. Click the hotel button in the header. Without an assignment it is called "Assign hotel".
3. Choose the hotel, or "Account-wide (no hotel)" to remove the assignment.

Portal conversations always belong to the hotel of their Channel Manager; their hotel is only shown, not selectable.
A message that arrives through a connection that belongs to a hotel is assigned to that hotel at once.

Replying to an unassigned e-mail or WhatsApp conversation first shows the question "Assign this conversation to a
hotel?":

| Button | Effect |
| --- | --- |
| "Assign & send" | Assigns the conversation to the chosen hotel and sends. |
| "Send without assigning" | Sends account-wide. |
| "Don’t show again" | The question no longer appears in this browser. |

## Writing a new e-mail

1. Click "New e-mail" at the bottom of the list. The button appears as soon as an e-mail connection is active.
2. Under "From", choose the mailbox. Mailboxes that are not active are greyed out with their status.
3. Fill in "Recipients" and "Subject", and "CC recipients" if needed; "BCC" shows "BCC recipients".
4. Write the text. The signature is already below it.
5. Under "Attachments", drag in or choose files: at most 5 files, each at most 3 MB.
6. Click "Send".

![The "New e-mail" dialog with the "From" field (rezeption.innsbruck@example.com), the fields "Recipients", "CC recipients" with the "BCC" button and "Subject", the text editor with the prefilled signature of Lena Moser for Alpenblick Innsbruck, and the "Attachments" area.](bilder/compose-email.png)

The mail then appears as a new conversation in the inbox.

## Mailbox explorer

The "Mailbox explorer" tab shows the connected mailboxes like an e-mail program: the folders on the left ("Inbox",
"Drafts", "Sent", "Archive", "Junk", "Deleted" and your own folders), next to them the messages of the folder, on
the right the open message. There, messages can be moved, deleted, marked as read and flagged. The tab only appears
when an IMAP or Microsoft 365 mailbox is connected, and not in the view inside apaleo.

## Common errors

| Message | Cause | Solution |
| --- | --- | --- |
| "No messages have been tracked yet." | No connection, or no message yet. | Set up a connection, see [Settings](settings.md). |
| "No conversations matching “…” found." | The search term matches no conversation. | Shorten the search term; e-mails are searched in the whole mailbox, WhatsApp and portals in LeoFlex. |
| "The message could not be sent." | The channel refused the message. | Test the connection under [Settings](settings.md). |
| "The assignment failed." | The hotel assignment was not saved. | Try again; if the error remains, [send a support request](../help/support-request.md). |

## What this function does not do

- The inbox does not store e-mails. They stay in the mailbox; a mail deleted there is missing here as well.
- Portal messages cannot be deleted here; their history is kept by the portal.
- Conversations of other accounts never appear, not even with the same e-mail address.

## Related pages

- [Conversation](conversation.md) – reading, replying, status and details
- [Settings](settings.md) – connections and conversation window
- [In apaleo](apaleo-tab.md) – the inbox as an app in apaleo
