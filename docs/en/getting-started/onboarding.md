---
title: Onboarding
summary: Set up the LeoFlex account once – accept the platform contract, store contact person, billing address and credit card, complete; then activate the first module.
description: "Onboarding in LeoFlex: accept the platform contract, confirm contact person and billing address, store a credit card, then activate the first module."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Onboarding

The onboarding creates the LeoFlex account of an apaleo account. It runs once, at the first sign-in, and takes a few
minutes: accept the contract, confirm contact person and billing address, store a credit card. The account costs
nothing; only an activated module is billed.

## Requirements

- Signed in as an **account administrator** in apaleo, see [Sign in](sign-in.md).
- The apaleo account has at least one hotel.
- The company's billing details and a credit card are at hand.
- The person is authorized to represent the company in a contract.

All requirements at a glance: [Requirements](requirements.md).

## Sequence

| Step | Content |
| --- | --- |
| Platform contract | Read and accept the contract. It lies over the form until it is accepted. |
| 1 Welcome | Shows the signed-in apaleo account. |
| 2 Account | Confirm the contact person. |
| 3 Billing address | Company, address and billing email for the LeoFlex invoices. |
| 4 Payment | Store the credit card with Stripe, optionally consent to conversion measurement. |
| 5 Done | Confirmation, on to the dashboard. |

The values come prefilled from apaleo. The bar at the top shows the progress: a check mark for completed steps, a pencil
for the open one. Click a completed step there to change it.

## Accept the platform contract

After the first sign-in, LeoFlex opens the onboarding and above it the dialog "LeoFlex platform contract". It contains
the platform contract and the data processing agreement, in German only, also in the English interface. The dialog
cannot be closed; without an accepted contract nothing goes further.

1. Read the contract to the end. Until then, the hint "Read the contract to the end, then you can confirm and accept it."
   stands above the buttons. On the left, the table of contents jumps to every section.
2. Check "I have read the contract and accept it." (frame 1).
3. Check "I am authorised to represent the company in this contract." (frame 2).
4. Click "Accept" (frame 3).

![The dialog "LeoFlex platform contract", read to the end: the table of contents on the left, the contract text on the right. Frames 1 and 2 mark the two checked confirmations, frame 3 the "Accept" button. Next to it "Download" and "Print".](bilder/onboarding-contract.png)

"Download" saves the contract as a PDF, "Print" prints the contract text. Both also work before accepting. The acceptance
is stored when the onboarding is completed, with the person's name and email address, the date and the version. Later
the contract is under Account › Contract, see [Contract](../account/contract.md).

## Step 1 – Welcome

![The "Welcome" step: "You are signed in with your apaleo account ALPB", below it the three points account, billing address and payment method. Frame 1 marks "Start onboarding", frame 2 the language selector "English" below the card.](bilder/onboarding-welcome.png)

1. Check that the code of the apaleo account is right, here `ALPB`.
2. Click "Start onboarding" (frame 1).

The language selector below the card (frame 2) switches the onboarding between German and English. The choice is stored
as the user's language when the onboarding is completed and then applies to the dashboard and the notifications.

## Step 2 – Account

![The "Account" step with the hint "Signed in with the apaleo account ALPB (lena.moser@example.com)". Frame 1 marks the locked "apaleo account" field with ALPB, frame 2 the fields "Salutation" (Ms), "First name" (Lena) and "Last name" (Moser), frame 3 the "Next" button.](bilder/onboarding-account.png)

1. Check the contact person (frame 2).
2. Click "Next" (frame 3).

| Field | Required | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| apaleo account | – | cannot be changed | code of the apaleo account | The apaleo account LeoFlex is set up for (frame 1). |
| Salutation | no | "Prefer not to say", "Ms", "Mr", "Dr.", "Prof.", "Other" | from apaleo | Salutation in letters to the contact person. |
| First name | yes | text | from apaleo | First name of the contact person. |
| Last name | yes | text | from apaleo | Last name of the contact person. |

The contact person receives important messages about the account. The signed-in user is prefilled; change the name here
for the management or the accounting department.

## Step 3 – Billing address

![The "Billing address" step. Frame 1 marks "Company name" (Alpenblick Hotels GmbH), frame 2 the address with "Country" (Austria), "Postal code" (6020), "City" (Innsbruck), "Street" (Maria-Theresien-Straße) and "House number" (1), frame 3 "VAT ID / Tax ID" (ATU12345678) and "Department", frame 4 "Billing email", frame 5 "Next".](bilder/onboarding-billing.png)

1. Check the company name (frame 1).
2. Check the address (frame 2): first "Country", then "Postal code". For supported countries LeoFlex then suggests the
   city and, from two letters on, the street. A changed postal code clears the "City" field.
3. Optionally enter the VAT ID and a department (frame 3).
4. Check the billing email (frame 4).
5. Click "Next" (frame 5). LeoFlex checks the details and prepares the payment.

| Field | Required | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| Company name | yes | text | from apaleo | Invoice recipient as it appears on the invoice. |
| Country | yes | list of countries | from apaleo | Country of the billing address. |
| Postal code | yes | text | from apaleo | Postal code. |
| City | yes | text or suggestion | from apaleo | City of the billing address. |
| Street | yes | text or suggestion | from apaleo | Street without house number. |
| House number | yes | text, e.g. `12/3/7` | from apaleo | House number with staircase and door where needed. |
| VAT ID / Tax ID | no | e.g. `ATU12345678` | from apaleo | The company's VAT identification number. |
| Department | no | text | empty | Added to the address, for example "Accounting". |
| Billing email | yes | email address | the user's email | Recipient of the LeoFlex invoices. Tip: a shared address of the accounting department, e.g. `buchhaltung@example.com`, rather than a personal one. |

