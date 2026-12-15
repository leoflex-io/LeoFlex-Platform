---
title: Support approvals
summary: Grant or decline a request from LeoFlex support or end a running approval; what support sees and may do with support access and with the data approval.
description: "Support approvals in LeoFlex: grant, decline or end a request from support, and what support sees and may do with support access and with the data approval."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Support approvals

LeoFlex support works in the account only with an approval. Support asks by email, an account administrator grants it
on the "Support approvals" page. There are two approvals: **support access** (guest data stays anonymized) and the
**data approval** (with guest data). Both expire after a set number of hours and can be ended at any time before.

## Requirements

- Account administrator in apaleo.
- A request from support. It reaches the account administrators by email; without a request there is nothing to
  approve.

## The page

1. In the navigation, expand "Account" and click "Support approvals".

![The "Support approvals" page with the "Support access" section (status "Requested", requested by Paul Huber on …, can be answered until …, lasts 48 hours from your approval) and the "Data approval" section with "No request". Frame 1 marks the request's status, frame 2 "Grant" and "Decline", frame 3 the "Data approval" section.](bilder/support-access-requested.png)

| No. | Area | Meaning |
| --- | --- | --- |
| 1 | Status | Who asked, until when the request can be answered and how long the approval lasts. |
| 2 | Grant, Decline | The answer to the request. |
| 3 | Data approval | The second approval, with its own status. |

| Status | Meaning |
| --- | --- |
| No request | Support has not asked. |
| Requested | A request waits for an answer. Unanswered, it expires after seven days. |
| Granted | The approval runs; next to it, who granted it and until when it runs. |
| Declined | The request was declined. |
| Ended | The approval was ended early. |
| Expired | The approval has run out, or the request went unanswered. |

The page shows only the newest request of each approval.

## What support sees and may do

| | Support access | Data approval |
| --- | --- | --- |
| View the dashboard as the customer does | yes | yes |
| Change settings and run actions, for example connect a hotel, adjust a mapping, synchronize, send a guest registration | yes | yes |
| Guests' names, email addresses, phone numbers, ID data and messages | anonymized, cannot be changed | visible, can be corrected |
| Open guest files (attachments, identity documents, registration PDFs) | no | yes |
| Order or pay for modules, manage API access, answer approvals | no | no |

LeoFlex logs every change support makes with the support agent's name. A request from before Oct 18, 2026 allows
looking only; the page says so in the section's text.

Grant the data approval only when support asks for it, for instance because an error only shows on a particular
booking or message.

## Grant

1. Click "Grant" in the section with the request.
2. The dialog "Grant support access?" or "Grant the data approval?" states the duration and what support may do.
   Click "Grant".

![The "Grant support access?" dialog: for 48 hours LeoFlex support can look at your dashboard and change settings and run actions for you; guest data stays anonymized; below it "Cancel" and "Grant".](bilder/support-access-confirm.png)

LeoFlex reports "The approval is granted." The duration counts from the approval.

## Decline

Click "Decline". There is no further question; LeoFlex reports "The request is declined."

## End a running approval

1. In the section with "Granted", click "End now" (frame 1).
2. Confirm the dialog "End support access?" or "End the data approval?" with "End".

![The "Support access" section with status "Granted", "Granted by Lena Moser on … · runs until …" and "End now" (frame 1).](bilder/support-access-granted.png)

A running support session ends at once. For new access, support has to ask again.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "The request was answered in the meantime or replaced by a newer one. The page shows the current state." | Another account administrator answered, or support asked again. | Check the state shown and answer again if needed. |
| "The support approvals could not be loaded." | The page could not be retrieved. | Reload the page. |
| The buttons are locked, the top reads "You are in a support session. …" | The page is open in a support session. | Only the customer answers requests. |

## What this function does not do

- Invite support on your own: the request comes from support. To get help, [send a support request](../help/support-request.md).
- Change the duration of an approval: it is set in the request.
- Approve individual pages: an approval applies to the whole account.

## Related pages

- [Send a support request](../help/support-request.md) – ask for help
- [Privacy & Tracking](privacy-tracking.md) – the consent to conversion measurement
