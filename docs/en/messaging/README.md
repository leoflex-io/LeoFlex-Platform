---
title: Messaging
summary: Overview of the Messaging module – one inbox for e-mail, WhatsApp and the portals of all hotels of the account, optionally with the AI concierge.
description: "Messaging in LeoFlex: one inbox for e-mail, Microsoft 365, WhatsApp and portal messages of all hotels; the Basic and AI Concierge plans with the AI concierge."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Messaging

Messaging collects guest messages from all channels in one inbox: e-mail (Microsoft 365 or IMAP), WhatsApp and the
portal messages the Channel Manager delivers. The module applies to the whole account; every conversation can be
assigned to a hotel. With the "AI Concierge" plan an AI assistant answers enquiries itself or writes drafts that a
staff member approves.

## Channels

| | Channel | Connection | Page |
| --- | --- | --- | --- |
| <img class="guide-logo" src="../../assets/logos/ms365.svg" alt="Microsoft 365"> | Microsoft 365 | Sign-in with the Microsoft account, no app of your own | [Microsoft 365](microsoft-365.md) |
| <img class="guide-logo" src="../../assets/logos/imap.svg" alt="IMAP"> | E-mail via IMAP/SMTP | E-mail address and password | [Connect e-mail](connect-email.md) |
| <img class="guide-logo" src="../../assets/logos/whatsapp.svg" alt="WhatsApp"> | WhatsApp Business | Your own Meta app with five keys | [WhatsApp](whatsapp.md) |
| <img class="guide-logo" src="../../assets/logos/booking.svg" alt="Booking.com"> | Portals (Booking.com, Airbnb …) | Through the hotel's Channel Manager | [Channel Manager](../channel-manager/) |

Google Workspace is in preparation and not yet available.

## Pages of this chapter

| Page | Content |
| --- | --- |
| [Inbox](inbox.md) | The list of conversations, archive, search, hotel tag, new e-mail. |
| [Conversation](conversation.md) | History, delivery and read status, reactions, message details, replying, attachments, translation. |
| [Reservations](reservations.md) | The bookings the AI concierge created in apaleo, with payment status. |
| [Signatures](signatures.md) | One signature per language, with placeholders and conditions. |
| [Settings](settings.md) | Connections, conversation window, usage, one-time codes. |
| [Connect e-mail](connect-email.md) | Connect an IMAP mailbox, server settings, test e-mail. |
| [Microsoft 365](microsoft-365.md) | Sign-in, admin consent, permissions, sender mailbox, shared mailboxes. |
| [WhatsApp](whatsapp.md) | Your own Meta app, every key and where to find it, webhook, blocked numbers. |
| [AI concierge](ai-concierge.md) | All settings of the AI assistant for the account and per hotel, services with booking period. |
| [In apaleo](apaleo-tab.md) | Show the inbox and the conversation directly in apaleo, access by role. |
| [Log](log.md) | The jobs of the AI concierge and the events they produce. |

## Where Messaging sits in the navigation

Messaging is a module of the **account**, not of a hotel. Its entries are in the "Account" context:

| Entry | Page |
| --- | --- |
| Messaging › Inbox | The inbox |
| Messaging › Bookings | The bookings of the AI concierge ("AI Concierge" plan only) |
| Logs › Messaging | Task queue and log |
| Settings › Messaging | Connections, signature, AI concierge, apaleo integration |

In the context of a hotel, "Settings" additionally holds "AI concierge": the AI settings for that hotel ("AI
Concierge" plan only).

Only users who are account administrators in apaleo see the pages of the module.

## Plans

| Plan | Includes |
| --- | --- |
| Basic | Inbox, all channels, signatures, translation, AI writing aid |
| AI Concierge | Everything in Basic, plus the AI concierge that answers, books and sends payment links, and the "Bookings" page |

To activate a module: [Activate and manage modules](../account/modules.md).

## Related pages

- [The interface](../getting-started/interface.md) – context, navigation and top bar
- [Channel Manager](../channel-manager/) – where the portal messages come from
