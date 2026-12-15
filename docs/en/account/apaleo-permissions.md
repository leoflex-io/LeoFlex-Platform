---
title: apaleo permissions
summary: How the apaleo app of each booked plan is connected, what "Connected", "Not connected" and "No app yet" mean, what the red notice above every page says, what happens once all apps are connected and what to do when a connection fails.
description: "apaleo permissions: connect the apaleo app of each booked plan, understand its status “Connected” and fix the error messages when a connection fails."
audience: users
area: frontend
language: en
updated: 2026-12-14
---

# apaleo permissions

The "apaleo permissions" page shows, for each booked plan, its own apaleo app and whether apaleo has confirmed it.
Each app has exactly the rights its plan needs. A plan is activated only once its app is connected. An account
administrator connects an app.

## Requirements

- Account administrator in LeoFlex.
- For the confirmation in apaleo: account administrator in the apaleo account of this hotel.

## The page

1. In the navigation, expand "Account" and click "apaleo permissions".

![The section "Apps per plan" with three plans, above it the red notice with two open apps. Frame 1 marks "Connected" at Channel Manager · Basic, frame 2 "Not connected" at Messaging · AI Concierge, frame 3 "Connect" in the same row.](bilder/apaleo-permissions.png)

| Status | Meaning |
| --- | --- |
| Connected | The plan's app is confirmed in apaleo. Below it stands when ("Connected on …"). |
| Not connected | The app is ready but not confirmed in apaleo yet. Connect it as described under [Connect an app](#connect-an-app). |
| No app yet | LeoFlex offers no app of its own for this plan. Nothing to do. |

If no plan is booked yet, the page only shows "No plan is booked yet." Then nothing needs to be done.

## The red notice above every page

When the app of a booked plan is not connected yet, the red notice "Not all apaleo apps of your booked plans are
connected" stands above every page, with the number of open apps. It stays until all apps are connected. Plans with "No app yet" do not count.

![The red notice above the page: "Not all apaleo apps of your booked plans are connected (2 open). Please connect the missing apps." The button "Connect apps" is framed in red.](bilder/apaleo-apps-banner.png)

1. In the notice, click "Connect apps".
2. The page "apaleo permissions" opens. Connect each app with "Not connected" as described under
   [Connect an app](#connect-an-app).

On the page "apaleo permissions" itself the notice only names the number; apps are connected in the plans' rows. Only
account administrators see the notice. It does not appear in a support session, because support cannot confirm an app
in apaleo.

## Connect an app

1. Click "Connect" in the plan's row (frame 3).
2. apaleo opens the app's page. Sign in with the apaleo account of an account administrator if apaleo asks, choose
   this hotel's account and confirm the app. The request is valid for 10 minutes.
3. apaleo leads back to this page.

### Result

LeoFlex reports "apaleo app connected", and the plan reads "Connected". Plans that share an app are connected
together with it. When no app is open any more, the red notice disappears.

## When all apps are connected

Once the apps of all booked plans are connected, the modules reach apaleo only through their apps. LeoFlex moves what
still depends on the approval from the account's first sign-in (see [Sign in](../getting-started/sign-in.md#steps))
over to the apps. The modules keep running without interruption.

## Removing an app in apaleo

If an app is removed in apaleo, the module can no longer reach apaleo. LeoFlex therefore cancels the plans of this app
at once, as with a cancellation under [Activate and manage modules](modules.md), and sends the notification "Module
cancelled after disconnect in apaleo". To keep using the module, book it again and connect its app.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "apaleo app not connected" / "The request expired. …" | The app was not confirmed within 10 minutes. | Click "Connect" again and confirm the app right away. |
| "apaleo app not connected" / "The app was confirmed in another apaleo account than the one LeoFlex is connected to. …" | Another account was chosen in apaleo. LeoFlex kept nothing. | Choose this hotel's account in apaleo and click "Connect" again. |
| "apaleo app not connected" / "apaleo did not confirm the connection. …" | apaleo did not approve the app, for example because the confirmation was cancelled. | Click "Connect" again. If it stays that way, contact LeoFlex support. |
| apaleo refuses the confirmation | The apaleo account is not an account administrator. | Have an account administrator of apaleo grant the confirmation. |
| "The apaleo approval does not cover this booking yet, so nothing was activated. …" (in the module assistant) | The plan's app is not connected yet, or it does not reach a booked hotel. | Click "Next step" in the assistant and complete the confirmation in apaleo, choosing the hotel named in the note "apaleo approval required" or all hotels. |

## What this function does not do

- Select or deselect individual rights of an app: each app has the rights of its plan fixed.
- Assign user rights in apaleo: apaleo determines who is an account administrator in LeoFlex.

## Related pages

- [Activate and manage modules](modules.md) – "Next step" for missing rights
- [Sign in](../getting-started/sign-in.md) – the first connection with apaleo
