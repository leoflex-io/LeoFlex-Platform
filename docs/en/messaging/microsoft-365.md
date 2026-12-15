---
title: Connect Microsoft 365
summary: Connecting a Microsoft 365 mailbox to Messaging – sign-in through LeoFlex's Microsoft application, admin consent, requested permissions, personal or shared mailbox with "Send As" and "Full Access", signing in again.
description: "Connect Microsoft 365 to Messaging: sign-in through LeoFlex's own Microsoft application, admin consent, permissions, personal or shared mailbox."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Connect Microsoft 365

A mailbox in Microsoft 365 (Exchange Online) is connected by signing in to Microsoft. LeoFlex uses **its own
application registered with Microsoft** for this: the hotel registers no app of its own in Microsoft Entra and creates
no secret. You sign in, consent to the permissions and choose which mailbox LeoFlex sends from – your own or a shared
one.

## Prerequisites

- A Microsoft 365 account with a mailbox, or an account with access to a shared mailbox.
- The browser allows pop-up windows for LeoFlex; the sign-in opens a window of its own.
- If the organization does not allow user consent: a Microsoft administrator, see [Admin consent](#admin-consent).
- Usage allows another e-mail connection, see [Settings](settings.md#usage).

## Connecting a mailbox

1. In the "Account" context, open **Settings › Messaging**, tab "Connections".
2. Click "Add connection" and choose "Microsoft 365".
3. Choose the "Context": "Whole account" or the hotel the mailbox belongs to.
4. Click "Sign in with Microsoft". A Microsoft window opens.

   ![The "Connect Microsoft 365" dialog with the hint "Choose who the mailbox belongs to …", the "Context" field (Whole account) and the buttons "Back" and "Sign in with Microsoft".](bilder/connection-ms365.png)

5. In the Microsoft window, sign in with the account that owns the mailbox or may access it.
6. Microsoft shows the requested permissions ("Permissions requested"). Click "Accept".
7. The window closes. In LeoFlex "Set up the sender mailbox" opens; continue under
   [Setting up the sender mailbox](#setting-up-the-sender-mailbox).

Until the sender mailbox has been tested, the connection is "Not verified" and does not send.

## What the Microsoft dialog shows

The dialog names the signed-in account, the name of the application, its publisher and the permissions it requests.
An administrator also sees the check box "Consent on behalf of your organization".

![Example from the Microsoft documentation: the "Permissions requested" dialog of a sample application "Best Practices Demo" with the list of permissions, the check box "Consent on behalf of your organization" and the buttons "Cancel" and "Accept". For LeoFlex it shows LeoFlex's application and the permissions in the table below.](bilder/microsoft-consent-admin.png)

<small>Picture: Microsoft, from "[Consent experience for applications in Microsoft Entra ID](https://learn.microsoft.com/entra/identity-platform/application-consent-experience)", Microsoft Learn, license [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Unchanged.</small>

### Requested permissions

All permissions are **delegated**: LeoFlex acts only on behalf of the signed-in account and sees only what that
account may see itself. No permission applies to all mailboxes of the organization.

| Permission at Microsoft | What it means for the hotel |
| --- | --- |
| `openid`, `email`, `User.Read` | Sign in and read the name and e-mail address of the account, so LeoFlex knows whose mailbox is connected. |
| `offline_access` | Keep access without anyone signing in again every day. |
| `Mail.ReadWrite` | Read, mark as read, archive and move e-mails in your own mailbox. |
| `Mail.Send` | Send e-mails from your own mailbox. |
| `Mail.ReadWrite.Shared` | The same in shared mailboxes the account has access to. |
| `Mail.Send.Shared` | Send from shared mailboxes for which the account has "Send As" or "Send on Behalf". |

According to the Microsoft documentation none of these delegated permissions requires administrator consent as such
([Microsoft Graph permissions reference](https://learn.microsoft.com/graph/permissions-reference)). Whether a user
may consent themselves is decided by the organization.

## Admin consent

Many organizations do not allow their users to consent to applications themselves. Microsoft then shows "Need admin
approval" instead of the permissions, and the connection is not made.

![Example from the Microsoft documentation: the "Need admin approval" dialog for the sample application "Best Practices Demo" with the text that only an administrator can grant the permission, and the links "Have an admin account? Sign in with that account" and "Return to the application without granting consent".](bilder/microsoft-consent-approval.png)

<small>Picture: Microsoft, from "[Consent experience for applications in Microsoft Entra ID](https://learn.microsoft.com/entra/identity-platform/application-consent-experience)", Microsoft Learn, license [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Unchanged.</small>

**Who can consent:** an account with one of the Microsoft Entra roles "Privileged Role Administrator" or "Global
Administrator"; for delegated permissions also "Cloud Application Administrator" and "Application Administrator"
([Grant tenant-wide admin consent](https://learn.microsoft.com/entra/identity/enterprise-apps/grant-admin-consent)).
The consent then applies to the whole organization; no user is asked any more.

There are four ways:

| Way | Steps |
| --- | --- |
| The administrator connects | They follow [Connecting a mailbox](#connecting-a-mailbox), tick "Consent on behalf of your organization" in the Microsoft dialog and click "Accept". According to Microsoft only accounts from "Privileged Role Administrator" upwards see the check box. |
| Switch in the Microsoft dialog | In the "Need admin approval" dialog, click "Have an admin account? Sign in with that account" and sign in with the administrator account. |
| Button in LeoFlex | If a Microsoft 365 connection already exists, choose "Admin consent" in its card's menu. A Microsoft window opens the consent for the organization; the administrator signs in and consents. LeoFlex reports "Admin consent granted." |
| Microsoft Entra admin center | If LeoFlex's application is already present in the organization (after a user's first sign-in): **Entra ID › Enterprise apps › All applications**, choose LeoFlex's application, **Security › Permissions**, "Grant admin consent". Guide: [Grant tenant-wide admin consent](https://learn.microsoft.com/entra/identity/enterprise-apps/grant-admin-consent). |

If the organization has set up the workflow for consent requests, Microsoft shows the "Approval required" dialog
instead of "Need admin approval": the user writes a justification and sends the request to the reviewers of their
organization ([Admin consent workflow](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-admin-consent-workflow)).

## Setting up the sender mailbox

After the sign-in, "Set up the sender mailbox" decides which mailbox LeoFlex sends from and reads. A test e-mail
proves that the account may send there, and activates the connection.

1. Under "Sender mailbox" choose:
   - "The connected account’s own mailbox": the mailbox of the account that signed in.
   - "A shared mailbox": a mailbox such as `rezeption.innsbruck@example.com` that several staff members share. Then
     enter the "Shared mailbox address".
2. Check the "Test e-mail recipient".
3. Click "Test & activate".

![The "Set up the sender mailbox" dialog with "Sender mailbox" (A shared mailbox), "Shared mailbox address" (rezeption.innsbruck@example.com) with the hint that "Send As" or "Send on Behalf" is required, "Test e-mail recipient" (lena.moser@example.com) and the buttons "Cancel" and "Test & activate".](bilder/mailbox-setup.png)

"Mailbox verified – the connection is active." confirms the setup. The card of the connection shows the sender
address as its title, below it "Account" (the signed-in account) and "Mailbox" ("Personal mailbox" or "Shared
mailbox").

If the signed-in account has no mailbox of its own, it says "The connected account has no personal mailbox. Please
enter a shared mailbox."

To change it later: "Sender mailbox" in the card's menu. For an active connection the change needs a
[one-time code](settings.md#one-time-code).

## Sharing a shared mailbox

For LeoFlex to read and send from a shared mailbox, the account that signs in to LeoFlex needs two permissions on
that mailbox:

| Permission at Microsoft | What LeoFlex needs it for |
| --- | --- |
| "Full Access" (in the Microsoft 365 admin center "Read and manage") | Read and manage the mails of the mailbox. |
| "Send As" or "Send on Behalf" | Send from the mailbox. With "Send As" the guest sees only the mailbox as the sender, with "Send on Behalf" "Lena Moser on behalf of Rezeption Innsbruck". |

An Exchange or Microsoft 365 administrator grants the permissions. Following Microsoft's guide
([Create a shared mailbox](https://learn.microsoft.com/microsoft-365/admin/email/create-a-shared-mailbox)):

1. In the [Exchange admin center](https://admin.exchange.microsoft.com), open **Recipients › Mailboxes**.
2. Choose the shared mailbox.
3. Under **Mailbox permissions**, choose "Manage mailbox delegation".
4. For "Read and manage (Full Access)" and for "Send as", choose "Add" and add the account that signs in to LeoFlex.
5. Save.

In the Microsoft 365 admin center it also works via **Teams & groups › Shared mailboxes**: choose the mailbox and add
the account to its members. According to Microsoft the permissions can take up to an hour to take effect.

## Signing in again

Microsoft can end a sign-in, for example after a password change, when the account was locked or an administrator
withdrew the consent. The card then shows the status "Reconnect required".

1. Choose "Re-authenticate" in the card's menu.
2. Request and enter the one-time code, see [One-time code](settings.md#one-time-code).
3. Sign in in the Microsoft window.
4. "Set up the sender mailbox" opens; confirm the mailbox and click "Test & activate".

The connection keeps its label, its context and its conversations.

## Common errors

| Message | Cause | Solution |
| --- | --- | --- |
| "The sign-in popup was blocked. Please allow popups and try again." | The browser blocked the Microsoft window. | Allow pop-ups for LeoFlex, then "Sign in with Microsoft" again. |
| "Need admin approval" in the Microsoft window | The organization does not allow user consent. | Obtain [admin consent](#admin-consent). |
| "Could not connect the Microsoft 365 mailbox." | The sign-in was cancelled or refused. | Try again; do not close the window early. |
| "You may not read or send from this mailbox. Grant “Send As” / “Full Access” in the Microsoft 365 admin center." | The account lacks permissions on the shared mailbox. | [Share the mailbox](#sharing-a-shared-mailbox), then "Test & activate" again. |
| "This shared mailbox does not exist. Please check the address." | Typo in the address, or not a mailbox of this organization. | Check the address. |
| "The Microsoft 365 sign-in has expired. Please reconnect the mailbox." | Microsoft ended the sign-in. | [Sign in again](#signing-in-again). |
| "Admin consent failed or was cancelled." | The account is not an administrator, or the window was closed. | Repeat with an account with one of the roles named above. |

## What this function does not do

- LeoFlex sets up no permissions in Microsoft 365 and creates no mailboxes.
- LeoFlex stores no password of the Microsoft account; the sign-in happens only in Microsoft's window.
- The consent cannot be withdrawn in LeoFlex; that is done in the Microsoft Entra admin center under the
  application's permissions.

## Related pages

- [Settings](settings.md) – card, menu, one-time code
- [Connect e-mail](connect-email.md) – mailboxes of other providers
- [Inbox](inbox.md) – where the mails appear
