---
title: Set up Smart Locks
summary: Prepare at the manufacturer, connect NUKI, Tedee or Seam, manage connections, set the configuration of the codes and lock the settings.
description: "Set up Smart Locks in LeoFlex: prepare at the manufacturer, connect NUKI, Tedee or Seam, manage connections, configure the codes and lock the settings."
audience: users
area: frontend
language: en
updated: 2026-12-08
---

# Set up Smart Locks

LeoFlex controls the locks through the hotel's account at the manufacturer. The setup connects this account to
LeoFlex, defines when codes are created and valid, and locks the settings against accidental changes.

## Prerequisites

- Smart Locks is booked for the hotel ([Modules](../account/modules.md)).
- The user is an account administrator in apaleo.
- At the manufacturer, everything listed under [Prepare at the manufacturer](#prepare-at-the-manufacturer) is in place.

## Prepare at the manufacturer

LeoFlex writes codes only to locks with a keypad. A lock without a keypad appears in LeoFlex but cannot be mapped
([Mapping](mapping.md)).

| Manufacturer | Plan | What to prepare |
| --- | --- | --- |
| NUKI | Standard | An account in Nuki Web ([web.nuki.io](https://web.nuki.io)) that holds all of the hotel's locks. A Nuki Keypad paired with every lock. For "Connect automatically": an active Smart Hosting subscription from Nuki on every lock. For "Connect manually": enable the API in Nuki Web and create an API token (steps below). |
| Tedee | Standard | A Tedee account with all of the hotel's locks. A Tedee Keypad paired with every lock. |
| Seam | Premium | The account at the manufacturer of the locks. Through Seam, LeoFlex connects the locks of Yale, Omnitec, Akiles, Yacan, igloohome, Lockly, Ultraloq, 33 Lock, Dusaw, Schlage, Kwikset, August, Wyze, TTLock and Keyincode. The locks must be able to store PIN codes online; depending on the manufacturer, this takes a bridge, a gateway or a keypad from the manufacturer. |

## Create the connection

1. In the hotel context, open "Settings" › "Smart Locks". Without a connection it reads "No smart lock connection yet".
2. Click "Add Smart Lock" (frame 1). The same button is at the top right.

![The "Smart Locks" settings page without a connection: the notice "No smart lock connection yet" and below it the "Add Smart Lock" button (frame 1).](bilder/settings-empty.png)

3. In the "Add Smart Lock" dialog, click the manufacturer. The Standard plan lists NUKI and Tedee, the Premium plan
   only Seam.

![The "Add Smart Lock" dialog in the Standard plan with the entries "NUKI" and "Tedee".](bilder/provider-dialog.png)

![The "Add Smart Lock" dialog in the Premium plan with "Seam" as the only entry.](bilder/provider-dialog-premium.png)

4. Continue by manufacturer, see the following sections.

### Connect NUKI automatically

This method requires an active Smart Hosting subscription on every Nuki lock.

1. In the "Connect NUKI" dialog, under "Connect automatically", click the "Connect automatically" button (frame 1).
2. On Nuki's sign-in page, sign in with the Nuki Web account and allow access for LeoFlex.
3. Nuki returns to LeoFlex.

![The "Connect NUKI" dialog with two sections. Frame 1 marks the "Connect automatically" button, frame 2 the "NUKI API token" field, frame 3 the "Connect manually" button.](bilder/nuki-connect-methods.png)

### Connect NUKI manually (API token)

This method does not require a Smart Hosting subscription.

1. In Nuki Web ([web.nuki.io](https://web.nuki.io)), open the "API" menu item and accept the terms of use.
2. Under "Generate API token", create a new token with these permissions: "view and manage account", "show devices",
   "operate devices", "view and manage authorizations", "manage device configuration".
3. Copy the token.
4. In the "Connect NUKI" dialog, paste the token into the "NUKI API token" field (frame 2).
5. Click "Connect manually" (frame 3).

LeoFlex checks the token with Nuki and creates the connection without a redirect.

### Connect Tedee

1. In the "Connect Tedee" dialog, click "Continue" (frame 1).
2. On Tedee's sign-in page, sign in with the Tedee account and grant LeoFlex the permissions.
3. Tedee returns to LeoFlex.

![The "Connect Tedee" dialog with the notice about the redirect to Tedee's sign-in page and the "Continue" button (frame 1).](bilder/connect-redirect.png)

### Connect Seam (Premium)

1. In the "Connect Seam" dialog, click "Continue". The dialog looks like the one for Tedee.
2. On Seam's page, choose the manufacturer of the locks and sign in with the account at that manufacturer. The page
   shows only the manufacturers in the table above.
3. Seam returns to LeoFlex.

The hotel does not need a Seam account.

### Result

After the return, LeoFlex reports "NUKI connection established." (or Tedee, Seam) and reads the locks of the account.
The "Connections" tab shows the new connection. Next step: [Mapping](mapping.md).

A hotel can have several connections, also two to the same manufacturer (for example one account per building). A new
connection does not replace an existing one.

## Manage connections

The "Connections" tab shows one card per connection.

![The "Connections" tab with two cards: frame 1 the NUKI connection "Main building" with status "Connected", frame 2 the Tedee connection "Annex" with an exclamation mark and status "Reconnect required", frame 3 the tile with the plus sign for another connection.](bilder/connections.png)

| No. | Area | Meaning |
| --- | --- | --- |
| 1 | Card of a connection | Manufacturer logo, name of the connection, status and the details in the table below. |
| 2 | Connection with a notice | The exclamation mark next to the logo carries the notice "This connection has expired. Please reconnect the integration to keep managing locks and codes." |
| 3 | Tile with the plus sign | Opens the "Add Smart Lock" dialog. |

| Detail | Meaning |
| --- | --- |
| Connection | "Connected automatically" or "Connected manually via API key". |
| Account | The e-mail address of the account at the manufacturer. |
| Last sync | When LeoFlex last read the locks from the manufacturer. |
| Locks | How many locks of the connection are mapped to a room or shared area. |

| Status | Meaning |
| --- | --- |
| Connected | LeoFlex reaches the account and manages the codes. |
| Reconnect required | The sign-in at the manufacturer has expired. Until it is renewed, LeoFlex writes no codes to the locks of this connection. LeoFlex catches up on failed codes once the connection is renewed. |
| Inactive | The connection is not active; LeoFlex manages no codes through it. |

LeoFlex renews the sign-in at Tedee itself before it lapses after 14 days without use. "Reconnect required" appears
when the manufacturer refuses to renew the sign-in.

### Menu of a connection

The menu with the three dots at the top right of the card offers:

![The open menu of the Tedee connection with the entries "Reconnect" and "Disconnect".](bilder/connection-menu.png)

| Entry | Purpose |
| --- | --- |
| Synchronize | Reads the locks of the account again, for example after a lock was added at the manufacturer. Only one synchronization runs at a time. |
| Reconnect | Replaces "Synchronize" when the status is "Reconnect required". Goes through the same sign-in at the manufacturer as connecting; mappings and codes are kept. |
| Disconnect | Removes the connection, see below. |

### Disconnect a connection

Disconnecting removes the PIN codes LeoFlex wrote to the locks of this connection and deletes the connection's locks,
mappings, codes and jobs in LeoFlex. Guests and staff can no longer get in with these codes.

1. In the card's menu, click "Disconnect".
2. Confirm the question "Are you sure you want to disconnect this connection?" with "Disconnect".
3. In the "Confirm disconnect" dialog, click "Request code". LeoFlex sends a six-digit one-time code to the e-mail
   address of the signed-in user.
4. Enter the code and click "Disconnect".

The code is valid for five minutes and only for this one disconnect. Locked settings stay locked. If the manufacturer
refuses to remove the codes (for example because its sign-in has expired), the connection stays; the next attempt
needs a new code.

## Configuration

The "Configuration" tab defines when guest codes are created and valid and whether there are emergency and
housekeeping codes. The tab appears as soon as a connection exists.

![The "Configuration" tab: frame 1 marks "Code lead time (days)" with the value 2, frame 2 "Activation time on arrival day" with 15:00, frame 3 "Deactivation time on departure day" with 11:00, frame 4 the enabled "Enable emergency codes" switch with the rotation "every month" below it, frame 5 the enabled "Enable housekeeping codes" switch with "Housekeeping code never expires" and the "Show housekeeping code" button.](bilder/configuration.png)

There is no save button: LeoFlex saves every change half a second after the entry. While it saves, a progress circle
turns on the changed switch.

| No. | Field | Required | Values | Default | Meaning and tip |
| --- | --- | --- | --- | --- | --- |
| 1 | Code lead time (days) | yes | 0 to 30 | 4 | This many days before arrival LeoFlex writes the guest code to the lock. It still becomes valid only at the activation time on the arrival day. If that moment has already passed (booking shortly before arrival), LeoFlex writes the code at once. Tip: 1 or 2 days – this leaves time in case a lock cannot be reached. |
| 2 | Activation time on arrival day | yes | time HH:mm | 09:00 | From this hotel time on, the guest code opens on the arrival day. Tip: the check-in time, for example 15:00. |
| 3 | Deactivation time on departure day | yes | time HH:mm | 14:00 | Until this time the guest code opens on the departure day; afterwards LeoFlex deletes it. Tip: the check-out time, for example 11:00, or a little later so the guest can still get to the luggage. |
| 4 | Enable emergency codes | – | on, off | off | Keeps three emergency codes ready for every mapped lock, for rooms and shared areas. Retrieved under "Access Management" › "Emergency code" ([Codes](codes.md#emergency-codes)). |
| – | Enable emergency code rotation | – | on, off | on | Appears when emergency codes are enabled. On: LeoFlex replaces the emergency codes at the chosen interval. Off: the codes stay until rotation is enabled again. |
| – | Emergency code rotation | – | every 24 hours, 72 hours, 7 days, 14 days, every month, every 3 months, 6 months | every 7 days | Interval at which LeoFlex creates three new emergency codes per lock. The new ones are ready before the old ones expire. Tip: 1 month; shorter if emergency codes are handed out often. |
| 5 | Enable housekeeping codes | – | on, off | off | One shared code for all mapped locks of the hotel, for housekeeping and maintenance. |
| – | Housekeeping code never expires | – | on, off | on | On: the code stays the same. Off: LeoFlex replaces it at the chosen interval. |
| – | Housekeeping code rotation | – | as for emergency codes | every 6 months | Appears when "Housekeeping code never expires" is off. The old code is valid until the end of its period, the new one is ready before. Tip: choose a shorter interval when staff change. |

"Show housekeeping code" opens the current code with "Valid until". When the mouse is over the digits, an icon for
copying appears. LeoFlex also shows the code while the settings are locked.

Changed times and lead time apply to guest codes LeoFlex plans afterwards. Codes already planned and written keep
their times; they can be changed one by one under [Codes](codes.md#edit-access). Switching off emergency or housekeeping
codes removes these codes from the locks.

## Lock and unlock the settings

The lock protects the "Mapping" and "Configuration" tabs – what changes something at the doors. The "Connections" and
"apaleo integration" tabs are not locked.

On the first visit, the quick help "Lock this at the end" points at the button. "Got it" closes it; it does not appear
again in this browser.

![The quick help "Lock this at the end" below the "Lock settings" button, with the "Got it" button.](bilder/settings-lock-hint.png)

### Lock

1. On the "Mapping" or "Configuration" tab, click "Lock settings" at the top right.
2. LeoFlex saves open changes and reports "The settings are locked."

The fields are then greyed out. Instead of "Lock settings", "Unlock" is in the header (frame 1), with a notice above the
fields (frame 2).

![Locked settings: frame 1 marks the "Unlock" button at the top right, frame 2 the notice "These settings are locked and cannot be edited …".](bilder/settings-locked.png)

### Unlock

1. Click "Unlock".
2. Read the warning in the "Unlock Smart Lock settings" dialog and click "Request code".
3. LeoFlex sends a six-digit code to the e-mail address of the signed-in user; the dialog shows it shortened.
4. Enter the code and click "Unlock now".

![The "Unlock Smart Lock settings" dialog with the notice "A six-digit code was sent to l***@example.com.", six input boxes for the code, the remaining validity, "Did not receive a code?" and the buttons "Cancel" and "Unlock now".](bilder/settings-unlock-code.png)

The code is valid for five minutes. "Request a new code" is available after one minute. After unlocking, the settings
stay open until someone locks them again.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "No smart lock provider configured" | LeoFlex currently offers no manufacturer for the hotel. | Inform LeoFlex support ([Send a support request](../help/support-request.md)). |
| "Could not start the NUKI connection." (or Tedee, Seam) | LeoFlex cannot reach the manufacturer's sign-in page. | Try again later; if it persists, contact support. |
| "Could not establish the manual connection to NUKI." | The API token is wrong, expired or lacks permissions. | Create a new token with all five permissions in Nuki Web and paste it again. |
| "Enter a NUKI API token." | The "NUKI API token" field is empty. | Paste the token. |
| "This sign-in was started in another browser. Nothing was connected. …" | The manufacturer's sign-in link was opened in a different browser than the one where the connection began. | Start the connection again in the same browser. |
| "This sign-in link has expired or was already used. Nothing was connected. …" | The link is older than 30 minutes or was already used. | Start the connection again. |
| "Reconnect required" on a card | The sign-in at the manufacturer has expired. | "Reconnect" in the card's menu. |
| "Could not synchronize the connection." | The manufacturer did not answer. | Synchronize again later. |
| "Enter a valid time in HH:mm format." | A time is incomplete. | Enter the full time, for example 15:00. |
| "Could not save settings." | The settings were locked in the meantime, or the connection to LeoFlex is interrupted. | Reload the page; if locked, unlock. |
| "The unlock code could not be confirmed." | Wrong or expired code. After five wrong entries the code is refused. | "Request a new code". |

## What this function does not do

- It does not add locks at the manufacturer or pair a keypad; that happens in the manufacturer's app.
- It does not book a Smart Hosting subscription at Nuki. The order link per lock is shown in the [mapping](mapping.md).
- It does not change codes the hotel created itself in the manufacturer's app. LeoFlex manages only codes whose name
  starts with `LF_`.

## Related pages

- [Mapping](mapping.md) – the next step after connecting
- [Codes](codes.md) – what the configuration does to the codes
- [Status](status.md) – whether the connections are working
- [Notifications](../account/notifications.md) – messages about an expired connection or locked settings
