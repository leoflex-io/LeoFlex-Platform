---
title: Privacy & Tracking
summary: View, grant or withdraw the account's consent to server-side conversion measurement; what is transmitted and what is not.
description: "Privacy & Tracking in LeoFlex: grant or withdraw the account's consent to server-side conversion measurement, and what is sent to Google and what is not."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Privacy & Tracking

LeoFlex measures the success of its own advertising campaigns only with the account's consent. With consent, LeoFlex
transmits two pseudonymous events to Google; without consent, nothing. The "Privacy & Tracking" page shows the
decision and changes it. LeoFlex works the same with and without consent.

## Requirements

- Account administrator in apaleo.
- The first decision is made in the [onboarding](../getting-started/onboarding.md) or in the "Consent to conversion
  measurement" dialog after sign-in.

## The page

1. In the navigation, expand "Account" and click "Privacy & Tracking".

![The "Privacy & Tracking" page. Frame 1 marks "No consent (declined or withdrawn)" with "Decided on … · Text version 2026-07 · German", frame 2 the switch "Allow conversion measurement"; below it "Current status" and the "Consent text".](bilder/privacy-tracking.png)

| No. | Area | Meaning |
| --- | --- | --- |
| 1 | Status | "Consent granted", "No consent (declined or withdrawn)" or "No decision yet"; next to it time, text version and language of the last decision. |
| 2 | Allow conversion measurement | On: consent granted. Off: no consent. |

## Grant or withdraw consent

1. Click the switch "Allow conversion measurement".
2. LeoFlex stores the decision and reports "Consent granted." or "Consent withdrawn.".

The switch only changes once LeoFlex has stored the decision. The decision applies to the whole account and is logged
with time, text version and language. A withdrawal takes effect for the future.

## What is transmitted

| Item | Content |
| --- | --- |
| Events | "onboarding completed" and "module activated for the first time". |
| With each event | A technical identifier of the account, the number of connected hotels or the activated module group and the selected plan. |
| Never | Names, email addresses, guest data, payment data. |
| How | Server-side only. The dashboard sets no cookies for it and loads no tracking script. |
| Recipient | Google Ireland Limited (Google Analytics 4, Google Ads); data may go to Google LLC in the USA. |
| Purpose | Only measuring LeoFlex's advertising campaigns. |

The full text is on the page under "Consent text": controller, legal basis, withdrawal and retention.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "The decision could not be saved." | The change did not arrive. | Click the switch again. |
| "The consent status could not be loaded." | The page could not be retrieved. | Reload the page. |

## What this function does not do

- Control cookies or tracking in the dashboard: there are none.
- Decide for individual users: the consent applies to the account.
- Concern guests' data: guest data is never transmitted.

## Related pages

- [Onboarding](../getting-started/onboarding.md) – the first decision
- [Support approvals](support-access.md) – access for LeoFlex support
