---
title: Billing profiles
summary: Create and edit billing profiles – every field explained –, store a credit card through Stripe, set the default profile and delete profiles.
description: "Create billing profiles in LeoFlex: company, billing address, VAT ID and cost center, credit card through Stripe, set the default and delete profiles."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Billing profiles

A billing profile determines whom LeoFlex invoices for a module and how the invoice is paid: company, billing address,
VAT ID, cost center and payment method. The onboarding creates the first profile. More profiles are needed to bill
modules separately, for example per hotel company.

## Requirements

- Account administrator in apaleo.
- For the payment method, a credit card.

## The "Billing profiles" page

1. In the navigation, expand "Billing" and click "Billing profiles".

![The "Billing profiles" page with the profile "Alpenblick Hotels GmbH", Maria-Theresien-Straße 1, 6020 Innsbruck, Austria. Frame 1 marks "New billing profile", frame 2 "Stripe configured" in the "Payment method" column, frame 3 "Default", frame 4 the menu with three dots.](bilder/billing-profiles-overview.png)

| No. | Element | Meaning |
| --- | --- | --- |
| 1 | New billing profile | Creates another profile. |
| 2 | Payment method | "Stripe configured": a card is stored. "Not configured": a payment method is missing. "Adyen configured" appears for profiles whose payment method was stored through Adyen earlier. |
| 3 | Default | The default profile is preselected in the module assistant. Exactly one profile is the default. |
| 4 | Three dots | The profile's menu. |

The "Updated" column shows the profile's last change.

