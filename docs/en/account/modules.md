---
title: Activate and manage modules
summary: Book a module in the module assistant – plan, hotels, billing profile, coupon, confirmations –, then change the plan, pause, cancel and read the columns of the module list.
description: "Book modules in LeoFlex: the module assistant with plan, hotels, billing profile and coupon, trial period, billing, then change the plan, pause and cancel."
audience: users
area: frontend
language: en
updated: 2026-12-14
---

# Activate and manage modules

A module is booked in the **module assistant**: choose the module, the plan, the hotels, the billing profile, a coupon
code if you have one, three confirmations, "Activate module". The module then appears on the "Modules" page, where
the plan is changed and the module is paused or cancelled.

## Requirements

- Account administrator in apaleo. Other users see neither the "Modules" page nor the module assistant.
- A [billing profile](billing-profiles.md). The onboarding creates the first one.
- The hotel is known to LeoFlex, see [Hotels](hotels.md).
- Guest registration can only be activated for hotels in Austria, Germany or Switzerland.

## Where the module assistant starts

| Starting point | Button | When |
| --- | --- | --- |
| Account › "Dashboard" | "Activate new module" | As long as the account has no module yet. The "Modules" page appears in the navigation only with the first module. |
| Account › "Modules" | "New module" | For further modules and further hotels. |
| Hotel › "Modules" | "New module" | For a module in this hotel only, see [Activate in a hotel](#activate-in-a-hotel). |

## Activate a module

The example books the Channel Manager for both hotels of the account.

### 1. Choose the module

1. Click "Activate new module" or "New module". The module assistant shows the catalog "Discover our modules".
2. If needed, click "Details" (frame 1): the group description appears first. Each variant shows its description from
   module administration and its current plan price. Where a minimum fee applies, it is listed separately next to
   the price. The price is still shown if a variant has no description.
3. Click "Select" on the module you want (frame 2).

![The module assistant with the catalog: cards for Automatic Room Assignment, Channel Manager, Guest registration, Messaging and Smart Locks, each with "Details" and "Select". Frame 1 marks "Details", frame 2 "Select" on the Channel Manager.](bilder/modules-catalog.png)

Each card shows the module's name and its lowest unit price with its unit, for example "from €2.50 net / room". How
the price is calculated is shown by "Details" and the next step. A card with "Active" already runs in the
account. "Not available" over a card states the reason, for example "Guest Registration is currently only available
for hotels in Austria, Germany, or Switzerland."

![The "Channel Manager" dialog with the module's description and the plans Basic and Communication, each with description, price per room and minimum fee, below it "Select".](bilder/modules-details.png)

### 2. Plan and hotels

![The module assistant for the Channel Manager. Frame 1 marks the "Plan" section with the plans Basic (selected) and Communication, frame 2 the "Hotels" section with "Alpenblick Innsbruck" and "Alpenblick Salzburg" in the "Choose properties" field, frame 3 the "Pricing summary" with both hotels, net subtotal, 20 % tax and gross total.](bilder/checkout-plan-hotels.png)

1. Under "Plan" (frame 1), click the plan. The card shows the net price per unit and the minimum fee; the "i" icon
   opens the details.
2. Under "Hotels" (frame 2), tick the hotels the module should apply to in the "Choose properties" field.
3. The "Pricing summary" (frame 3) follows along: one line per hotel, the totals below.

What appears under "Hotels" depends on the module:

| Module | Shown under "Hotels" |
| --- | --- |
| Channel Manager, Room Assignment, Guest registration, Smart Locks | The "Choose properties" field: one or more hotels. |
| Messaging Basic | "Applies to the whole account – one price for all hotels." |
| Messaging AI Concierge | "Applies to all … hotels of the account – priced by the rooms of all hotels." |
| any module, booked in a hotel | "For" and the hotel's name. |

### 3. Billing profile and coupon

![The module assistant, further down. Frame 1 marks the "Billing profile" field with "Alpenblick Hotels GmbH - buchhaltung@example.com", frame 2 the "Coupon code" field, frame 3 the "Confirm" section with three ticked boxes and "Open contract", frame 4 "Trial period ends 12/27/2026" and "First billing date 01/05/2027", frame 5 the "Activate module" button.](bilder/checkout-billing-confirm.png)

1. Under "Billing and coupon", choose the profile the module is billed to in the "Billing profile" field (frame 1).
   The default profile is preselected.
2. If you have a coupon code, enter it in "Coupon code" (frame 2). See [Coupons](coupons.md).

If the billing address is outside Austria and the billing profile has no VAT ID, the note "No VAT ID is stored. With
a VAT ID, businesses in the EU pay no VAT (reverse charge)." appears. Add the VAT ID in the
[billing profile](billing-profiles.md).

### 4. Confirm and activate

1. Under "Confirm" (frame 3), tick all three boxes:
   - "I confirm the shown pricing, the selected properties, and the 30-day trial period."
   - "I agree to the monthly billing and the charge on the 5th of each month."
   - "I confirm the LeoFlex platform contract (version …) including the data processing agreement and its annexes."
     "Open contract" shows the contract text.
2. Check the dates below the pricing summary (frame 4).
3. Click "Activate module" (frame 5).

"Activate module" can only be clicked once a plan, at least one hotel (for hotel modules) and a billing profile are
chosen, a started coupon code is complete, the pricing summary is calculated and all three boxes are ticked. A note
above the dates names what is still missing, for example "Please confirm the displayed pricing and target selection."

Every plan that reaches apaleo has its own apaleo app. It must be connected and reach every hotel the module is booked
for. If it is not connected yet or misses a hotel, the pricing summary shows "apaleo approval required", naming a
missing hotel (frame 1), and the button reads "Next step" (frame 2). It opens apaleo: confirm the app there and choose
the named hotel or all hotels. If the app is connected and reaches all chosen hotels, the step is skipped.

![The module assistant for the Channel Manager with Alpenblick Innsbruck and Alpenblick Salzburg. Frame 1 marks the note "apaleo approval required" in the pricing summary: the apaleo app of this plan has no approval for Alpenblick Salzburg yet. Frame 2 marks the "Next step" button.](bilder/checkout-apaleo-hotel.png)

Back in the dashboard, LeoFlex checks once more that the app reaches every booked hotel, for a new module as for a
further hotel, and then completes the activation on its own. If the hotel was not chosen in apaleo or is not active
there, nothing is activated, not even for the other hotels. The assistant opens again with "Activation could not be
completed", the details you chose and the note naming the missing hotel. "Next step" opens apaleo again until the
hotel is chosen. If the activation fails for another reason, the assistant names that reason.

### Result

![The "Module was activated" dialog: the Channel Manager module was activated for several hotels, below it the "Select hotel" field with "ALPB-INN – Alpenblick Innsbruck" and the buttons "Close" and "Open settings".](bilder/modules-activated.png)

After an activation from the dashboard or from a hotel, "Module was activated" opens. "Open settings" opens the
module's settings; with several hotels, first choose the hotel in "Select hotel". From the account's "Modules" page,
LeoFlex reports "The module change was applied and is now ready for the dashboard." at the bottom.

The module then appears on the "Modules" page, and the navigation shows its pages. Each module's own chapter describes
how to set it up.

## Trial period and billing

| Item | Rule |
| --- | --- |
| Trial period | The pricing summary shows its end under "Trial period ends". The trial period costs nothing. LeoFlex grants it once per account and module; a module booked again has no new trial period. |
| First billing | "First billing date": the first 5th of a month after the end of the trial period. |
| Charge | Monthly, on the 5th. |
| Prices | Net. The pricing summary shows the tax of the billing profile: "20% Tax (AT)", "0% Tax (Reverse Charge)" or "0% Tax (Non-EU)". |
| Smart Locks | The price follows the number of connected locks, which is counted continuously; the minimum fee always applies. The assistant says so in the yellow note below the pricing summary. |
| Messaging AI Concierge | The price follows the rooms of all hotels of the account in apaleo, which are counted continuously; the minimum fee per account always applies. If the rooms stay below it, the pricing summary shows "… rooms · minimum fee …". |

The module assistant shows the current prices. The pictures on this page show examples.

## The "Modules" page

1. In the "Account" context, click "Modules" in the navigation.

![The "Modules" page with six modules: Messaging for the account, Automatic Room Assignment, Channel Manager, Guest registration and Smart Locks for Alpenblick Innsbruck, Channel Manager for Alpenblick Salzburg. Frame 1 marks "New module", frame 2 search and "Filter", frame 3 the arrow at the left of the first row, frame 4 "Billed", frame 5 the switch in the "Status" column.](bilder/modules-overview.png)

| No. | Element | Purpose |
| --- | --- | --- |
| 1 | New module | Opens the module assistant. |
| 2 | Search modules, Filter | Searches module and hotel names or codes; "Filter" shows only active or inactive modules or one hotel. |
| 3 | Arrow | Expands the columns that are hidden in a narrow window. |
| 4 | Billing | Whether the module is in its trial period or billed. |
| 5 | Status | Switches the module off temporarily and on again, see [Pause](#pause). |

![The expanded row of the Automatic Room Assignment: billing basis Rooms, quantity 42, active since Oct 1, 2026.](bilder/modules-row-detail.png)

### The columns

| Column | Meaning |
| --- | --- |
| Name | The module, below it its identifier with the plan, for example `channel-manager.communication`. "Cancelling …" appears here while a cancellation runs. |
| Hotel | The hotel with its code. "Account" stands for modules that apply to the whole account (Messaging). |
| Billing basis | What the price is calculated by: "Rooms" (the hotel's rooms in apaleo, for the AI Concierge the rooms of all hotels of the account; counted continuously), "Properties" (active hotels of the account), "Smart locks" (connected locks), "Units" or "Fixed price". |
| Quantity | The last counted quantity of the billing basis, for example 42 rooms. "–" as long as nothing is counted. |
| Monthly amount | Quantity times unit price, at least the minimum fee; for "Fixed price" the fixed price. Net, without coupon. |
| Active since | The day of activation. |
| Billing | "Free trial" during the trial period (hovering shows its end), otherwise "Billed". A green label such as "−10 %" shows a coupon, see [Coupons](coupons.md). |
| Billing profile | The profile the module is billed to. The column appears only with two or more billing profiles. |
| Status | The switch: on = active, off = paused. |

In a narrow window, "Billing basis", "Quantity", "Active since" and "Billing profile" are in the expanded row (arrow
at the left).

### The menu of a row

The three dots at the right of a row open the module's menu.

![The open menu in the Channel Manager row for Alpenblick Innsbruck with "Settings", "Billing details", "Change plan" and "Cancel module".](bilder/modules-row-menu.png)

| Entry | Purpose | When present |
| --- | --- | --- |
| Settings | Opens the module's settings. | Active module with settings. |
| Billing details | Shows how the module is billed month by month. | Always. |
| Change plan | Opens the module assistant for a plan change. | Active module with more than one plan. |
| Change billing profile | Bills the module to another profile from the next invoice on. | With two or more billing profiles. |
| Cancel module | Cancels the module permanently. | Always. |

## Change the plan

1. Click the three dots in the module's row, then "Change plan".
2. Under "Plan", click the new plan (frame 1). The running plan is grey and cannot be chosen.
3. Under "Hotels" (frame 2), the module's hotel is shown.
4. Under "Confirm", tick all three boxes: the plan change, the day-accurate billing and the contract.
5. Click "Apply plan change" (frame 4).

![The module assistant during a plan change of the Channel Manager for Alpenblick Innsbruck. Frame 1 marks "Plan" with Basic selected and Communication grey, frame 2 "For Alpenblick Innsbruck", frame 3 "Effective from 11/27/2026", frame 4 "Apply plan change".](bilder/modules-plan-change.png)

| Item | Rule |
| --- | --- |
| Effective from | Immediately (frame 3). |
| Billing | Day-accurate and prorated until the next monthly billing. |
| Trial period | A plan change starts no new trial period. If the trial period still runs, the module keeps its end. |
| Coupon | There is no "Coupon code" field for a plan change. |
| Hotels | A plan change applies to one hotel. For several hotels, change each hotel separately. |

A plan change can also be started from the catalog: in a hotel's context, the card of a running module shows "Change
plan".

## Pause

Pausing switches a module off temporarily without cancelling it.

1. Click the switch in the "Status" column of the module's row.
2. In the "Temporarily deactivate module" dialog, click "Temporarily deactivate".

![The "Temporarily deactivate module" dialog: the module Automatic Room Assignment · Plus stays installed and keeps its settings and webhooks, but it will stop processing inbound events until it is reactivated. Below it "Cancel" and "Temporarily deactivate".](bilder/modules-suspend.png)

The paused module keeps its settings and webhooks but processes no inbound events from apaleo while it is paused.
Click the switch again to resume the module; LeoFlex reports "The module was reactivated."

A paused module is still billed. To stop paying, cancel the module.

## Cancel

Cancelling removes the module permanently. It is confirmed with a code from an email.

1. Click the three dots in the module's row, then "Cancel module".
2. The "Permanently cancel module" dialog states what the cancellation does. Click "Permanently cancel".
3. The "Confirm cancellation" dialog asks once more. Click "Request code". LeoFlex sends a six-digit code to the
   email address of the signed-in user.
4. Enter the code and click "Permanently cancel".

![The "Permanently cancel module" dialog for Channel Manager · Basic with the warning that all connected portals are disconnected and the apaleo synchronization stops, below it "Cancel" and "Permanently cancel".](bilder/modules-cancel.png)

![The "Confirm cancellation" dialog: a six-digit code was sent to l***.m***@example.com; six fields for the code, "Valid for another …", "Did not receive a code?" with the waiting time for a new code, below it "Cancel" and "Permanently cancel".](bilder/modules-cancel-code.png)

How long the code is valid is shown below the fields. After a waiting time, "Request a new code" appears under "Did
not receive a code?".

### What a cancellation does

| Module | Consequence |
| --- | --- |
| Channel Manager | All connected portals (for example Booking.com, Airbnb) are disconnected and the apaleo synchronization stops. |
| Smart Locks | All smart lock connections are disconnected and the LeoFlex-managed access codes are removed from the locks. |
| Messaging | Every connection is disconnected; all conversations, messages, media and AI data are deleted. Within 30 days, LeoFlex support can undo the cancellation together with its data on request; after that the data, every attachment included, is erased for good. |

### Result

LeoFlex reports "The cancellation was confirmed and is now being completed in the background." Until then the module
is shown faded with "Cancelling …" in the list; switch and menu are locked. Once the cancellation is complete, the row
disappears. LeoFlex credits days billed in advance on a pro-rata basis; the rules are in the
[contract](contract.md), § 3.

## Billing details

"Billing details" in a row's menu shows how the module is billed.

![The "Billing details · Channel Manager" dialog: hotel Alpenblick Innsbruck (ALPB-INN), price €147.00 · Rooms, billing profile Alpenblick Hotels GmbH, active since Oct 1, 2026, free trial none, first invoice October 2026; "No coupon applies to this module."; under "Month by month" December 2026 as "Next invoice", November and October 2026 with invoice number.](bilder/modules-billing-details.png)

| Item | Meaning |
| --- | --- |
| Hotel | The module's hotel; "Whole account" for account modules. |
| Price | The monthly amount and the billing basis. |
| Billing profile | The profile the module is billed to. |
| Active since | The day of activation. |
| Free trial | From–to of the trial period, or "none". |
| First invoice | The first month that is invoiced. |
| Coupon | The module's coupon with its duration, or "No coupon applies to this module." |
| Month by month | The next invoice as a preview ("Next invoice"), below it the invoices of the last twelve months with their lines. |

The preview uses today's data. Counted quantities, cancellations and plan changes before the invoice change the
amount.

## Change a module's billing profile

The "Change billing profile" entry appears with two or more billing profiles.

1. Click the three dots in the module's row, then "Change billing profile".
2. Choose the new profile in the "Billing profile" field and click "Apply".

The change applies from the next invoice on; invoices already issued stay as they are, an agreed coupon is kept.

## Activate in a hotel

Every hotel has its own "Modules" page with the modules of this property.

1. Choose the hotel in the "Context" field (frame 1).
2. Click "Modules" in the navigation.
3. Click "New module" (frame 2). The catalog shows only modules that are booked per hotel; Messaging applies to the
   whole account and is booked in the "Account" context.
4. Click "Select" on the module and go through the steps as above. Under "Hotels" it says "For" and the hotel's name
   (frame 1 in the second picture), the pricing summary has one line (frame 2).

![The "Modules" page in the "Alpenblick Salzburg" context with the Channel Manager Basic. Frame 1 marks the "Context" field, frame 2 "New module".](bilder/hotel-modules.png)

![The module assistant for the Automatic Room Assignment in the hotel Alpenblick Salzburg. Frame 1 marks "For Alpenblick Salzburg" under "Hotels", frame 2 the hotel's line in the pricing summary.](bilder/hotel-checkout.png)

The list in a hotel has the same columns and the same menu as in the account, without the "Hotel" column. If the hotel
is archived in apaleo, the page offers no buttons.

## Common errors

| Message or state | Cause | Remedy |
| --- | --- | --- |
| "Activate module" stays grey | Something is missing: hotel, billing profile, a box under "Confirm", or the coupon code is incomplete. Below the price summary it says what is missing. | Add what it names. |
| "Activate module" stays grey although everything is filled in | LeoFlex could not calculate the quote; below the price summary it states the reason. | Remove the reason it names. If it persists, [send a support request](../help/support-request.md). |
| "Not available" on the Guest registration card | No hotel of the account is in Austria, Germany or Switzerland. | Check the hotel's address in apaleo. |
| "Activation could not be completed" | The activation failed after the approval in apaleo. | Check the details in the assistant and click "Activate module" again. |
| "apaleo approval required" in the assistant | The plan's apaleo app does not reach a booked hotel: it was not chosen in apaleo, or it is not active there. | Click "Next step" and choose the named hotel or all hotels in apaleo. Activate a hotel that is not active in apaleo there first. |
| "The apaleo approval does not cover this booking yet, so nothing was activated. …" | After the return from apaleo, the plan's app was not connected, or it lacked the approval for a booked hotel. | Click "Next step" and approve in apaleo, choosing the hotel the note names, or see [apaleo permissions](apaleo-permissions.md). |
| "The module could not be temporarily deactivated." / "The module could not be reactivated." | The change was not saved. | Reload the page and try again; if the error persists, [send a support request](../help/support-request.md). |
| "The code has expired. Request a new code." | The code is no longer valid. | Click "Request a new code". |
| The "Modules" page is missing from the navigation | The user is not an account administrator, or the account has no module yet. | Book the first module with "Activate new module" on the dashboard. |

## What this function does not do

- Set up the module: portals, locks, mailboxes and so on are connected in the module's settings, see the module's
  chapter.
- Exempt a paused module from billing: pausing is not a cancellation.
- Undo a cancellation: this is not possible in the dashboard; for Messaging within 30 days through
  [support](../help/support-request.md).

## Related pages

- [Coupons](coupons.md) – a discount at activation or for the whole account
- [Billing profiles](billing-profiles.md) – where the invoice goes and how it is paid
- [Invoices](invoices.md) – the modules' monthly invoices
- [Contract](contract.md) – the contract every activation confirms
