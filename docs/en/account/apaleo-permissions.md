---
title: apaleo permissions
summary: How the apaleo app of each booked plan and, for the AI Concierge, the apaleo MCP are connected, what "Connected", "Not connected" and "No app yet" mean, what the red notice above every page says, what happens once all apps are connected and what to do when a connection fails.
description: "apaleo permissions: connect the apaleo app of each booked plan, understand its status “Connected” and fix the error messages when a connection fails."
audience: users
area: frontend
language: en
updated: 2026-12-16
---

# apaleo permissions

The "apaleo permissions" page shows, for each booked plan, its own apaleo app and whether apaleo has confirmed it.
Each app has exactly the rights its plan needs. A plan is activated only once its app is connected. An account
administrator connects an app. If the AI Concierge is booked, the apaleo MCP is listed below as well; the AI Concierge
reaches apaleo live through it (see [The apaleo MCP](#the-apaleo-mcp-ai-concierge)).

## Requirements

- Account administrator in LeoFlex.
- For the confirmation in apaleo: account administrator in the apaleo account of this hotel.

## The page

1. In the navigation, expand "Account" and click "apaleo permissions".

![The section "Apps per plan" with three plans and the row "apaleo MCP – AI Concierge", above it the red notice with three open connections. Frame 1 marks "Connected" at Channel Manager · Basic, frame 2 "Not connected" at Messaging · AI Concierge, frame 3 "Connect" in the same row, frame 4 "Not connected" at the apaleo MCP.](bilder/apaleo-permissions.png)

| Status | Meaning |
| --- | --- |
| Connected | The plan's app is confirmed in apaleo. Below it stands when ("Connected on …"). |
| Not connected | The app is ready but not confirmed in apaleo yet. Connect it as described under [Connect an app](#connect-an-app). |
| No app yet | LeoFlex offers no app of its own for this plan. Nothing to do. |

If no plan is booked yet, the page only shows "No plan is booked yet." Then nothing needs to be done.

## The red notice above every page

When the app of a booked plan is not connected yet, the red notice "Not all apaleo apps of your booked plans are
connected" stands above every page, with the number of open apps. It stays until all apps are connected. Plans with "No app yet" do not count; an apaleo MCP that is not connected does.

![The red notice above the page: "Not all apaleo apps of your booked plans are connected (3 open). Please connect the missing apps." The button "Connect apps" is framed in red.](bilder/apaleo-apps-banner.png)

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

## The apaleo MCP (AI Concierge)

The AI Concierge reaches apaleo live through the apaleo MCP: availability, prices, reservations, extra services and
payment links. The apaleo MCP does not accept the plan's app; it needs a sign-in of its own. While the AI Concierge is
booked, it therefore has a row of its own, "apaleo MCP – AI Concierge", below the plans (frame 4), with the same
statuses as an app.

### Together with the AI Concierge's app

1. Click "Connect" in the row "Messaging · AI Concierge" and confirm the app in apaleo, as described under
   [Connect an app](#connect-an-app).
2. apaleo then leads straight on to the sign-in at the apaleo MCP. Sign in with the apaleo account of an account
   administrator, choose this hotel's account if apaleo asks, and allow the access. The sign-in is valid for 10
   minutes.
3. apaleo leads back to this page.

LeoFlex reports "apaleo MCP connected". Both rows read "Connected". If the sign-in at the apaleo MCP cannot be
started, LeoFlex reports "apaleo app connected" and "apaleo MCP not connected"; then connect the apaleo MCP on its own
as below.

### Connecting the apaleo MCP on its own

If the AI Concierge's app is connected but the apaleo MCP is not, for example because the sign-in was cancelled, its
row reads "Not connected".

1. Click "Connect" in the row "apaleo MCP – AI Concierge".
2. Sign in at apaleo, choose this hotel's account and allow the access.
3. apaleo leads back to this page. LeoFlex reports "apaleo MCP connected".

The apaleo MCP is connected once per account and applies to all hotels of the account.

### On cancellation

When the AI Concierge is cancelled, LeoFlex ends the connection to the apaleo MCP together with the plan's app and
signs it off at apaleo. To book the AI Concierge again later, connect the app and the apaleo MCP again as above.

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
| "apaleo MCP not connected" / "The sign-in expired. …" | The sign-in at the apaleo MCP was not completed within 10 minutes. | Click "Connect" in the row "apaleo MCP – AI Concierge" and sign in right away. |
| "apaleo MCP not connected" / "The sign-in was made in another apaleo account than the one LeoFlex is connected to. …" | Another apaleo account was chosen during the sign-in. LeoFlex stored nothing. | Choose this hotel's account during the sign-in and click "Connect" again. |
| "apaleo MCP not connected" / "apaleo confirmed no lasting connection. …" | apaleo did not grant lasting access, for example because the sign-in was cancelled. | Click "Connect" again. If it stays that way, contact LeoFlex support. |
| apaleo refuses the confirmation | The apaleo account is not an account administrator. | Have an account administrator of apaleo grant the confirmation. |
| "The apaleo approval does not cover this booking yet, so nothing was activated. …" (in the module assistant) | The plan's app is not connected yet, or it does not reach a booked hotel. | Click "Next step" in the assistant and complete the confirmation in apaleo, choosing the hotel named in the note "apaleo approval required" or all hotels. |

## What this function does not do

- Select or deselect individual rights of an app: each app has the rights of its plan fixed.
- Assign user rights in apaleo: apaleo determines who is an account administrator in LeoFlex.

## Related pages

- [Activate and manage modules](modules.md) – "Next step" for missing rights
- [Sign in](../getting-started/sign-in.md) – the first connection with apaleo
- [AI Concierge](../messaging/ai-concierge.md) – what the AI Concierge does through the apaleo MCP