![The profile's open menu with "Edit billing address", "Change payment method" and the locked entry "Delete profile".](bilder/billing-profiles-menu.png)

| Entry | Purpose |
| --- | --- |
| Edit billing address | Opens "Edit billing profile" with all fields. |
| Add payment method / Change payment method | Opens Stripe's card form. The name depends on whether a payment method is stored already. |
| Set as default | Makes the profile the default profile. Missing on the default profile itself. |
| Delete profile | Deletes the profile. Locked on the default profile and as long as there is only one profile. |

## Create or edit a profile

1. Click "New billing profile", or the profile's three dots and "Edit billing address".
2. Fill in the fields. One asterisk marks a required field; two asterisks mean: last name **or** company name.
3. Tick "Use as default profile" if the profile should be preselected in the module assistant.
4. For a new profile, click "Continue to payment method"; for an existing one, "Save changes".

For a new profile, the card form opens right after, see [Store a payment method](#store-a-payment-method).

![The "Edit billing profile" dialog, upper part: notes, then "Personal information" with salutation Ms, first name Lena, last name Moser; "Company information" with company name Alpenblick Hotels GmbH, department / cost center empty, VAT ID ATU12345678, registration number FN 123456a; "Billing information" with billing email buchhaltung@example.com and cost center empty; at the bottom "Use as default profile" and "Save changes".](bilder/billing-profile-form.png)

![The "Edit billing profile" dialog, further down: "Billing information" and "Address" with country Austria, postal code 6020, city Innsbruck, street Maria-Theresien-Straße, house number 1 and address line 2.](bilder/billing-profile-form-address.png)

### The fields

| Field | Required | Values | Meaning |
| --- | --- | --- | --- |
| Salutation | no | Prefer not to say, Mr, Ms, Dr., Prof., Other | Salutation of the contact person on the invoice. |
| First name | no | text | First name of the contact person. |
| Last name | yes, if no company name | text | Last name of the contact person. Without a company name, the invoice is made out to this person. |
| Company name | yes, if no last name | text | The company the invoice goes to. The profile is listed under this name in lists and in the module assistant. |
| Department | no | text | The company's department, as part of the billing address. Example: "Accounting". |
| VAT ID / Tax ID | no | for example `ATU12345678` | VAT identification number. With a valid VAT ID, LeoFlex invoices businesses in the EU outside Austria without VAT (reverse charge). LeoFlex checks the VAT ID when saving. |
| Registration number | no | for example `FN 123456a` | The company's number in the company register. |
| Billing email | yes | valid email address | The email address for invoices, for example the accounting department's. |
| Cost center | no | text | Printed on the invoice and shown next to the profile in the invoice list. Example: "Hotel Innsbruck" or an internal number. |
| Country | yes | country list | Country of the billing address. Together with the VAT ID it determines the VAT. |
| Postal code | yes | text | A new postal code clears "City"; LeoFlex suggests the matching places. |
| City | yes | text or suggestion | City of the billing address. |
| Street | yes | text or suggestion | LeoFlex suggests streets of the city. |
| House no. | no | text | |
| Address line 2 | no | text | For example staircase, door, PO box. |
| Use as default profile | – | on/off | Makes the profile the default profile. Locked on the default profile itself and on the first profile. |

Suggestions for city and street exist for the countries LeoFlex has place data for; otherwise the values are typed
freely.

## Store a payment method

LeoFlex charges the monthly invoices to the card of the billing profile. You enter the card details directly at
Stripe; LeoFlex only stores the reference Stripe returns.

1. Click the profile's three dots, then "Add payment method" or "Change payment method".
2. Check company name and billing email; they cannot be changed here.
3. Below the two fields, Stripe loads its card form. Enter the card details there. Depending on the browser, Stripe
   also offers Google Pay; saving the details with Stripe's Link is optional.
4. Click "Save payment method". If the bank asks for a confirmation (for example in an app), Stripe shows it; then
   LeoFlex stores the card.

![The dialog titled Payment method for "Alpenblick Hotels GmbH" with the note that card details are collected directly through Stripe, the locked fields company name and billing email below them Stripe's card form with the choice "Card" or "Google Pay", "Secure, fast checkout with Link", "Card number", "Expiration date", "Security code" and "Country" (Austria), at the bottom the "Save payment method" button.](bilder/billing-profile-payment.png)

The picture shows the dialog without the card form: it comes from Stripe and is not loaded for the pictures of this
guide. In the dashboard it appears between the two fields and the button. "Save payment method" can be clicked as soon
as the form has loaded.

### Result

The "Payment method" column shows "Stripe configured". A new card replaces the previous one.

## Delete a profile

1. First make another profile the default if the one to delete is the default.
2. Click the profile's three dots, then "Delete profile".
3. In the "Delete billing profile" dialog, click "Delete profile".

Invoices already issued are kept; the profile can no longer be used for new billing. Move modules billed to the
profile to another profile beforehand with "Change billing profile" under [Modules](modules.md).

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "Please fill in either the last name or the company name." | Both fields are empty. | Fill in one of them. |
| "Please enter a valid email address." | "Billing email" is missing or not an email address. | Check the address. |
| "Please review the VAT ID / Tax ID." | The VAT ID is invalid. | Enter the VAT ID with the country prefix, for example `ATU12345678`, or clear the field. |
| "Please complete the full billing address." | Country, postal code, city or street is missing. | Complete the address. |
| "Default payment profiles cannot be deleted. …" | The profile is the default. | First set another profile "Set as default". |
| "At least one payment profile must remain available." | It is the only profile. | Create another profile. |
| "The current default profile cannot be unchecked directly. …" | "Use as default profile" was unticked on the default profile. | Make another profile the default. |
| "The Stripe payment method could not be prepared." | Stripe could not be reached. | Close the dialog and open it again later. |
| "The payment method could not be saved." | Stripe or LeoFlex did not accept the card. | Check the card details and try again; if the error persists, use another card. |
| The card form does not appear, "Save payment method" stays grey | The browser could not load Stripe, for example because of a script blocker. | Turn the blocker off for app.leoflex.io and open the dialog again. |

## What this function does not do

- Show invoices: see [Invoices](invoices.md).
- Change the billing address of a past month: changes apply to future invoices.
- Offer payment methods other than the credit card.

## Related pages

- [Invoices](invoices.md) – the monthly invoices per billing profile
- [Activate and manage modules](modules.md) – which profile pays for a module
