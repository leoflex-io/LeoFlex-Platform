---
title: Connect WhatsApp
summary: Connecting a WhatsApp Business number to Messaging through your own Meta app – the five values and where they are at Meta, the permanent access token, what LeoFlex checks and sets up when connecting, blocked numbers, changes with a one-time code.
description: "Connect a WhatsApp Business number to Messaging: your own Meta app, five values, permanent access token, webhook, blocked numbers, replies after 24 hours."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Connect WhatsApp

<img class="guide-logo" src="../../assets/logos/whatsapp.svg" alt="WhatsApp">

LeoFlex sends and receives WhatsApp messages through Meta's WhatsApp Business Cloud API. For this every hotel needs
**its own Meta app** with its own WhatsApp Business number. Five values from this app are entered in LeoFlex; LeoFlex
sets up the webhook for incoming messages itself when connecting.

## Prerequisites

- A business portfolio at Meta (formerly "Business Manager") and access to [Meta for Developers](https://developers.facebook.com).
- A phone number for WhatsApp Business that has been added at Meta, confirmed and registered for the Cloud API. A
  number still running in the WhatsApp app on a phone cannot simply be used; Meta describes this in
  [Business phone numbers](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/registration).
- Usage allows another WhatsApp connection, see [Settings](settings.md#usage).
- The user is an account administrator.

## The five values and where to find them

| Field in LeoFlex | Where at Meta | Example |
| --- | --- | --- |
| "Phone number ID" | App Dashboard › "Use cases" › "Customize" › "Step 2. Production setup" › "Register your WhatsApp phone number", below the number, "Phone Number ID" | `106540352242922` |
| "WhatsApp Business Account (WABA) ID" | The same place, below the name of the WhatsApp account, "Messaging Account ID" | `102290129340398` |
| "Access token" | Business settings › "System users" › "Generate token", see [Creating the access token](#creating-the-access-token) | usually starts with `EAA` |
| "Meta app ID" | App Dashboard › "App settings" › "Basic", "App ID" | `1234567890123456` |
| "App secret" | The same page, "App secret" › "Show" | 32 characters |

The phone number ID is **not** the phone number itself but the number under which Meta keeps the phone number. The
examples are made up; the pictures show a demo account "Alpenblick Hotels GmbH" with these values. Meta shows its
pages in the language of the Meta account; the labels here are the English ones. The pictures show Meta as of
November 2026; Meta keeps rearranging its pages.

## Setting up the Meta app

The steps following Meta's guide
([Get started](https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started)):

1. Open [developers.facebook.com/apps](https://developers.facebook.com/apps) and click "Create App".
2. Enter a name and an e-mail address, choose the use case "Connect with customers through WhatsApp".
3. Choose the hotel's business portfolio and create the app.
4. In the app, open "Use cases" on the left and click "Customize" at the use case "Connect with customers through
   WhatsApp".
5. Open "Step 2. Production setup" (frame 1) and, under "Register your WhatsApp phone number", add and confirm your
   business number. The test number under "Step 1. Try it out" is only meant for trying things out.
6. Note the "Phone Number ID" below the business number (frame 2) and the "Messaging Account ID" below the name of the
   WhatsApp account (frame 3). The Messaging Account ID is the WABA ID.

!["Step 2. Production setup" in the App Dashboard, section "Register your WhatsApp phone number". Frame 1 marks the entry "Step 2. Production setup" in the list on the left, frame 2 the business number "+43 512 000000" with "Registered" and "Phone Number ID: 106540352242922", frame 3 the WhatsApp account "Alpenblick Hotels" with "Messaging Account ID: 102290129340398".](bilder/meta-phone-number.png)

7. On the left, open "App settings" › "Basic" (frame 1).
8. Note the "App ID" (frame 2). Meta only shows the "App secret" after "Show" (frame 3).

!["App settings" › "Basic" in the App Dashboard. Frame 1 marks "Basic" in the list on the left, frame 2 the "App ID" field with 1234567890123456, frame 3 the "App secret" field with dots and the "Show" button.](bilder/meta-app-basic.png)

Use the app for LeoFlex only: Meta keeps one webhook address per app for WhatsApp, and LeoFlex sets it to itself when
connecting.

## Creating the access token

A token created under "Step 1. Try it out" with "Generate token" expires after 24 hours. LeoFlex needs a **permanent
token of a system user**. Following Meta's guide
([Access tokens](https://developers.facebook.com/documentation/business-messaging/whatsapp/access-tokens)):

1. Open [business.facebook.com/settings](https://business.facebook.com/settings) and, under "Users", choose
   "System users" (frame 1).
2. Click "Add" (frame 2). In the dialog, enter a name under "System user name", for example "LeoFlex", choose "Admin"
   as the "System user role" and click "Create system user".
3. Open the system user's menu (three dots) and choose "Assign assets". Under "Apps", tick the app, switch on
   "Manage app" under "Full access" and click "Assign assets". The app is then listed under "Apps" with "Full access"
   (frame 3).
4. Assign the hotel's WhatsApp account the same way, twice with "Assign assets":
   - under "WhatsApp accounts", tick the account and switch on "Messages"; Meta adds "Phone numbers (view only)"
     itself;
   - under "Messaging accounts" › "Linked accounts", tick the same account and switch on "Message templates (view
     and manage)".

   The account is then listed under "WhatsApp accounts" and under "Messaging accounts" (frame 4). An upcoming version
   of LeoFlex uses the right to message templates to create templates itself, so that it can ask for a reply once the
   reply window has closed. Setting the right now means nothing has to be changed later.
5. Click "Generate token" (frame 5). Under "Select app", choose the app, "Next", choose "Never" as the token
   expiration, "Next".
6. Under "Select permissions", tick `whatsapp_business_messaging` and `whatsapp_business_management`, plus
   `business_management`, as Meta recommends. If the app has the WhatsApp use case, both WhatsApp permissions are
   already ticked.
7. Click "Generate token" and copy the token. Meta shows it only this once.

![The business settings, page "System users" with the system user "LeoFlex" (Admin access). Frame 1 marks "System users" in the list on the left, frame 2 the "Add" button, frame 3 under "Apps" the app "Alpenblick LeoFlex" with "Full access", frame 4 under "WhatsApp accounts" the accounts "Test WhatsApp Business Account" and "Alpenblick Hotels" with "Partial access (Phone numbers (view only) and Messages)" and under "Messaging accounts" the account "Alpenblick Hotels" with "Partial access (Message templates (view only) and Message templates (view and manage))", frame 5 the "Generate token" button.](bilder/meta-system-user.png)

The dialogs for steps 2 to 7:

![The "Create system user" dialog. Frame 1 marks "System user name" with "LeoFlex", frame 2 "System user role" with "Admin", frame 3 the "Create system user" button.](bilder/meta-system-user-add.png)

Step 2: name (frame 1), role "Admin" (frame 2), then "Create system user" (frame 3).

![The "Manage assignments" dialog of the app "Alpenblick LeoFlex". Frame 1 marks "Full access" with the switched-on "Manage app" – "Can manage roles, change app settings, test the app and view analytics."](bilder/meta-assign-app.png)

Step 3: the right to the app, "Manage app" (frame 1). "Manage" next to the app lets you check and change it later.

![The "Manage assignments" dialog of the WhatsApp account "+43 512 000000". Under "Partial access", "Phone numbers (view only)" is switched on and greyed out, "Phone numbers (view and manage)" is off. Frame 1 marks the switched-on "Messages" – "Send and respond to messages as the WhatsApp account." Under "Full access", "Everything" is off.](bilder/meta-assign-whatsapp.png)

Step 4, first part: the right to the WhatsApp account, "Messages" (frame 1).

![The "Manage assignments" dialog of the messaging account "Alpenblick Hotels". Under "Partial access", "Message templates (view only)" is switched on and greyed out. Frame 1 marks the switched-on "Message templates (view and manage)" – "Create, edit and delete message templates." Under "Full access", "Everything" is off.](bilder/meta-assign-messaging.png)

Step 4, second part: the right to the messaging account, "Message templates (view and manage)" (frame 1).

![The "Generate token" dialog, step "Set expiration": "When should the token expire?". Frame 1 marks the chosen option "Never", frame 2 the "Next" button.](bilder/meta-token-expiry.png)

Step 5: expiration "Never" (frame 1), then "Next" (frame 2).

![The "Generate token" dialog, step "Assign permissions", list "Select permissions" with "3 options selected". Frame 1 marks the ticked whatsapp_business_management and whatsapp_business_messaging, frame 2 the ticked business_management, frame 3 the "Generate token" button.](bilder/meta-token-permissions.png)

Steps 6 and 7: both WhatsApp permissions (frame 1), `business_management` (frame 2), then "Generate token" (frame 3).

LeoFlex needs both WhatsApp permissions: `whatsapp_business_messaging` for sending, `whatsapp_business_management`
for checking the number and subscribing to incoming messages.

## Connecting in LeoFlex

1. In the "Account" context, open **Settings › Messaging**, tab "Connections".
2. Click "Add connection" and choose "WhatsApp".
3. Under "General", enter a "Label", for example "WhatsApp Alpenblick", and choose the "Context".
4. Under "WhatsApp Business", enter both IDs and the access token (frame 2).
5. Under "Meta app", enter the "Meta app ID" and the "App secret" (frame 3).
6. Click "Connect" (frame 5). The button only becomes active when all fields are filled in.

![The "Connect WhatsApp Business" dialog, upper part. Frame 1 marks the introduction "These values come from your Meta app …" with the link "Open the step-by-step guide", frame 2 the "WhatsApp Business" section with "Phone number ID", "WhatsApp Business Account (WABA) ID" and "Access token". Above it "Label" and "Context" (Whole account).](bilder/connection-whatsapp.png)

![The "Connect WhatsApp Business" dialog, lower part. Frame 3 marks "Meta app ID" and "App secret", frame 4 the notice "Webhook subscription required" with the link "Guide: WhatsApp Business Cloud API & webhooks", frame 5 the "Connect" button.](bilder/connection-whatsapp-app.png)

The links in frame 1 and in frame 4 lead to this page.

| Field | Required | Meaning |
| --- | --- | --- |
| "Label" | yes | A free name in the connections list and in the inbox. |
| "Context" | yes | "Whole account" or a hotel, see [Context of a connection](settings.md#context-of-a-connection). |
| "Phone number ID" | yes | The ID of the business number at Meta. A number belongs to exactly one connection in LeoFlex. |
| "WhatsApp Business Account (WABA) ID" | yes | The WhatsApp account the number belongs to. |
| "Access token" | yes | The permanent token of the system user. Stored encrypted and never shown again. |
| "Meta app ID" | yes | The app on which LeoFlex sets up the webhook. |
| "App secret" | yes | LeoFlex uses it to set up the webhook and to check that incoming messages really come from Meta. Stored encrypted and never shown again. |

## What happens when connecting

LeoFlex checks the details with Meta before it saves the connection:

1. Phone number ID and access token are checked against the number; LeoFlex reads the displayed number and the state
   of the number.
2. If the number is blocked at Meta, LeoFlex stops, see [Blocked number](#blocked-number).
3. LeoFlex enters its webhook address in the Meta app. Meta calls this address once to confirm it.
4. LeoFlex subscribes the WhatsApp account to incoming messages.

If everything succeeds, the connection is "Active" at once; there is no test message. The card shows the phone number
Meta reports under "Number". If a step fails, LeoFlex creates nothing and shows the reason.

Then send a message from your own phone to the business number: it appears in the [inbox](inbox.md) within a few
seconds.

## Webhook

Nothing needs to be entered by hand in the Meta app. When connecting and with every change to the connection, LeoFlex
itself enters the webhook address, the `messages` field and the subscription of the WhatsApp account. An address that
another program had stored in the app before is replaced.

## Blocked number

Meta keeps a state for every number saying whether it may send: available, limited or blocked
([Health status](https://developers.facebook.com/documentation/business-messaging/whatsapp/support/health-status)).
If the number, the WhatsApp account, the business or the app is blocked, LeoFlex does not activate the connection.
The message starts with "WhatsApp connection is blocked and was not activated." and names what Meta has blocked, with
Meta's code and suggested fix.

Solution: resolve the block in Meta's WhatsApp Manager, for example the payment method or the display name, then
"Connect" again. LeoFlex connects a limited number anyway.

## Editing a connection

A new access token, a new app secret or another number needs no new connection; the conversations stay.

1. Open the menu (three dots) on the card and choose "Edit settings".
2. Change the values in the "Edit WhatsApp connection" dialog. A stored token and app secret appear as dots; to change
   one, clear the field and enter the new value. An unchanged field keeps the stored value.
3. Click "Save" and confirm with the one-time code, see [One-time code](settings.md#one-time-code).

LeoFlex checks the new details with Meta and sets up webhook and subscription again before saving. If Meta refuses,
the existing connection stays unchanged.

"Test connection" in the menu repeats the check with the stored values. If it fails, the card shows "Reconnect
required" and "The WhatsApp credentials could not be verified with Meta. Check the access token and app secret.";
then enter a new token via "Edit settings".

## Replying after 24 hours

WhatsApp allows a free-form reply only up to 24 hours after the guest's last message. The remaining time is shown in
the conversation details under "Reply window", see [Conversation](conversation.md#groups-of-the-overview). After
that WhatsApp only accepts approved templates, which LeoFlex does not send.

## Common errors

The messages of the check with Meta appear in English in the "An error occurred" dialog.

| Message | Cause | Solution |
| --- | --- | --- |
| "The WhatsApp phone number id or access token is invalid." | The phone number ID is wrong, the token has expired or has no access to the number. | Check the phone number ID under "Step 2. Production setup"; create a permanent token with both WhatsApp permissions. |
| "WhatsApp connection is blocked and was not activated. …" | Meta has blocked the number, account, business or app. | See [Blocked number](#blocked-number). |
| "Meta refused to register the WhatsApp webhook …" | Meta did not accept the webhook address, or app ID and app secret do not match. | Check app ID and app secret; the WhatsApp product must be added to the app. If that does not help, ask LeoFlex support: the message names the address Meta checked. |
| "The WhatsApp business account could not be subscribed for incoming messages. …" | The WABA ID is wrong, or the token lacks `whatsapp_business_management`. | Check the WABA ID; create the token again with both WhatsApp permissions. |
| "This WhatsApp number is already connected in LeoFlex. …" | The number already belongs to another connection. | Disconnect the other connection or edit it. |
| "The WhatsApp connection limit is reached (…). …" | Usage is full. | Disconnect a connection or activate another hotel. |
| Guest messages do not arrive | The number is not registered for the Cloud API at Meta, or the webhook was changed in the Meta app. | Check the registration at Meta; "Edit settings" and saving sets up the webhook again. |

## What this function does not do

- LeoFlex creates no Meta app, no number and no token; there is no sign-in with Facebook.
- LeoFlex registers no number for the Cloud API and changes no display name.
- LeoFlex sends no WhatsApp templates and no marketing messages.
- A number belongs to exactly one connection; the same number in two accounts is not possible.

## Related pages

- [Settings](settings.md) – card, menu, context, usage, one-time code
- [Conversation](conversation.md) – ticks, reactions, media, reply window
- [AI concierge](ai-concierge.md) – automatic replies on WhatsApp
