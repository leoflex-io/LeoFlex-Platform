---
title: Sign in
summary: Sign in to the LeoFlex dashboard with the apaleo account, understand the messages of the sign-in page and sign out again.
description: "Sign in to the LeoFlex dashboard with the apaleo account: steps, session duration, messages and error codes of the sign-in page, signing out, pages in apaleo."
audience: users
area: frontend
language: en
updated: 2026-12-14
---

# Sign in

LeoFlex has no password of its own. You sign in with your apaleo user: LeoFlex forwards to apaleo, apaleo checks user
name and password and sends the browser back. The first time an account signs in, the [onboarding](onboarding.md)
follows.

## Requirements

- A user in apaleo. For the first sign-in of an account, an account administrator, see [Requirements](requirements.md).
- Cookies for `app.leoflex.io` and `api.leoflex.io` are allowed in the browser.

## Steps

1. Open `https://app.leoflex.io`. Without a sign-in, the page "Sign in to continue" appears.
2. Click "Connect with apaleo" (frame 1).

   ![The start page "Sign in to continue" with the LeoFlex and apaleo logos. Frame 1 marks the "Connect with apaleo" button, frame 2 the "No LeoFlex account yet?" button. Below: "Trouble signing in? support@leoflex.io".](bilder/sign-in-start.png)

3. Sign in on the apaleo page with user name and password. apaleo asks for the password every time, even when the
   browser is already signed in to apaleo. That way a shared computer never signs in the user who worked on it last.
4. Only at the first sign-in of the account: apaleo asks whether LeoFlex may access the account's data. Confirm the
   approval. Only an account administrator can answer this question.

Frame 2, "No LeoFlex account yet?", explains in a hint: the first sign-in with apaleo starts the onboarding
automatically.

## Result

| Situation | Where the sign-in leads |
| --- | --- |
| The account has completed the onboarding | The page that was open before the sign-in, otherwise the [dashboard](dashboard.md). |
| The account is new to LeoFlex | The [onboarding](onboarding.md). |
| The sign-in fails | The page "Sign-in failed" with an error code, see below. |

The sign-in lasts while you work in the dashboard. It ends after 8 hours without activity and 24 hours after the
sign-in at the latest. The next click then leads to apaleo; after signing in, the same page opens again.

## Common errors

If the sign-in fails, LeoFlex shows the page "Sign-in failed". The red box names the error code at the top
and the cause below it.

![The page "Sign-in failed" with the red box "E115" and the text that only an apaleo account admin can run the LeoFlex onboarding, below it the "Sign in with apaleo again" button.](bilder/sign-in-error.png)

| Code | Message | Cause | Remedy |
| --- | --- | --- | --- |
| `E115` | "No LeoFlex account exists for this apaleo account yet. Only an apaleo account admin can run the LeoFlex onboarding …" | The account is new to LeoFlex and the signed-in user is not an account administrator in apaleo. | Have an account administrator run the onboarding. After that every user can sign in. |
| `E107`, `account_suspended` | "This account is suspended. Please contact LeoFlex …" | LeoFlex has locked the account, or the account is suspended in apaleo. | Write to `support@leoflex.io`. Signing in again does not help. |
| `frontend_session_not_established` | "apaleo confirmed the sign-in, but your browser did not keep a LeoFlex session afterwards …" | The browser blocked the sign-in cookie, usually because of a cookie setting or an ad blocker. | Allow cookies for `app.leoflex.io` and `api.leoflex.io`, then click "Sign in with apaleo again". |
| `invalid_frontend_callback` | "The response from apaleo was incomplete or has expired. Please sign in again." | The return from apaleo arrived incomplete, for example after clicking "Back" in the browser. | Click "Sign in with apaleo again". |
| `E102` | "The sign-in took too long or was already used. Please sign in again." | More than 10 minutes passed between clicking "Connect with apaleo" and the return from apaleo, or the return was opened a second time. | Click "Sign in with apaleo again". |
| `E203` | "apaleo did not confirm the sign-in. Please sign in again." | apaleo rejected the sign-in or did not answer. | Click "Sign in with apaleo again". If that fails twice, send a [support request](../help/support-request.md). |
| `frontend_auth_failed` | "The sign-in could not be completed. Please sign in again." | Another error during the sign-in. | Click "Sign in with apaleo again". If that fails twice, send a [support request](../help/support-request.md). |
| `frontend_login_redirect_failed` | "The redirect to apaleo could not be started." | LeoFlex could not be reached when the button was clicked. | Check the internet connection, reload the page, try again. [status.leoflex.io](https://status.leoflex.io) shows the state of all services. |
| `frontend_bootstrap_failed` | "The connection to the API could not be established." | As above, already when opening the start page. | As above. |

"Sign in with apaleo again" starts the sign-in from the beginning. [Error codes](../help/error-codes.md) explains further
codes.

## Sign out

1. Click the person icon at the top right.
2. Click "Sign out from LeoFlex".

LeoFlex shows the start page with the message "Signed out successfully". The sign-in at apaleo itself stays; on a shared
computer, sign out of apaleo as well.

## In apaleo

Some modules show pages of their own inside apaleo, for example a tab in the reservation or an entry in the menu. There
LeoFlex signs in automatically with the apaleo sign-in; there is no separate sign-in. The module's chapter lists these
pages, for example [Messaging in apaleo](../messaging/apaleo-tab.md).

| Code | Message | Remedy |
| --- | --- | --- |
| `embedded_exchange_context_missing` | "The embedded view was opened without a valid apaleo context …" | Reload the page inside apaleo. It cannot be opened directly in the browser. |
| `embedded_exchange_failed` | "Your apaleo sign-in could not be confirmed for LeoFlex …" | Reload the page inside apaleo. If the problem persists, ask the account administrator. |
| – | "apaleo UI integration not activated" | The module's integration is not set up in apaleo. The module's chapter describes how to set it up. |

## What this function does not do

- Create users or change passwords: that happens in apaleo.
- Switch between apaleo accounts: if you look after several accounts, sign out and sign in again with the other user.

## Related pages

- [Requirements](requirements.md) – what has to be in place before the first sign-in
- [Onboarding](onboarding.md) – the first setup after the first sign-in
- [The interface](interface.md) – user menu and navigation
- [apaleo permissions](../account/apaleo-permissions.md) – connect the apaleo app of each booked plan
