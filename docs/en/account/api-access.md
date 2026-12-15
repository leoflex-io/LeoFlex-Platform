---
title: API access
summary: Create access for your own programs to the LeoFlex API, choose permissions and validity, store the secret, lock, check and delete accesses.
description: "API access for your own programs: client ID and secret for the LeoFlex API, scopes and validity, storing the secret, locking, checking and deleting."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# API access

An API access lets your own program – a reporting tool or a check-in terminal, for example – use the LeoFlex API.
Each access has a client ID, a secret, a validity and a list of permissions (scopes). This page is meant for customers
with their own technology; the interface itself is described by "API documentation" in the help menu.

## Requirements

- Account administrator in apaleo.

## The page

1. Click "API access" in the navigation.

![The "API access" page with the accesses "Revenue-Reporting" (active, expires May 27, 2027) and "Check-in-Terminal Lobby" (inactive). Frame 1 marks "New API access", frame 2 the "Active" switch, frame 3 the menu with three dots.](bilder/api-access-overview.png)

| Column | Meaning |
| --- | --- |
| API access | Name of the access, below it the client ID. |
| Permissions | The access's scopes. |
| Last used | When the program last used the access, or "Never used". |
| Expires | From this day LeoFlex issues no more tokens; after it, "Expired" is shown. |
| Active | The switch locks the access temporarily (frame 2). |

In a narrow window, "Permissions" and "Last used" are behind the arrow at the left of the row. The menu (frame 3)
offers "Edit permissions" (name and scopes), "Access log" and "Delete access".

## Create an access

1. Click "New API access" (frame 1).
2. Enter a "Name", for example the program's name.
3. Choose the "Validity": 90, 180, 360 or 720 days.
4. Under "Scopes", tick the permissions. Only as many as the program needs.
5. Tick "I confirm that I will not share the credentials with third parties." and click "Create API access".

![The "Create new API access" dialog with the note that the secret is shown only once, the fields "Name" and "Validity" (90 days), the expanded group "Core API" with the scopes billing.read, modules.read, offline_access and platform.read, at the bottom the confirmation and "Create API access".](bilder/api-access-create.png)

| Group | Scope | Allows |
| --- | --- | --- |
| Core API | `platform.read` | Read the API access the token belongs to. |
| Core API | `properties.read` | Read the account's properties. |
| Core API | `billing.read` | Read invoices, credit notes, payments and the billing statement. |
| Core API | `modules.read` | Read which modules are active in the account and per property. |
| Module API | `module:channelmanager.read` | Read the Channel Manager's bookings and status. |
| Module API | `module:guestregistration.read` | Read registrations, guest data, previews and registration forms. |
| Module API | `module:guestregistration.manage` | Write guest data; send, correct and cancel reports to the authority. |
| Module API | `module:roomassignment.read` | Read the room assignment log. |
| Module API | `module:smartlocks.read` | Read access codes, guest code, housekeeping code, emergency-code rooms and the activity log. |
| Module API | `module:smartlocks.manage` | Write, re-time and delete a reservation's guest code; reveal an emergency PIN. |
| Module API | `module:messaging.read` | Read guest conversations and e-mail conversations with attachments. |
| Module API | `module:messaging.manage` | Reply in guest conversations and send new e-mails. |

`offline_access` is always included. Which call needs which scope is stated at every call in the "API
documentation".

Administering the account – ordering or cancelling modules, changing billing details, creating API accesses – is done
here in the dashboard only. An API access gets no permission for it; the API refuses such calls with 403.

LeoFlex then shows the "Store API access securely" dialog with name, "Client ID", "Client secret" and "Token
endpoint". **The secret is shown only this once.** Copy it with the icon in the field and store it safely, then tick
"I have stored the credentials securely." and click "Stored securely".

The program fetches a token at the token endpoint by POST with `grant_type=client_credentials`, `client_id`,
`client_secret` and `scope` (the scopes it needs, separated by spaces) and sends it as a bearer token in the
`Authorization` header with every call.

## Change, lock, check, delete an access

| Task | Way |
| --- | --- |
| Change name or scopes | Three dots › "Edit permissions" › "Save scopes". Expiration and status stay. |
| Lock temporarily | Switch "Active" off. |
| Check the calls | Three dots › "Access log": every call with time, event, request, origin and client. |
| Delete | Three dots › "Delete access" › confirm. LeoFlex then issues no more tokens for the access. |

A lost secret cannot be shown again: create a new access and delete the old one.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "The available permissions could not be loaded. …" | The scopes could not be retrieved. | Reload the page. |
| "The API access could not be created." | Name, validity or scopes are missing, or the API refused. | Check the entries and create again. |
| The program gets no token | The access has expired, is locked or deleted. | Check status and expiration in the list. |
| Token request refused with `invalid_scope` | `scope` is missing or names a scope the access does not have. | Check the scopes under "Edit permissions" and request only those in `scope`. |
| Call refused with 403 | The token lacks the call's scope, or the call is not part of the API for customers. | Look up the scope in the "API documentation"; administer the account in the dashboard. |

## What this function does not do

- Bind the access to a user: it belongs to the account.
- Order or cancel modules, change billing details or create further API accesses: this is done in the dashboard only.
- Show a secret later.
- Extend the validity of an existing access: create a new access.

## Related pages

- [Notifications](notifications.md) – notices when accesses are created, changed or deleted
- [Webhook Queue](webhooks.md) – incoming events from apaleo
