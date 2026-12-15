---
title: Guest registration in apaleo
summary: Show guest registration in apaleo, complete guest data on the reservation and print registration forms and guest cards there.
description: "Show guest registration in apaleo, set access by role, submit guest data and print Feratel registration forms and guest cards from the reservation."
audience: users
area: frontend
language: en
updated: 2026-12-14
---

# Guest registration in apaleo

The front desk works in apaleo. So that it does not have to switch to LeoFlex for guest registration, LeoFlex shows
guest registration in four places in apaleo. The most important one is the tab on every reservation: there the front
desk completes the missing data at check-in and sends the registration.

## Requirements

- Guest registration is set up for the hotel, see [Set up](setup.md).
- To activate: a user who is an account administrator in apaleo.

## The four places in apaleo

LeoFlex registers each place in apaleo with a German and an English name ("Gästemeldung" / "Guest Registration",
"Meldestatistik" / "Registration statistics").

| Tile in LeoFlex | Where in apaleo | What it shows |
| --- | --- | --- |
| "Registration status" | Property dashboard, as the widget "Guest Registration" | The key figures of the hotel's guest registration. |
| "Registration statistics" | Property dashboard, as the widget "Registration statistics" | The registration statistics of the last 7 days. |
| "Guest registrations" | Property menu, among the apps, as "Guest Registration" | The page [Guest registrations](status.md) with single reservations and travel groups. |
| "Reservation view" | On every reservation, as the tab "Guest Registration" | The reservation's guest data, review, registration and protocol. |

## Activate

1. In LeoFlex choose the hotel as context and open "Settings" › "Guest registrations".
2. Click the "apaleo integration" tab.
3. On the tile click the three dots, then "Activate".
4. In the dialog choose the roles allowed to see the place, and click "Save access".

![The "apaleo integration" tab with four tiles. Frame 1 marks "Registration status" (Inactive), frame 2 "Registration statistics" (Inactive), frame 3 "Guest registrations" (Active, Access: All roles), frame 4 "Reservation view" (Active, Access: Property Admin, Front Desk, Front Desk Senior). Each tile has three dots at the top right.](bilder/apaleo-targets.png)

| No. | Tile | Purpose |
| --- | --- | --- |
| 1 | Registration status | Widget on the property dashboard. |
| 2 | Registration statistics | Widget with the statistics of the last 7 days. |
| 3 | Guest registrations | Entry in the property menu. |
| 4 | Reservation view | Tab on every reservation. |

"Active" or "Inactive" is shown to the right of the name; for an active tile the line below says which roles see it.
The three-dot menu of an active tile offers "Edit access" and "Deactivate". "Deactivate" removes the place from apaleo
at once.

### Define access

![The dialog "Define access for Reservation view" with the notice "Select which apaleo roles may see this integration." and a switch for each of the roles Account Admin, Property Admin, Accountant, Revenue Manager, Reservation Manager, Front Desk, Front Desk Senior, Housekeeping and more. Property Admin, Front Desk and Front Desk Senior are on. At the bottom "Cancel" and "Save access".](bilder/apaleo-access-dialog.png)

| Switch | Meaning |
| --- | --- |
| Switch in the header row ("Role") | On: all roles see the place; the individual switches are then locked. |
| Switch per role | Only the apaleo roles switched on see the place. |

If no role is chosen, all roles see the place. Roles are assigned in apaleo.

> **Tip:** Release the reservation tab for "Front Desk", "Front Desk Senior" and "Property Admin" – whoever checks
> guests in completes the guest data.

## The guest registration tab on the reservation

In apaleo open the reservation and click the tab "Guest Registration". The tab shows the reservation that is open.

![The guest registration tab of Max Mustermann's reservation. Frame 1 marks the primary guest's data with the sections "Personal information", "Address", "Travel purpose" and "Identification", frame 2 the section "Additional guests" with the companion Erika Mustermann, frame 3 the column "Review" with the state "Ready", "Mandatory entries 12/12", the open point "Registration sheet number is not set", the details of registration sheet, provider and municipality number and the buttons "Send registration", "Pre-registration" and "Add to travel group", frame 4 the button "Save and transmit", frame 5 the section "Protocol" with the notice that there are no entries yet.](bilder/apaleo-reservation-tab.png)

| No. | Area | Purpose |
| --- | --- | --- |
| 1 | Primary guest | The primary guest's data: "Personal information", "Address", "Travel purpose", "Identification". An asterisk marks mandatory data. |
| 2 | Additional guests | Per companion the data the field matrix requires; "… open entries" shows what is missing. |
| 3 | Review | Registration state, progress of the mandatory entries, open points, details of the registration and the actions. |
| 4 | Save and transmit | Saves the data in apaleo and sends the registration. |
| 5 | Protocol | The transmissions of this reservation. |

### Complete guest data and register

