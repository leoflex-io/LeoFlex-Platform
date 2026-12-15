---
title: Set up guest registration
summary: Set up a hotel's registration provider – feratel, Neuhold or myWinTOP –, municipality and operation number, credentials, registration number block, guest type and age, the mandatory fields of the field matrix, the colors and locking the settings.
description: "Set up guest registration: choose feratel, Neuhold or myWinTOP, municipality and operation number, credentials, number block, field matrix, colors, locking."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Set up guest registration

Before LeoFlex registers guests, the hotel needs a provider and the values under which the municipality or tourism
association knows it. The settings apply per hotel and have four tabs: "Provider", "Field matrix", "Colors" and
"apaleo integration". The "apaleo integration" tab is described on the page [In apaleo](apaleo-tab.md).

## Requirements

- The hotel has booked guest registration. Its country in apaleo is Austria, Germany or Switzerland.
- The user is an account administrator in apaleo.
- From the provider or the municipality or tourism association: municipality number and operation number; for
  Neuhold also username, password and the assigned registration number block; for myWinTOP the OrtID and HausID.

## Open the settings

1. In the navigation, choose the hotel as context, for example "Alpenblick Innsbruck".
2. Click "Settings" › "Guest registrations".

As long as no provider is saved, the page shows "Guest registration is active, but the configuration is still
incomplete." Until then LeoFlex registers nothing.

## Choose the provider

![The "Provider" tab with three notices at the top, below them frame 1 around the section "Provider" with the tiles "Feratel Deskline" (selected), "Neuhold Datensysteme GmbH" and "myWinTOP eMeldeschein" (grey, Germany only), frame 2 around the section "Feratel approval" with the switch "I confirm that the software LeoFlex (NEO Digital) / software code LFXDEMO has been registered with the municipality or tourism association (TVG)." switched on.](bilder/setup-feratel.png)

1. Open the "Provider" tab.
2. Under "Provider" (frame 1) click the provider's tile. Tiles that do not apply to the hotel's country are grey;
   the mouse pointer on them shows "This provider is not available for the hotel location …".
3. Fill in the provider's fields as described in the following sections.
4. Click "Save" at the top right.

When saving, LeoFlex checks the connection to the provider. If it works, "The guest-registration settings were
saved." appears. If it does not, a dialog opens with the answer, for example "Feratel connection failed"; nothing is
saved then.

Switching to another tile empties the fields of the previous provider. Clicking back on the saved provider restores
its values.

### Change the provider

The provider can only be changed while no registration of the last 14 days is open. Open means a registration with
"Basic data sent", "Pre-registration sent" or "Data outdated", and any with a registration number that is neither
"Registration completed" nor "Cancelled". Otherwise "Provider change not possible" appears. First complete or cancel
the open registrations, see [Guest registrations](status.md).

After the change every registration that is not completed loses the registration number of the old provider.

## Feratel Deskline

### Have the software approved

feratel accepts registrations only from software that the municipality or tourism association has registered for the
property. The yellow notice at the top of the page names LeoFlex's software name and software code; the picture shows
example values.

1. Tell the municipality or tourism association (TVG) that the property uses the software with the name and software
   code shown.
2. After the approval, under "Feratel approval" (frame 2) switch on "I confirm that the software … has been
   registered with the municipality or tourism association (TVG)."

Only then does the page show the other fields.

### Enter the values

![The sections of the feratel settings. Frame 1 marks "Registration data" with "Municipality number" 70199, "Operation number" 4711, the empty field "Operation number alphanumeric" and the switches "Data sharing for guest cards" (on) and "Enable signature form" (off), frame 2 "Registration number range" with 120001, 120246 and 125000, frame 3 "Guest type and age" with "P – Required", "F – Free", "from 15th birthday" and "Last synchronized with Feratel".](bilder/setup-feratel-values.png)

