---
title: Account
summary: What is set up in the "Account" context – hotels, modules, coupons, billing, contract, permissions, approvals, notifications, API access and webhooks.
description: "Account in LeoFlex: hotels from apaleo, modules, coupons, billing, contract, apaleo permissions, approvals, notifications, API access and webhooks."
audience: users
area: frontend
language: en
updated: 2026-12-14
---

# Account

The "Account" context holds everything that applies to the whole company: which hotels LeoFlex knows, which modules
are booked, where the invoices go, which contract applies and who may access the account. The "Context" field at the
top of the navigation selects the context, see [The dashboard interface](../getting-started/interface.md).

Most pages are shown only to users who are **account administrators** in apaleo. Other users see only "Hotels" (the
hotels apaleo assigns to them) and "Notifications" from this chapter.

## Pages in the order of the work

| Page | Purpose | Shown to |
| --- | --- | --- |
| [Hotels](hotels.md) | View the account's hotels from apaleo and import new hotels. | everyone; import admin only |
| [Activate and manage modules](modules.md) | Book a module, change the plan, pause, cancel; what the module list shows. | admin only |
| [Coupons](coupons.md) | Redeem a coupon code or store a coupon through the sign-up link. | admin only |
| [Billing profiles](billing-profiles.md) | Store the billing address, company details and payment method. | admin only |
| [Invoices](invoices.md) | View and download the monthly invoices. | admin only |
| [Contract](contract.md) | Read and download the platform contract and confirm a new version. | admin only |
| [apaleo permissions](apaleo-permissions.md) | Connect the apaleo app of each booked plan and check whether it is connected. | admin only |
| [Support approvals](support-access.md) | Give LeoFlex support access and end it again. | admin only |
| [Privacy & Tracking](privacy-tracking.md) | Grant or withdraw consent to conversion measurement. | admin only |
| [Notifications](notifications.md) | Choose which events are reported in the dashboard and by email. | everyone |
| [API access](api-access.md) | Create access for your own programs to the LeoFlex API. | admin only |
| [Webhook Queue](webhooks.md) | Check incoming events from apaleo and how they were processed. | admin only |

"Admin only" means: account administrator in apaleo. The role is assigned in apaleo, not in LeoFlex. If another user
opens the address of such a page directly, LeoFlex shows the dashboard instead.

## Related pages

- [The dashboard interface](../getting-started/interface.md) – context, navigation and top bar
- [Send a support request](../help/support-request.md) – ask for help
