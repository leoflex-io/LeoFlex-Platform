---
title: Invoices
summary: View LeoFlex's monthly invoices, filter by month, hotel and status, check the lines per module and download the invoice as a PDF.
description: "LeoFlex invoices on the Billing page: filter the monthly invoices by month, hotel and status, check the amounts per module and download each invoice as a PDF."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Invoices

LeoFlex issues one invoice per billing profile and month for the modules of all hotels. The "Billing" page lists these
invoices, shows each invoice's modules with their amounts and downloads the invoice as a PDF.

## Requirements

- Account administrator in apaleo.
- At least one activated module.

## The "Billing" page

1. In the navigation, expand "Billing" and click "Billing".
2. Click the arrow at the left of a month's row to see its modules.

![The "Billing" page with the invoices December (Expected, €409.20 net), November (Paid, €491.04 gross) and October 2026. The November row is expanded: billing profile Alpenblick Hotels GmbH, hotels, below them the modules Messaging, Channel Manager, Smart Locks, Automatic Room Assignment, Guest registration and Channel Manager with hotel, net amount and status "Paid". Frame 1 marks "Filter", frame 2 the amount of the November invoice, frame 3 the menu with three dots, frame 4 the info icon of the first module.](bilder/invoices-overview.png)

| No. | Element | Purpose |
| --- | --- | --- |
| 1 | Search invoices …, Filter | The search finds billing profile, cost center, invoice number, module and hotel. "Filter" narrows by year, month, billing profile, hotel and status. |
| 2 | Amount | The invoice amount. "gross" below it: the amount of the issued invoice including VAT. "net": the sum of the modules as long as the invoice is not issued yet. |
| 3 | Three dots | "Download invoice". |
| 4 | Info icon | "More information": the module's charge details. |

### The columns

| Column | Content |
| --- | --- |
| Year, Month | The month the invoice bills. |
| Billing profile | The profile the invoice goes to; below it "Cost center …" if the profile has one. |
| Hotels | The hotels with modules on the invoice; from three hotels on the first two and "+" with the number of the others. "Entire account" stands for modules of the whole account. |
| Amount | See frame 2. |
| Status | See [The statuses](#the-statuses). |

In a narrow window, "Billing profile" and "Hotels" appear in the expanded row above the modules.

A module booked after a month's invoice was made is no longer on it. The month then has a second row with what is
still expected for it.

### The statuses

| Status | Meaning |
| --- | --- |
| Free trial | The modules are in their trial period. Hovering shows until when. |
| Expected | What the month is expected to cost. The invoice is not created yet. |
| Invoice in preparation | LeoFlex is preparing the invoice. |
| Invoice in progress | The invoice is created but not sent yet. |
| Open | The invoice is sent and not paid yet. |
| Paid | The invoice is paid. |
| Failed | The charge failed. |
| Cancelled | The invoice was cancelled. |

## Charge details of a module

1. Expand the month's row.
2. Click the info icon ("More information") of the module.

![The "Charge details" dialog for the Channel Manager, ALPB-INN – Alpenblick Innsbruck, November 2026, status Paid: activated on Oct 1, 2026, free trial until –, ended on –, invoice number RE-2026-04512; below it the line plan Communication, service period Nov 1, 2026 – Nov 30, 2026, quantity 42, amount €147.00, expanded with active days 30/30 and unit price €3.50.](bilder/invoices-charge-details.png)

| Item | Meaning |
| --- | --- |
| Activated on | The day the module was activated. |
| Free trial until | The end of the trial period, or "–". |
| Ended on | The day the module ended, or "–". |
| Invoice number | The number of the invoice, or "No invoice assigned yet". |
| Plan, Service period | The plan and the days the line bills. |
| Active days | How many days of the month the module ran, for example 22/30. |
| Quantity, Unit price, Amount | Counted quantity (for example rooms), price per unit and net amount. |

In a narrow dialog, "Active days" and "Unit price" are behind the arrow at the left of the row.

## Download an invoice

1. Click the three dots in the invoice's row.
2. Click "Download invoice".

The browser saves the invoice as a PDF; the file name is the invoice number, for example `RE-2026-04512.pdf`.
"Download invoice" is locked as long as the invoice is not issued yet, for example with "Expected" or "Invoice in
progress".

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "The invoice could not be downloaded." | The invoice could not be retrieved. | Try again later; if the error persists, [send a support request](../help/support-request.md). |
| "This invoice has not been issued yet. …" | LeoFlex's accounting has not issued the invoice yet. | Try again later; if the message persists, [send a support request](../help/support-request.md). |
| "The billing statement could not be loaded." | The list could not be retrieved. | Reload the page. |
| Status "Failed" | The card of the billing profile was declined. | Store a valid card with "Change payment method" under [Billing profiles](billing-profiles.md). |
| "No invoices yet. …" | No module is activated yet. | Activate a module, see [Activate and manage modules](modules.md). |

## What this function does not do

- Change the billing address or payment method: see [Billing profiles](billing-profiles.md).
- Correct or cancel an invoice: [send a support request](../help/support-request.md) for that.
- Show credits for cancelled modules before they are booked: the rules are in the [contract](contract.md), § 3.

## Related pages

- [Billing profiles](billing-profiles.md) – where the invoice goes and how it is paid
- [Activate and manage modules](modules.md) – "Billing details" shows the billing per module