1. In the column "Review" check under "Open points" what is missing.
2. Fill in the missing fields.
3. Click "Save and transmit".

"Save and transmit" and "Send registration" are active only once all mandatory entries are filled in; before that the
mouse pointer on them shows "The registration can only be sent once every mandatory entry is filled." A success
appears in apaleo's notification bar, for example "The single registration was triggered."; an error stays in the
tab.

![The column "Review" of Sophie Martin's reservation: state "Data incomplete", "Mandatory entries 10/11", "Open points" 2 with "Main guest – Birth date is missing" and "Report – Report number is not set"; "Send registration" is grey.](bilder/apaleo-review-incomplete.png)

"Registration sheet number is not set" shows for every reservation that is not registered yet; LeoFlex gives out the number when
sending.

### Actions in the column "Review"

| Button | When shown | What happens |
| --- | --- | --- |
| "Send registration" | the registration can be sent | Saves the data and sends the registration. |
| "Register" | "Pre-registration sent" | Turns the pre-registration into the registration. |
| "Pre-registration" | feratel, "Ready", no pre-registration yet | Pre-registers the reservation before arrival. |
| "Update registration" | the registration is sent but not completed | Sends the current data under the same number. |
| "Add to travel group" | the reservation belongs to no travel group | Adds it to a travel group, see [Guest registrations](status.md). |
| "Edit travel group" | the reservation belongs to a LeoFlex group | Opens the travel group with its reservations. |
| "Open form" or "Open travel group form" | feratel with "Enable signature form", registration sent | Opens feratel's signature form. |
| "Print registration form" | Feratel, depending on the [registration state](status.md#feratel-printing) | Opens the registration form for printing. |
| "Print guest card" | Feratel, "Data sharing for guest cards" is on, depending on the [registration state](status.md#feratel-printing) | Opens the guest card for printing. |
| "Registration PDF" or "Travel group registration PDF" | myWinTOP, when a registration form exists | Downloads the registration form as PDF. |
| "Cancel registration" | the registration is sent but not completed | Asks "Do you really want to cancel this guest registration?"; "Cancel now" cancels the registration. |

### Print a registration form or guest card in apaleo

1. Open the reservation in apaleo and select the "Guest registration" tab.
2. In the "Review" column on the right, select "Print registration form" (1) or "Print guest card" (2).
3. Print the document from your browser's PDF viewer or from the print view in the Feratel WebClient.
   Sign in to the WebClient if prompted.

![The right-hand "Review" column for a submitted Feratel registration in apaleo. Frame 1 marks "Print registration form", frame 2 "Print guest card".](bilder/apaleo-guest-card.png)

For a travel group managed in LeoFlex with its own Feratel registration, the buttons open the group's document.
The [printing requirements and notes on new tabs](status.md#feratel-printing) also apply in the apaleo tab.

### Special cases

| Notice in the tab | Meaning |
| --- | --- |
| "This reservation is part of a travel group. You can only change data here, but you cannot submit registrations." | The group is registered together, under "Guest registrations" › "Travel groups". Here there is only "Save". |
| "This reservation has been checked out and is part of a travel group. You can no longer edit data." | After the check-out there is nothing left to change. |
| "No further changes are possible after a successful registration." | The registration is completed with "Registration completed". |

If several reservations belong to one booking, "Linked reservations" lists the others; "Open in apaleo" switches to
them.

In a narrow apaleo window the review sits at the top as a bar with state and "Mandatory entries"; the button "Review"
or "… open" opens it.

## The menu entry and the widgets

The entry in the property menu shows the page [Guest registrations](status.md) inside apaleo, with the same tabs,
filters and actions. In addition the action menu offers "Open reservation": it opens the reservation in apaleo. The
widgets show the key figures and the statistics of guest registration on the property dashboard.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "The forwarded apaleo session does not match your current LeoFlex sign-in." | A different user or account is signed in in apaleo than in LeoFlex's session. | Reload the tab in apaleo. |
| "The provided property is not available in LeoFlex or you do not have access to it." | The hotel is not set up in LeoFlex or not released for the user. | Check under "Hotels", see [Hotels](../account/hotels.md). |
| "The embedded reservation could not be resolved." | LeoFlex cannot find the reservation. | Open the reservation in apaleo again. |
| "The apaleo integration could not be activated." | apaleo did not create the place. | Activate again; if it remains, check under "Account" › ["apaleo permissions"](../account/apaleo-permissions.md) whether the plan's app is connected. |

## What this function does not do

- It does not change roles in apaleo; it only decides which roles see the places.
- The tab does not register a travel group; that happens under "Guest registrations" › "Travel groups".
- It does not replace the check-in in apaleo; registrations are sent automatically at check-in or with the buttons.

## Related pages

- [Guest registrations](status.md) – all registrations of a period
- [Set up](setup.md) – mandatory fields of the field matrix
- [Log](logs.md) – every transmission
