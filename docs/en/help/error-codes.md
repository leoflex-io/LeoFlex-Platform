---
title: Error codes
summary: The red error dialog with code, endpoint, session code, status and QR code, what support needs from it, and every error code a customer can see, with its meaning and remedy.
description: "LeoFlex error codes: the red error dialog with code, endpoint and session code, what support needs from it, and every code with its meaning and remedy."
audience: users
area: frontend
language: en
updated: 2026-12-14
---

# Error codes

When an action fails, LeoFlex shows an error code: a letter and three digits, for example `E203`. `E` stands for an
error, `W` for a warning. The code says what went wrong; the tables below say what to do.

## The red error dialog

Most errors are shown in the dialog "An error occurred". Some pages also show an error directly at the field or in a
message at the edge of the screen.

![The red dialog "An error occurred". Frame 1 marks the message "Zammad rejected the support request.", frame 2 the details code E203, endpoint, session code and status 502, frame 3 the QR code with the hint below it, frame 4 "Get support", frame 5 "OK".](bilder/error-dialog.png)

| No. | Detail | Meaning |
| --- | --- | --- |
| 1 | Message | What the server says about the cause. The message comes from the server and is currently in English. |
| 2 | Code | The error code, explained in the tables below. |
| 2 | Endpoint | The address the dashboard sent the request to, for example `https://api.leoflex.io/platform/v1/support?scope=account`. It tells support which function was affected. |
| 2 | Session code | The identifier of this one request, 32 characters. Support uses it to find the request in its logs. "Not set" means the server did not supply one, usually because it could not be reached. |
| 2 | Status | The server's technical response code, for example `404` (not found) or `502` (an external system did not answer). |
| 3 | QR code | Contains all details of the dialog with date and time. If you write to support another way, send a photo of the code along. |
| 4 | Get support | Opens a support request with all details and a picture of the dialog, see [Send a support request](support-request.md). |
| 5 | OK | Closes the dialog. The same error does not appear again for 10 seconds. |

If the server suggests reloading, "Reload" appears next to "OK". It reloads the page and shows the current state.

If the internet connection drops, the dialog is called "Connection interrupted" and reports: "The connection to the
server was interrupted. Please check your internet connection and try again." The code is then `request_failed`, the
session code "Not set".

Warnings (codes starting with `W`) do not open the dialog; they appear as a yellow message at the edge of the screen.

### What support needs

1. Click "Get support": it sends all details and a picture of the dialog along.
2. Add to the message what was done before the error: page, hotel, reservation or booking number.

If that is not possible, code, session code and the time are enough, by email to `support@leoflex.io`.

## General errors

These codes occur in all areas. The message in the dialog names the exact reason.

