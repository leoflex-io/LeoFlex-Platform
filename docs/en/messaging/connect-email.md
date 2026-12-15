---
title: Connect e-mail
summary: Connecting an e-mail mailbox to Messaging via IMAP and SMTP, activating it with the test e-mail and editing it later.
description: "Connect an e-mail mailbox to Messaging: IMAP and SMTP with TLS, server settings LeoFlex usually finds itself, the test e-mail, editing and common errors."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Connect e-mail

Any mailbox that offers IMAP and SMTP with TLS can be connected: the mailbox at your web host or at an e-mail
provider. An e-mail address and a password are usually enough; LeoFlex finds the servers itself.
A Microsoft 365 mailbox is connected differently, see [Microsoft 365](microsoft-365.md).

| | Mailbox | Way |
| --- | --- | --- |
| <img class="guide-logo" src="../../assets/logos/imap.svg" alt="IMAP"> | Web host, e-mail provider, your own mail server | "IMAP / SMTP" with address and password |
| <img class="guide-logo" src="../../assets/logos/google.svg" alt="Google"> | Google Workspace | in preparation, not yet available |
| <img class="guide-logo" src="../../assets/logos/ms365.svg" alt="Microsoft 365"> | Microsoft 365, Exchange Online | Its own way: [Microsoft 365](microsoft-365.md) |

## Prerequisites

- The mailbox allows access via IMAP and SMTP with TLS: IMAP on port 993 (TLS) or 143 (STARTTLS), SMTP on port 465
  (TLS) or 587 (STARTTLS).
- Usage allows another e-mail connection, see [Settings](settings.md#usage).
- The user is an account administrator.

## Connecting a mailbox

1. In the "Account" context, open **Settings › Messaging**, tab "Connections".
2. Click "Add connection" and choose "IMAP / SMTP".
3. Under "General", enter a "Label", for example "Info Innsbruck", and choose the "Context" (frame 1).
4. Under "Mailbox", enter "E-mail address" and "Password" (frame 2).
5. Click "Connect". LeoFlex finds the servers, signs in with them and shows "Server settings for … discovered."
6. The "Send test e-mail" dialog opens; continue under [Test e-mail](#test-e-mail).

![The "Connect an IMAP mailbox" dialog. Frame 1 marks the "General" section with "Label" (Info Innsbruck) and "Context" (Whole account), frame 2 the "Mailbox" section with "E-mail address" (info.innsbruck@example.com), "Password" and "Enter the server settings myself".](bilder/connection-imap.png)

If LeoFlex does not find the servers, the dialog opens the server fields itself and says why. You can also open the
fields beforehand with "Enter the server settings myself". If the server refuses the sign-in, LeoFlex does not create
the connection and reports the error.

![The dialog with the server settings open: section "Incoming mail (IMAP)" with "IMAP host", "IMAP port" (993) and "Username", section "Outgoing mail (SMTP)" with "SMTP host", "SMTP port" and the switch "Separate SMTP credentials (different from IMAP)", below that "Sender" with "Sender name (optional)" and the buttons "Back" and "Connect".](bilder/connection-imap-servers.png)

## Fields

| Field | Required | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| "Label" | yes | Text | – | A free name in the connections list and in the inbox, for example "Rezeption Salzburg". |
| "Context" | yes | "Whole account" or a hotel | Whole account | Who the mails belong to, see [Context of a connection](settings.md#context-of-a-connection). |
| "E-mail address" | yes | E-mail address | – | The address of the mailbox; also the sender address. |
| "Password" | yes | Text | – | The password of the mailbox. Stored encrypted and never shown again. |
| "IMAP host" | yes, when open | Host name | discovered | Server for incoming mail, for example `imap.example.com`. |
| "IMAP port" | yes | 993, 143 | 993 | 993 with TLS, 143 with STARTTLS. |
| "Username" | yes | Text | the e-mail address | The sign-in name; with most providers the e-mail address. |
| "SMTP host" | yes, when open | Host name | as the IMAP host | Server for sending, for example `smtp.example.com`. |
| "SMTP port" | yes | 465, 587 | 587 | 465 with TLS, 587 with STARTTLS. |
| "Separate SMTP credentials (different from IMAP)" | no | on/off | off | Only switch on if the provider requires a separate sign-in for sending. Then "SMTP username" and "SMTP password" are required. |
| "Sender name (optional)" | no | Text | – | Shown to the guest as the sender, for example "Alpenblick Innsbruck". Empty: only the address. |

LeoFlex does not accept unencrypted connections.

## Test e-mail

A new e-mail connection is "Not verified" until a test e-mail has arrived. Only then is it "Active" and receives and
sends.

1. In the "Send test e-mail" dialog, check the "Test e-mail recipient". It is prefilled with your own address.
2. Click "Send test e-mail".
3. Check in the recipient's mailbox that the mail arrived.

![The "Send test e-mail" dialog with the text on activation, the field "Test e-mail recipient" (lena.moser@example.com) and the buttons "Cancel" and "Send test e-mail".](bilder/test-mail.png)

The card of the connection then shows "Active" and the time under "Verified". If you cancel the dialog, run the test
later from the card's menu: "Test connection".

## Editing a connection

A new password or a move to another server needs no new connection; the conversations stay.

1. Open the menu (three dots) on the card of the connection and choose "Edit settings".
2. Change the details in the "Edit IMAP connection" dialog. An empty password field keeps the stored password.
3. Save and confirm the change with the one-time code, see [One-time code](settings.md#one-time-code).

LeoFlex checks the new details against the server before saving them.

## Common errors

| Message | Cause | Solution |
| --- | --- | --- |
| "The servers for this address could not be discovered. Please enter them below." | The provider does not publish its server settings. | Look up servers and ports at the provider and enter them. |
| "The IMAP/SMTP credentials could not be verified: …" | Server, port, username or password are wrong, or the provider requires an app password. | Check the details; if the provider requires an app password, use it. |
| Connection stays "Not verified" | The test e-mail was not sent or did not arrive. | "Test connection" in the card's menu; choose a mailbox you can open yourself. |
| "Please enter a valid e-mail address." | The test e-mail recipient is not a valid address. | Correct the address. |
| Card shows an error message | The server refused the sign-in later, for example after a password change. | "Edit settings" and enter the new password. |

## What this function does not do

- LeoFlex creates no mailbox and changes no settings at the provider.
- The mails are not copied into LeoFlex; they are read from the mailbox each time they are opened.
- POP3 and unencrypted connections are not supported.

## Related pages

- [Settings](settings.md) – card, menu, context, usage
- [Microsoft 365](microsoft-365.md) – mailboxes at Microsoft
- [Inbox](inbox.md) – where the mails appear
