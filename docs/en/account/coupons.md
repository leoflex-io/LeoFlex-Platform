---
title: Coupons
summary: Redeem a coupon code when activating a module or store an account coupon through the sign-up link; what the coupon does and where it shows afterwards.
description: "Coupons in LeoFlex: redeem a code when activating a module, store an account coupon through the sign-up link, discount, duration and where it shows."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Coupons

A coupon lowers a module's monthly price by a percentage or a fixed amount, for a number of billed months or with no
end date. LeoFlex knows two kinds:

| Kind | How it gets into the account | What it applies to |
| --- | --- | --- |
| Coupon of the booking | The code is entered in the "Coupon code" field when a module is activated. | The module it is redeemed with. |
| Account coupon | Through the sign-up link with a coupon, at the first sign-in. | All modules of the account, including those activated later; a coupon can be limited to certain modules. No code needed. |

An account holds at most one account coupon.

## Requirements

- Account administrator in apaleo.
- A coupon code from LeoFlex in the format `XXXXX-XXXXX-XXXXX-XXXXX` (letters and digits).

## Redeem a coupon code at activation

1. Open the module assistant and choose module, plan and hotels, see
   [Activate and manage modules](modules.md).
2. Under "Billing and coupon", enter the code in "Coupon code" (frame 1). The field sets capitals and hyphens itself.
3. As soon as the code is complete, LeoFlex checks it ("Checking the coupon …").
4. If the coupon applies, its card appears below (frame 2) and the pricing summary deducts the discount (frame 3).
   "Discount runs" states until when (frame 4).
5. Complete the activation as usual.

![The module assistant with the coupon code WINTE-RSTAR-T2026-ALPEN. Frame 1 marks the "Coupon code" field, frame 2 the green card "Winter start" with discount 20 % off the module price, applies to all modules, runs 3 months until 03/31/2027, redeemable until 01/31/2027, frame 3 the line "Coupon “Winter start” (−20 %)" with −€35.00 in the pricing summary, frame 4 "Discount runs until 03/31/2027".](bilder/coupon-applied.png)

| Item on the card | Meaning |
| --- | --- |
| Discount | A percentage off the module price, or an amount per month. |
| Applies to | The modules the coupon applies to, or "all modules". |
| Runs | How many billed months the discount runs, or "for as long as the module is active", or "in the first billed month". |
| Redeemable | Until when the code can be redeemed. |

The duration counts from the first real invoice. The trial period is free of charge and does not count.

### When the coupon does not apply

If the code does not apply, the reason appears in red below the field; the pricing summary calculates without
discount.

![The "Coupon code" field with HERBS-TAKTI-ON202-6ABCD, outlined in red, below it "All places of this coupon have been taken." Frame 1 marks field and message.](bilder/coupon-rejected.png)

| Message | Cause |
| --- | --- |
| "Please complete the coupon code in the format XXXXX-XXXXX-XXXXX-XXXXX." | The code is incomplete. While it is incomplete, the module cannot be activated; complete the code or clear the field. |
| "The coupon code is invalid or cannot be used for this quote." | The code does not exist, or it does not fit this order. |
| "This coupon is no longer active." | LeoFlex has ended the coupon. |
| "This coupon is for another account." | The coupon is bound to another account. |
| "This coupon does not apply to this module." | It applies only to other modules. |
| "This coupon is not valid yet." / "This coupon has expired." | The redemption period has not begun yet or is over. |
| "All places of this coupon have been taken." | The coupon is limited to a number of accounts, and it is reached. |
| "Your account has already redeemed this coupon." | Each coupon applies once per account. |
| "Your account already holds another account coupon." | An account holds at most one account coupon. |
| "Your account's coupon already applies to this module." | The account coupon applies already; no second discount is added. |
| "This coupon is redeemed when you activate a module." | The code is a coupon of the booking, not an account coupon. |

With a refused code the module can still be activated, then without discount.

## Account coupon through the sign-up link

A LeoFlex sign-up link can carry a coupon (for example "create account" on the website with a coupon). LeoFlex keeps
the code when the link is opened and removes it from the address.

1. Open the link and sign in with the apaleo account.
2. Complete the [onboarding](../getting-started/onboarding.md): accept the contract, decide on conversion
   measurement.
3. In the dashboard, LeoFlex stores the coupon in the account and shows the "Coupon stored in your account" dialog.
4. "Got it" closes it; "Go to modules" opens the "Modules" page.

![The "Coupon stored in your account" dialog: your coupon "Welcome discount" is now stored in your account and applies to all modules, including modules activated later; discount 10 % off every monthly invoice, duration no end date, starts with a module's first invoice; below it "Go to modules" and "Got it".](bilder/coupon-account-link.png)

The code is kept only in this browser tab until the account exists. If you close the tab before, open the link again.
If LeoFlex cannot store the coupon, the dialog reads "Coupon not stored" and gives the reason from the table above, or
"This coupon code does not exist."

### The account coupon in the module assistant

If the account holds an account coupon that applies to the chosen module, the module assistant applies it without a
code. Instead of the "Coupon code" field, the card shows "Account coupon – stored in your account and applied
automatically" (frame 1); the pricing summary deducts the discount (frame 2).

![The module assistant with the card "Welcome discount – Account coupon – stored in your account and applied automatically", discount 10 % off the module price, applies to all modules, runs for as long as the module is active (frame 1), and the line "Coupon “Welcome discount” (−10 %)" with −€17.50 in the pricing summary (frame 2).](bilder/coupon-account-checkout.png)

## Where the coupon shows afterwards

| Place | Shown |
| --- | --- |
| "Modules" page, "Billing" column | A green label with the discount, for example "−10 %". Hovering shows name and duration, for example "Coupon “Welcome discount”, no end date", and for a later start "from the December 2026 invoice". |
| The module's "Billing details" | The coupon with its kind ("Account coupon" or "Coupon of the booking"), start, duration and standing ("Running", "Starts", "Ended"); the deduction line in the months. |
| [Invoices](invoices.md) | The invoice contains the deduction. |

![The "Billing details · Channel Manager" dialog with the account coupon. Frame 1 marks "Welcome discount · 10 %" with "Account coupon · from the December 2026 invoice · no end date" and the standing "Starts", frame 2 the deduction line "Coupon “Welcome discount” −10 %" in the next invoice, December 2026.](bilder/coupon-billing-details.png)

## What this function does not do

- Redeem a coupon code later for a running module: a coupon of the booking is entered at activation, and a plan change
  has no "Coupon code" field. Only an account coupon also applies to modules that already run.
- Combine two discounts: if the account coupon applies, the module takes no further coupon.
- Extend the trial period: a coupon lowers the price, not the length of the trial.

## Related pages

- [Activate and manage modules](modules.md) – the module assistant step by step
- [Invoices](invoices.md) – the monthly invoices with the deduction