The details become the account's first billing profile. Further profiles are created under
[Billing profiles](../account/billing-profiles.md).

## Step 4 – Payment

![The "Payment" step: at the top "Payment method" with the summary of the billing address. Frame 1 marks Stripe's card form with the choice "Card" or "Google Pay", "Secure, fast checkout with Link", "Card number", "Expiration date", "Security code" and "Country" (Austria). Frame 2 marks the consent "I consent to conversion measurement (revocable at any time)" with "Show details", frame 3 "Complete onboarding".](bilder/onboarding-payment.png)

1. Check the "Billing address" summary. The pencil on the right ("Edit billing address") leads back to step 3.
2. Enter the credit card in Stripe's form (frame 1): card number, expiration date, security code and country. The form
   belongs to Stripe; the card details go directly to Stripe, not to LeoFlex. Depending on the browser, Stripe also
   offers Google Pay. "Save my information for faster checkout" (Stripe's Link) is optional.
3. Optionally consent to conversion measurement (frame 2), see below.
4. Click "Complete onboarding" (frame 3). The button is active only once the card details are complete.

Storing the card does not charge it. If the bank asks for a confirmation, for example in the bank's app, Stripe opens it
in this step.

### Conversion measurement

The consent is voluntary and changes nothing about the onboarding. With it, LeoFlex sends two pseudonymous events to
Google so that LeoFlex can evaluate its advertising: without names, email addresses, guest or payment data and without
cookies.

| Action | Effect |
| --- | --- |
| Box checked | Consent given. |
| Box empty | No decision. The dashboard asks again later. |
| "Show details", then "I do not consent" | Explicitly declined. The dashboard does not ask again. |
| "Show details", then "I consent" | Consent given. |

Revoke or give it later: [Privacy & Tracking](../account/privacy-tracking.md).

## Step 5 – Done

![The "Done" step with a green check mark and "Onboarding complete. Your LeoFlex account is set up." Frame 1 marks the "Go to dashboard" button.](bilder/onboarding-done.png)

Click "Go to dashboard" (frame 1).

## Result

- The LeoFlex account is created and the platform contract accepted.
- LeoFlex has taken over all hotels of the apaleo account; they are listed under [Hotels](../account/hotels.md).
- The first billing profile with the credit card is stored.
- The user is an account administrator in LeoFlex, as in apaleo. All other users of the apaleo account can sign in from
  now on.

## What comes next

The dashboard is empty at first: "No modules active yet".

![The dashboard in the "Account" context without modules: "No modules active yet". Frame 1 marks the "Activate new module" button; the same button is at the top right.](bilder/dashboard-no-modules.png)

1. Click "Activate new module" (frame 1).
2. Choose module and plan and activate it, as described in [Activate and manage modules](../account/modules.md).
3. Set up the module; every module has its own chapter for that.
4. Place the module's widgets on the dashboard, see [The dashboard](dashboard.md).

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "The onboarding session could not be restored" | The onboarding was left untouched for more than 30 minutes or is older than 4 hours (`E114`). | Click "Restart onboarding" and sign in at apaleo again. The fields then come from apaleo again; enter your own changes anew. |
| "Select at least one apaleo property for onboarding." | The apaleo account has no hotel the user can access. | Create the hotel in apaleo or grant access, then restart the onboarding. |
| "Company name is required.", "Postal code is required." etc. | A required field is empty. | Fill in the field; "Next" stays gray until then. |
| "Please enter a valid email address." | The billing email has no valid format. | Correct the address, e.g. `buchhaltung@example.com`. |
| A message from Stripe in the card form, for example about the card number | Stripe declined the card or the bank's confirmation is missing. | Check the details or use another card. If it is declined without a reason, the bank can help. |
| "A new version of the contract has been published meanwhile. Please read and accept it." | A new version of the contract was published during the onboarding. | Read and accept the new version, then click "Complete onboarding" again. |
| "This account is suspended." | LeoFlex has locked the account (`E107`). | Write to `support@leoflex.io`. |
| "Sign-in failed" with `E115` | The user is not an account administrator in apaleo. | Have an account administrator run the onboarding, see [Sign in](sign-in.md). |

If the page reloads, the browser keeps the entries of steps 2 and 3. The contract appears again and is accepted once
more. From step 4, a reload leads back to step 3; the card details are entered again.

## What this function does not do

- Activate a module or bill anything: the onboarding only creates the account.
- Select hotels: LeoFlex takes over all hotels of the apaleo account. New hotels from apaleo are added under
  [Hotels](../account/hotels.md).
- Run a second time: once the account is set up, every sign-in leads to the dashboard. Billing details and payment
  method are changed afterwards under [Billing profiles](../account/billing-profiles.md).

## Related pages

- [Requirements](requirements.md) – what has to be in place before the onboarding
- [Activate and manage modules](../account/modules.md) – the next step
- [Contract](../account/contract.md) – the accepted contract and new versions
- [Billing profiles](../account/billing-profiles.md) – change billing addresses and payment methods
- [Send a support request](../help/support-request.md) – help with questions about the setup, also at `support@leoflex.io`
