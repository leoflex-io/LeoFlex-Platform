---
title: Conversation
summary: Reading and answering a conversation – history, ticks for delivery and read status, reactions, message details, conversation details, linking a booking, replying without the AI, attachments and translation.
description: "Conversations in Messaging: history, ticks for delivery and read status, reactions, linking a booking, replying without the AI, attachments, translation."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Conversation

On the right of the [inbox](inbox.md) is the open conversation: its header at the top, the history of all messages
below, the reply field at the bottom. All channels – e-mail, WhatsApp and portals – look the same; what a channel
cannot do, the conversation does not offer.

## The header

| Part | Meaning |
| --- | --- |
| Channel icon and name | Who is writing: the guest or the sender of the e-mail. |
| Line below | The channel with the label of the connection and the number or the subject. |
| Info icon (i) | Opens the [conversation details](#conversation-details). |
| Hotel button | The assigned hotel; to change it see [Inbox](inbox.md#assigning-a-conversation-to-a-hotel). |
| "Archive conversation" | Closes the conversation, see [Archive](inbox.md#archive). |
| "Open booking" | Opens the linked booking in apaleo. Appears as soon as a booking is linked. |

In a narrow window the actions are round icons, on a phone they are in a menu with three dots.

## The history

The history shows each message in its own bubble, the oldest at the top. Above each day there is a divider:
"Today", "Yesterday" or the date.

![The history of the WhatsApp conversation with Sophie Martin. Frame 1 marks "AI Concierge" as the sender of a reply from yesterday, frame 2 the thumbs-up reaction below a message from the guest, frame 3 two blue ticks, frame 4 two grey ticks, frame 5 one grey tick.](bilder/conversation-history.png)

| Part of a bubble | Meaning |
| --- | --- |
| Position | The guest writes on the left, the hotel on the right. |
| Icon before the name | Person: the guest. Building: a staff member. Robot: the AI concierge. |
| Name | The guest, the staff member who sent it, or "AI Concierge" (frame 1). |
| Time | Date and time the message was sent. |
| "Translate" | Translates the message, see [Translating](#translating). |
| Ticks | Only on your own WhatsApp messages: how far the message got (frames 3 to 5). |
| Reaction | An emoji below the bubble (frame 2), see [Reactions](#reactions). |

A long message is shortened; "Show message" opens it in full in the "Full message" window. An e-mail is shown as text
in the bubble, without the quoted history below it; "Show as HTML" shows it as it was designed.

### Delivery and read status (ticks)

The ticks are at the bottom right of every message the hotel or the AI concierge sent via **WhatsApp**. They mean the
same as in the WhatsApp app: WhatsApp reports each stage back to LeoFlex. Hovering over the tick shows the stage as
text.

| Sign | Text | Meaning |
| --- | --- | --- |
| Clock | "Sending …" | LeoFlex is handing the message to WhatsApp. |
| One grey tick (frame 5) | "Sent" | WhatsApp has accepted the message. It has not reached the guest's phone yet, for example because it is switched off. |
| Two grey ticks (frame 4) | "Delivered" | The message has reached the guest's phone. The guest has not read it yet. |
| Two blue ticks (frame 3) | "Read" | The guest has opened the message. |
| Red exclamation mark | "Message could not be delivered." | The message did not arrive. The sign appears on every channel. |

If a guest has switched off read receipts in WhatsApp, it stays at two grey ticks even after reading. E-mail and
portals report no delivery; there is no tick there.

When exactly a message was delivered and read is shown in the [message details](#message-details).

### The message menu

Hovering over a bubble shows two icons next to it: the smiley for reactions and the down arrow for the message menu.
A right-click on the bubble (on a phone: a long press) opens both in the same place.

![The open message menu of a message from Sophie Martin with the entries "Reply", "Copy", "Show message details" and "Delete".](bilder/message-menu.png)

| Entry | Channel | Effect |
| --- | --- | --- |
| "Reply" | WhatsApp, portal | Places the message as a quote above the reply field. In WhatsApp the guest sees the quote above the reply. Not available while the AI concierge is running the conversation. |
| "Copy" | all, text messages only | Copies the text to the clipboard. |
| "Show message details" | WhatsApp | Opens the [message details](#message-details). |
| "Show header data" | E-mail | Shows the header lines of the e-mail (sender, recipients, route of the mail) in the "Message headers" window. |
| "Delete" | WhatsApp | Removes the message with all media from LeoFlex, after the question "Delete message?". The guest keeps it. Support can restore it within seven days. |

The cross next to a quote above the reply field ("Remove quote") removes it. Clicking a quote in the history jumps to
the quoted message.

### Reactions

You can react to a WhatsApp message with an emoji, as in the WhatsApp app.

1. Hover over the message.
2. Click the smiley next to the bubble.
3. Choose an emoji. "+" at the end of the row opens all emojis.

![The row of quick reactions above a message from Sophie Martin: thumbs up, heart, laughing face, astonished face, crying face, folded hands and "+".](bilder/message-reactions.png)

The reaction appears below the bubble at once and goes to the guest. Choosing the same emoji again withdraws the
reaction; another emoji replaces it. When the guest reacts, the reaction appears below the bubble in the same way. If
WhatsApp refuses the reaction, it disappears again with the message "The reaction could not be sent."

E-mail and portals have no reactions; the smiley is missing there.

### Message details

"Show message details" in the message menu of a WhatsApp message opens the "Message header data" window.

1. Hover over the message.
2. Click the down arrow.
3. Choose "Show message details".

![The "Message header data" window for a message from Lena Moser: WhatsApp, Nov 27, 2026, 9:52 AM, outgoing; under "Delivery" the rows "Sent" 9:52 AM, "Delivered" 9:52 AM and "Read" 9:54 AM, each with a green check mark; below that the note that WhatsApp provides no headers.](bilder/message-details.png)

| Part | Content |
| --- | --- |
| Header | Who wrote it, the channel, date and time, "outgoing" or "received". |
| "Delivery" for your own messages | "Sent", "Delivered" and "Read", each stage with the time WhatsApp reported it. A stage not yet reached has no check mark and no time. If the message did not arrive, only "Message could not be delivered." is shown. |
| "Delivery" for messages from the guest | "Received" with the time. |
| Note | "WhatsApp provides no headers — only the delivery states are visible." |

The conversation details open the same window for the last message: the info icon next to "Last message".

## Conversation details

The info icon (i) in the header opens the "Conversation details" on the right: everything known about the
conversation. The cross at the top right closes them; a click outside does not.

![The open conversation details of the conversation with Sophie Martin. Frame 1 marks the tabs "Overview", "Media" and "Log", frame 2 the "Contact" group with profile name, phone number, detected language "English · 94 %", time zone "Europe/Vienna (UTC+1) · 85 %" and booking "not linked"; an arrow points at the "Link booking" icon at the end of this row; frame 3 marks the "Conversation" group with property, last message, reply window "23 h 46 min left" and AI concierge "inactive".](bilder/conversation-details.png)

Frame 1 marks the tabs, frame 2 the "Contact" group, the arrow the "Link booking" icon, frame 3 the "Conversation"
group.

### Tabs

| Tab | Channel | Content |
| --- | --- | --- |
| "Overview" | all | The groups below. |
| "Media" | WhatsApp | All pictures, videos, voice messages, audio files and documents of the conversation, by month; with search and the filters "All", "Pictures", "Videos", "Audio", "Documents". |
| "Images" | Portal | The images of the conversation, by day, with "Download all". Portals only allow images as attachments. |
| "Attachments" | E-mail | The attachments of all mails of the conversation, with "Download all". |
| "Log" | WhatsApp, portal | What happened in the conversation, with the time. |

### Groups of the overview

| Group | Row | Meaning |
| --- | --- | --- |
| Contact (portal: Guest) | "Profile name", "Display name", "Name" | The name the guest uses in WhatsApp, in the e-mail or at the portal. |
| | "Phone number", "E-mail" | The number or address the guest writes from. The icon at the end copies it. |
| | "Detected language" | The language of the conversation with the certainty in percent. The guest's last messages count one vote each, a linked booking three. The AI concierge answers in this language, and the signature is chosen by it. |
| | "Time zone" | Where the guest lives, inferred from the dialling code of the number or the country of residence in the booking, with the certainty in percent. It only serves the greeting ("Good morning"). A warning sign means: too uncertain – the AI concierge then greets neutrally. |
| | "Booking" | The linked booking or "not linked", see [Linking a booking](#linking-a-booking). |
| Conversation | "Property" | The assigned hotel. |
| | "Topic", "Messages" | For e-mail: subject and number of mails. |
| | "Last message" | Time of the last message; the info icon opens its message details. |
| | "Reply window" | WhatsApp only: how long a free-form reply is still possible, for example "23 h 46 min left". WhatsApp allows a free-form reply only up to 24 hours after the guest's last message. After that it says "expired — template only". |
| | "AI concierge" | Green "active": the AI concierge answers. Red "inactive": a staff member answers. "AI Concierge" plan only. |
| | "Attachments" | For e-mail: number and size of the attachments. |
| Booking (portal only) | "Stay", "Room", "Status", "Property" | Stay of the linked booking; room and status only if it consists of one reservation. |
| Connection | "Sender number", "Mailbox", "Channel", "Type" | Which of your numbers, which mailbox or which portal the conversation runs through. |

The clock icon at the head of a group ("Show log") switches to the "Log" tab.

## Linking a booking

A conversation can be linked to a booking in apaleo. The whole **booking** is always linked, even if it consists of
several reservations. After that

- the booking appears in the conversation details, and "Open booking" in the header opens it in apaleo,
- it counts three times for the detected language and provides the country of residence for the time zone,
- the conversation appears in apaleo on every reservation of this booking, see [In apaleo](apaleo-tab.md).

Portal conversations are already linked to their booking as soon as the Channel Manager knows it.

### Steps

1. Click the info icon (i) in the conversation header.
2. Hover over the "Booking" row; the "Link booking" icon appears at its end. Click it.
3. The "Link booking" dialog searches at once with the guest's phone number or e-mail address. Matches where they
   agree are at the top.
4. If none fits, enter a booking or reservation number, the name of the main guest or a room number in "Search
   booking". The search starts from three characters, one and a half seconds after the last key press.
5. Click the booking.
6. Click "Link".

![The "Link booking" dialog. Frame 1 marks the "Search booking" field, frame 2 the "Search older stays as well" check box with its hint, frame 3 the selected booking DEMOSOPH of Sophie Martin, Nov 27, 2026 – Nov 30, 2026, 3 nights, Alpenblick Innsbruck, with the reservation DEMOSOPH-1, room 312, "Confirmed"; below it, greyed out, a finished booking with "Stay is over — cannot be linked"; frame 4 marks "Link".](bilder/link-booking.png)

The message "Booking linked." confirms the link.

| Field | Meaning |
| --- | --- |
| "Search booking" (frame 1) | Free text, from three characters. If the conversation is assigned to a hotel, only that hotel is searched, otherwise all hotels of the account. |
| "Search older stays as well" (frame 2) | Without the tick the search only finds stays arriving from two weeks before today. With the tick, earlier ones too. |
| Matches (frame 3) | One row per booking: booking number, main guest, stay, nights, hotel. Below it its reservations with number, stay, room and status. |
| Greyed-out matches | "Stay is over — cannot be linked": no reservation of the booking is confirmed or in house. |

### Removing the link

1. Click the info icon (i) in the header.
2. Hover over the "Booking" row and click "Remove link".

The message "Link to the booking removed." confirms it.

## Replying

The reply field is below the history. How it looks depends on the channel: e-mail with all formatting, links and
CC/BCC; WhatsApp with bold, italic, strikethrough, lists and code; portals with bold, italic and underline.

![The reply field of a WhatsApp conversation. Frame 1 marks the "AI writing aid" icon, frame 2 the "Translation options" icon, frame 3 the "Switch the AI on" button, frame 4 "Add attachments", frame 5 "Send reply"; at the bottom left the hint on the allowed attachments.](bilder/composer.png)

### Replying without the AI

1. Open the conversation.
2. If the AI concierge is running the conversation, the bar "The AI answers the guest enquiries" is shown instead of
   the reply field. Click "Switch off now"; the reply field appears.
3. Write the text.
4. Click "Send reply".

![The conversation with Jan Novák that the AI concierge is running: at the bottom the bar "The AI answers the guest enquiries"; frame 1 marks the "Switch off now" button.](bilder/ai-handover.png)

After "Switch off now" only a person answers in this conversation. "Switch the AI on" in the reply field (frame 3 in
the picture above) hands it back to the AI concierge. The bar and the button exist only with the "AI Concierge"
plan; without it the reply field is always there. When the AI concierge answers at all is set under
[AI concierge](ai-concierge.md#channels).

### AI reply suggestion

If a channel is set to "Prepare a draft", the AI concierge writes the reply but does not send it. The card "AI reply
suggestion" appears above the reply field.

| Part | Effect |
| --- | --- |
| "Reply" | The suggested text; freely editable. |
| "Note from the AI" | What the AI concierge wants to tell you before sending, for example a detail it could not verify. |
| "Send" | Sends the text as it stands now. |
| "Discard" | Deletes the suggestion; the guest receives nothing. |

### Signature in the reply

For e-mail the [signature](signatures.md) is already in the reply field, in the language of the conversation and
with the details of the assigned hotel. If the signature exists in several languages, the translation menu switches
it under "Signature language". In WhatsApp and portal replies of a staff member the inbox inserts no signature; the
"WhatsApp" and "Text (OTA)" variants are used by the AI concierge.

### Sending attachments

1. Click "Add attachments" and choose files, or drag files anywhere onto the page ("Drop files here" or "Drop images
   here").
2. The files appear as chips above the reply field; the cross removes one.
3. Click "Send reply".

| Channel | Limits |
| --- | --- |
| WhatsApp, portal | The hint at the bottom left names what the channel accepts: "Allowed attachments: file types · max. size · up to number of files". Portals only accept images. |
| E-mail | At most 5 files per e-mail, each at most 3 MB. |

A file outside the limits is refused with "Upload not possible: …".

### AI writing aid

The icon with the stars ("AI writing aid", frame 1) opens a dialog: describe "What should the reply say?", for example
"Decline politely: no earlier check-in is possible on the arrival day", then "Create suggestions". The AI suggests
three texts in the language of the conversation; "Use this" puts one into the reply field. "Take my current draft
into account" includes the text already written. Nothing is sent until "Send reply". The writing aid is available on
every plan.

## Translating

Translation is available when LeoFlex provides a translation service; otherwise the buttons are missing.

| What | Steps |
| --- | --- |
| Read a message from the guest | Click "Translate" below the bubble. The translation replaces the text; "Show original" restores it. |
| Translate your own reply | Click the "Translation options" icon (frame 2), choose "Translate text". Choose "Source language" and "Target language" ("Automatic" takes the guest's language), click "Translate" and then "Apply". |

## Messages with media

| Type | Display |
| --- | --- |
| Picture, album | Preview in the bubble; a click opens the picture large, with paging and download. |
| Video | Playable in the bubble. |
| Voice message, audio file | Playable; below it the transcript, if there is one. |
| Document | Card with name, size and preview; a click opens it. |
| Location | Map section with address. |
| Contact | Business card with "Save as vCard". |

Below a picture or document there may be a sentence with a robot sign: what the AI read in it. LeoFlex deletes media
older than 180 days automatically ("Deleted automatically after 180 days"); the transcript and the AI's sentence stay.
"Delete attachment" (trash can next to the attachment) deletes a single WhatsApp attachment, for example the photo of
an ID; within 7 days support restores it on request.

## Common errors

| Message | Cause | Solution |
| --- | --- | --- |
| "The guest has not replied for more than 24 hours. WhatsApp now only accepts an approved template — a free-form reply will no longer be delivered." | The WhatsApp reply window has expired. | Wait until the guest writes again, or reach the guest another way. |
| "The message could not be sent." | The channel refused or cannot be reached. | Test the connection under [Settings](settings.md). |
| "The booking could not be linked." | The booking is finished, or apaleo refused. | Choose a running booking; otherwise [send a support request](../help/support-request.md). |
| "The bookings could not be searched." | apaleo did not answer. | Try again later. |
| "The reaction could not be sent." | WhatsApp refused the reaction. | Try again. |

## What this function does not do

- LeoFlex sends no WhatsApp templates. After the reply window has expired you can only reply again once the guest
  writes.
- E-mail and portals report neither delivery nor reading; there are no ticks for them.
- A WhatsApp message deleted in LeoFlex does not disappear for the guest.
- An e-mail cannot be answered with a quote; "Reply" is missing in the menu of an e-mail.

## Related pages

- [Inbox](inbox.md) – list, archive, assigning a hotel
- [Signatures](signatures.md) – what is below a reply
- [AI concierge](ai-concierge.md) – when the AI answers
- [WhatsApp](whatsapp.md) – the connection to Meta
