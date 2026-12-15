---
title: Requirements
summary: What a hotel needs before it starts with LeoFlex – apaleo account, account administrator, at least one hotel, billing details, credit card and an up-to-date browser.
description: "Requirements for LeoFlex: an apaleo account, an account administrator in apaleo, at least one hotel, billing details, a credit card and an up-to-date browser."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Requirements

LeoFlex extends apaleo and works with the data of the apaleo account. Without an apaleo account there is no sign-in.
The LeoFlex account itself is free; costs arise only once a module is activated.

## For the onboarding

The onboarding sets up the LeoFlex account once. It needs:

| Requirement | Why | If it is missing |
| --- | --- | --- |
| An apaleo account that is not suspended | LeoFlex signs in through apaleo and reads hotels, reservations and users there. | The sign-in page reports "This account is suspended." |
| A user with the **account administrator** role in apaleo | Only an account administrator can grant LeoFlex the permissions for the account and conclude the contract. | The sign-in page reports E115: "Only an apaleo account admin can run the LeoFlex onboarding". |
| At least one hotel in the apaleo account | LeoFlex takes over the hotels of the account; without a hotel the onboarding cannot be completed. | The "Billing address" step reports "Select at least one apaleo property for onboarding." |
| The authority to represent the company | The onboarding concludes the platform contract with the data processing agreement; the person confirms that they are authorized to do so. | Without this confirmation the contract cannot be accepted. |
| Billing details: company name, address, billing email; the VAT ID is optional | They appear on the LeoFlex invoices. | The "Billing address" step cannot be completed. |
| A credit card | LeoFlex bills the modules through Stripe. During the onboarding the card is only stored, not charged. | The onboarding cannot be completed. |

The account administrator role is assigned in apaleo, not in LeoFlex: in the user management of the apaleo account.

## For daily work

| Requirement | Meaning |
| --- | --- |
| A user in apaleo | After the onboarding, every user of the apaleo account can sign in. They see the hotels they can access in apaleo. |
| An up-to-date browser | A current version of Chrome, Edge, Firefox or Safari. Cookies for `app.leoflex.io` and `api.leoflex.io` must be allowed; the sign-in is kept in a cookie. |
| The account administrator role for administration | Activating modules, billing, contract, permissions, API access and support approvals are shown to account administrators only. See [The interface](interface.md). |

## For the modules

Every module has requirements of its own, for example an account with the lock manufacturer for Smart Locks or a
WhatsApp Business account for Messaging. They are listed in the module's chapter, for example
[Set up the Channel Manager](../channel-manager/setup.md) or [Set up Smart Locks](../smart-locks/setup.md).

## What this page does not cover

- How users and roles are created in apaleo: apaleo handles that.
- The prices of the modules: they are shown when a module is activated, see [Activate and manage modules](../account/modules.md).

## Related pages

- [Sign in](sign-in.md) – into the dashboard with the apaleo account
- [Onboarding](onboarding.md) – the first setup with the contract