| Code | Meaning | Remedy |
| --- | --- | --- |
| `E101` | Not found: the entry no longer exists, for example because someone else deleted it. | Reload the page. |
| `E102` | An entry is invalid or missing. | Read the message, correct the entry and save again. |
| `E103` | The sign-in has expired. | The dashboard forwards to the sign-in; the same page opens afterwards. See [Sign in](../getting-started/sign-in.md). |
| `E104` | No permission: the action is reserved for the account administrator, or the user has no access to the hotel in apaleo. | Have the account administrator perform the action or grant the access in apaleo. |
| `E105` | Conflict: the entry has been changed meanwhile, or it already exists. | Reload the page and make the change again. |
| `E106` | The action is not possible in the current state, for example canceling a module that is already canceled. | Read the message; it names the condition. |
| `E108` | A setting is missing or does not fit together. | Check and complete the settings of the module concerned. |
| `E203` | An external system rejected the request or did not answer: apaleo, a portal through Channex, Stripe, Microsoft, Meta, a lock manufacturer or the ticket system. | Wait a few minutes, then try again. If it persists, check [status.leoflex.io](https://status.leoflex.io) and send a [support request](support-request.md). |
| `E205` | apaleo takes no further requests for now: too many changes to the same reservation in a short time, or too many requests of the account. | The message names the waiting time, in German. Try again after it. |
| `E501` | Unexpected error in the server. | Try again. If it occurs again, report it with "Get support". |
| `request_failed` | The dashboard did not reach the server. | Check the internet connection, reload the page. |

## Sign-in and account

[Sign in](../getting-started/sign-in.md) explains the codes of the sign-in page "Sign-in failed".

| Code | Meaning | Remedy |
| --- | --- | --- |
| `E107` | LeoFlex has locked the account. Sign-in, onboarding and activating modules are blocked; the modules have been taken out of apaleo. | Write to `support@leoflex.io`. Once the lock is lifted, LeoFlex sets the modules up in apaleo again. |
| `E114` | The onboarding session has expired: 30 minutes without input or older than 4 hours. | Click "Restart onboarding", see [Onboarding](../getting-started/onboarding.md). |
| `E115` | Only an apaleo account administrator can run the onboarding. | Have an account administrator sign in. |
| `E116` | The plan's apaleo app is not connected or does not reach every booked hotel; the module is activated only after that. | The account administrator connects the app in apaleo and chooses the booked hotels or all hotels; "Next step" in the activation dialog leads there. See [apaleo permissions](../account/apaleo-permissions.md). |

## Protected settings

Some settings, for example deleting a lock connection, are confirmed with a one-time code. LeoFlex sends it to the email
address of the signed-in user; it is valid for 5 minutes.

| Code | Meaning | Remedy |
| --- | --- | --- |
| `E110` | The setting is protected; the change needs a one-time code. | Request the code and enter it in the dialog. |
| `E111` | The code is wrong. The message names the remaining attempts; there are 5. | Type the code from the latest email exactly. |
| `E112` | Too many wrong codes, or a new code was requested too early. | Wait one minute, then request a new code. |
| `E113` | The code has expired. | Request a new code. |

## Billing and payment

| Code | Meaning | Remedy |
| --- | --- | --- |
| `E201` | No payment method stored: the chosen billing profile has no credit card. | Store a card under [Billing profiles](../account/billing-profiles.md). |
| `E202` | The payment failed. | Check or replace the card, see [Invoices](../account/invoices.md). |
| `W302` | An invoice is unpaid beyond the deadline; LeoFlex has paused the account's modules. | Pay the open invoice or renew the payment method, see [Invoices](../account/invoices.md). |

## Webhook Queue

These codes appear on single events under [Webhook Queue](../account/webhooks.md).

| Code | Meaning | Remedy |
| --- | --- | --- |
| `E301` | The event's signature does not match; LeoFlex never processes it. | Nothing to do if it stays a single case. If such events pile up, inform support. |
| `E303` | The event arrived without a signature; LeoFlex never processes it. | As for `E301`. |
| `E304` | The processing was interrupted. | Nothing to do: LeoFlex processes the event again. |

## Email

These codes appear when connecting and testing a mailbox, see [Connect e-mail](../messaging/connect-email.md).

| Code | Meaning | Remedy |
| --- | --- | --- |
| `E401` | The email could not be delivered. | Try again later; if it persists, inform support. |
| `E402` | No mailbox is set up for sending. | Connect a mailbox. |
| `E403` | The mail server cannot be reached. | Check server name and port. |
| `E404` | The encrypted connection to the mail server failed. | Check the encryption setting and the port; the mailbox provider names both. |
| `E405` | The mail server rejected user name or password. | Check the credentials; some providers require a separate app password. |
| `E406` | The mail server rejected the sender address. | Use an address the mailbox may send from. |
| `E407` | The mail server rejected the recipient address. | Check the recipient's address. |

## Smart Locks

| Code | Meaning | Remedy |
| --- | --- | --- |
| `E601` | The daily limit for opening and closing this lock has been reached. | Try again the next day. |
| `E604` | The connection to Nuki or Tedee has expired. | Reconnect, see [Set up Smart Locks](../smart-locks/setup.md). |
| `E605` | The lock manufacturer's service is temporarily unavailable. | Try again later. |
| `E606` | The lock or its service refused the PIN code. | The message names the reason; change the code, see [Codes](../smart-locks/codes.md). |

## Channel Manager

| Code | Meaning | Remedy |
| --- | --- | --- |
| `E701` | The connection to the portal no longer exists in Channex, or the hotel ID is already taken there. | Remove the connection and create it again, or use another hotel ID, see [Connect portals](../channel-manager/portals.md). |
| `W301` | The charge of a virtual credit card (VCC) was postponed; LeoFlex tries again at the time named. | Nothing to do. If it stays unsuccessful, see [Payments](../channel-manager/payments.md). |

## Messaging

| Code | Meaning | Remedy |
| --- | --- | --- |
| `E702` | Meta has blocked or restricted the WhatsApp connection. | The message names the reason; inform support. See [WhatsApp](../messaging/whatsapp.md). |
| `E703` | The guest has not written for more than 24 hours; WhatsApp then accepts only a template approved by Meta. | Reach the guest on another channel, for example by email, or wait until the guest writes again. |
| `E704` | The attachment was deleted after the retention period. | Ask the guest to send the file again. |

## Guest registration

| Code | Meaning | Remedy |
| --- | --- | --- |
| `E109` | The guest registration provider cannot be changed while registrations of the last 14 days are still open. | Complete the open registrations, then change. |
| `E118` | The reservation shares no night with the travel group and cannot join it. | Choose a fitting travel group or create a new one. |
| `E119` | Without this reservation the travel group would fall apart into separate stays. | Remove the reservations at the edge of the stay first. |
| `E120` | The reservation is canceled or a no-show and is not registered. | Nothing to do; LeoFlex sends nothing for it. |

## What this page does not cover

- The messages of the individual modules in detail: they are listed in the module's chapter under "Common errors".
- Error messages of apaleo, Stripe or Meta on their own pages.

## Related pages

- [Send a support request](support-request.md) – with all details of the error
- [Sign in](../getting-started/sign-in.md) – the codes of the sign-in page
- [Glossary](glossary.md) – session code, endpoint and other terms