| Field | Required | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| Municipality number | yes | at most 11 characters | empty | The municipality's number in the registration system. |
| Operation number | yes, unless an alphanumeric one is entered | digits, at most 20 | empty | The property's number in the registration system. |
| Operation number alphanumeric | no | letters and digits, at most 10 | empty | For properties whose number contains letters. Once it is entered, "Operation number" is locked and sent as 0; and the other way round. |
| Data sharing for guest cards | no | on, off | off | Registers every guest with the consent that their data may be used for the region's guest card. “Print guest card” is available only if data sharing is enabled and there is a valid feratel registration or pre-registration. Printing the registration form and opening the signature form are independent of this setting. |
| Enable signature form | no | on, off | off | Offers "Open form" for every sent registration: feratel's form on which the guest signs. Must be enabled by the municipality or tourism association. |
| Registration number from, Next registration number, Registration number to | – | from feratel | – | The registration number block at feratel. Display only; LeoFlex retrieves it from feratel before every new registration. |
| Adult guest type | – | "P" Required, "N" Normal | from feratel | The guest type adults are registered with. Display only. |
| Child guest type | – | "F" Free, "K" Child | from feratel | The guest type children are registered with. Display only. |
| Adult from | – | from the 12th to the 19th birthday | from feratel | From this age a guest counts as an adult. Display only. |

Number range, guest type and age come from feratel when saving. Until the first successful save these sections are
grey. Afterwards "Last synchronized with Feratel: …" shows below; if the municipality or operation number changes,
they are retrieved anew with the next save.

With feratel a reservation can be pre-registered before arrival ("Pre-registration"), see
[Guest registrations](status.md).

## Neuhold Datensysteme GmbH

![The "Provider" tab with the provider "Neuhold Datensysteme GmbH" selected. Frame 1 marks "Registration data" with municipality number 70199 and operation number 4711, frame 2 "Connection" with the username "alpenblick-innsbruck" and the masked password, frame 3 "Registration number range" with "Registration number from" 5001, "Next registration number" 5248 and "Registration number to" 6000, frame 4 "Guest age" with "Adult from" "from 15th birthday".](bilder/setup-neuhold.png)

| Field | Required | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| Municipality number | yes | at most 11 characters | empty | The municipality's number. |
| Operation number | yes | digits, at most 20 | empty | The property's number. |
| Username | yes | text | empty | The property's access at Neuhold. |
| Password | yes, on the first save | text | empty | A stored password shows masked in the field and is only replaced when a new one is entered. |
| Registration number from | yes | whole number | empty | First number of the block the municipality or Neuhold assigned. |
| Next registration number | – | – | – | The number LeoFlex gives out next. LeoFlex counts it on itself; it cannot be entered. |
| Registration number to | yes | whole number, not lower than "from" | empty | Last number of the block. |
| Adult from | yes | from the 12th to the 19th birthday | from 16th birthday | From this age a guest counts as an adult. LeoFlex registers adults with "P", children with "F". |

When the block runs low, LeoFlex notifies at 100, 50, 25 and 5 free numbers ("Registration number block running
low"). A cancelled number is never given out again.

## myWinTOP eMeldeschein

For hotels in Germany.

| Field | Required | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| OrtID | yes | digits | empty | The town's ID at myWinTOP. |
| HausID | yes | digits | empty | The property's ID at myWinTOP. |
| Subsource | no | text | empty | Optional extra value per hotel, if myWinTOP prescribes one. |

When saving, LeoFlex takes over the guest classes and the town's mandatory data from myWinTOP; afterwards they show in
the field matrix as locked mandatory fields. myWinTOP has no registration number block: myWinTOP gives out the number.
If myWinTOP returns a registration form as PDF, it can be downloaded later under "Guest registrations".

## Field matrix

The field matrix decides which data a registration needs. If a mandatory value is missing, LeoFlex does not register
the reservation and shows "Data incomplete".

![The "Field matrix" tab. Frame 1 marks the notice on mandatory fields, frame 2 the columns "Primary guest", frame 3 the columns "Additional guests", each with "Domestic guest (Austria)" and "Foreign guest"; frame 4 the row "Last name", whose switches are locked. Below it the rows "Street", "House number", "Postal code", "City", "Country", "Birth date" and "Phone".](bilder/setup-field-matrix.png)

1. Open the "Field matrix" tab.
2. Switch each field on or off per column.
3. Click "Save" at the top right.

| Column | Applies to |
| --- | --- |
| Primary guest – Domestic guest (country) | the reservation's primary guest from the hotel's country |
| Primary guest – Foreign guest | the primary guest from another country |
| Additional guests – Domestic guest (country) | the other guests from the hotel's country |
| Additional guests – Foreign guest | the other guests from another country |

The fields are "Title", "First name", "Last name", "Street", "House number", "Postal code", "City", "Country", "Birth
date", "Phone", "Email", "Gender", "ID type", "ID number", "Issued on", "ID expiry date" and "Nationality".

LeoFlex loads the template of the country the hotel is in. A pale switch that cannot be changed is required by law or
by the provider, for example "Last name" in every column; it cannot be switched off.

> **Tip:** Switch on only what the municipality or provider really requires. Every additional mandatory field has to
> be completed by the front desk before check-in, in apaleo or in the guest registration tab.

## Colors

![The "Colors" tab with eight registration states, from "Registration completed" to "Ready". Frame 1 marks the color sample "Registration completed", frame 2 the color field next to it.](bilder/setup-colors.png)

The "Colors" tab sets the color of each registration state. The colors apply in the "Guest registrations" overview and
in the widgets.

1. Click the color field next to the registration state (frame 2).
2. Choose the color and click "OK". The color applies at once.

"Reset" restores LeoFlex's color; it is active only when a custom color is set. The tab has no "Save" and is not
affected by the lock.

## Lock the settings

A wrong change to the provider or the field matrix would send every following registration with a wrong number or
wrong data. Therefore these two tabs can be locked once everything is set up.

![The buttons at the top right: "Save" (grey, nothing changed) and "Lock settings".](bilder/setup-titlebar-detail.png)

1. Save everything.
2. Click "Lock settings" at the top right.

LeoFlex saves unsaved changes before locking. The message "The settings are locked." confirms it. Registrations keep
running; only changing is locked.

![Locked settings. Frame 1 marks the notice "These settings are locked and cannot be edited. …", frame 2 the button "Unlock".](bilder/setup-locked.png)

### Unlock

1. Click "Unlock" at the top right (frame 2).
2. In the dialog "Unlock guest-registration settings" click "Request code". LeoFlex sends a six-digit code to the
   signed-in user's e-mail address.
3. Enter the code under "One-time code" and click "Unlock now".

The settings stay unlocked until someone clicks "Lock settings" again. If no code arrives, the dialog offers "Request a
new code" after a short wait. An expired code or five wrong entries keep the settings locked.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "Please confirm first that the Feratel software has been registered with the municipality or tourism association (TVG)." | The switch under "Feratel approval" is off. | Obtain the approval, then switch it on. |
| "The connection to Feratel could not be established or confirmed. …" | Municipality or operation number is wrong, or the software is not approved yet. | Check both numbers; ask the municipality or tourism association whether LeoFlex's name and software code are registered. |
| Dialog "Neuhold connection failed" or "myWinTop connection failed" | The provider rejected the credentials or the OrtID and HausID. | Compare the values with the provider. |
| "Please complete all required fields." | A field with an asterisk is empty. | Fill in the field marked red. |
| "Please review the configured registration-number block." | "Registration number from" is missing or higher than "Registration number to". | Enter the block as it was assigned. |
| "… is not available for the hotel location …. Please choose a matching provider." | The chosen provider does not apply in the hotel's country. | Choose a provider of that country. If the country is wrong, correct it in apaleo. |
| "Provider change not possible" | There are open registrations of the last 14 days. | Complete or cancel open registrations, then change again. |
| "The guest-registration settings could not be loaded." | LeoFlex could not be reached. | Reload the page. |

## What this function does not do

- It does not create an access at the provider and does not apply for a registration number block.
- It does not check whether the mandatory fields entered match the municipality's requirements; that is up to the
  property.
- It does not change guest data in apaleo.

## Related pages

- [Guest registrations](status.md) – check the registration state and send registrations by hand
- [In apaleo](apaleo-tab.md) – activate the guest registration tab in apaleo
- [Log](logs.md) – every transmission with the provider's answer
