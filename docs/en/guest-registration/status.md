---
title: Check and send guest registrations
summary: Use the "Guest registrations" page to check registration status, complete guest data, manage registrations and print Feratel registration forms and guest cards.
description: "Check and send guest registrations for reservations and travel groups, complete guest data and print Feratel registration forms and guest cards."
audience: users
area: frontend
language: en
updated: 2026-12-02
---

# Check and send guest registrations

The page "Guest registrations" shows all reservations of a period with their registration state. Here the front desk
sees which registration is missing, which was rejected and which is no longer current after a change, and fixes it:
complete guest data, send, update or cancel the registration.

## Requirements

- Guest registration is booked and set up for the hotel, see [Set up](setup.md).
- The user is an account administrator in apaleo.

## Open the page

1. In the navigation, choose the hotel as context.
2. Click "Guest registrations".

![The page "Guest registrations" with eight single reservations. Frame 1 marks the tabs "Single reservations" and "Travel groups", frame 2 the search field, the button "Filter" and the filter "Arrival date: Nov 16, 2026 - Nov 30, 2026", frame 3 the registration state "Pre-registration sent" of the first reservation, frame 4 the button with the three dots in the same row, frame 5 the button "Refresh".](bilder/status-singles.png)

| No. | Area | Purpose |
| --- | --- | --- |
| 1 | Tabs | "Single reservations": every reservation on its own. "Travel groups": reservations registered together. |
| 2 | Search and filter | Search by reservation number, primary guest's name or registration number; filter by registration state and period. |
| 3 | Registration state | How far the registration is. The mouse pointer on the state shows notes, if there are any. |
| 4 | Actions | The three dots open the row's actions. |
| 5 | Refresh | Reloads the list with the current data from apaleo. |

The page opens with the arrivals of the last 11 and the next 3 days, latest arrival at the top. The period can be
changed in the filter, to at most one month.

## Columns

| Column | Content |
| --- | --- |
| Arrival, Departure | The dates of the reservation in apaleo. |
| Reservation | The reservation number. An exclamation mark in front of it shows a note on the data that does not hold up the registration, for example a postal code that does not match the country. |
| Registration sheet | The registration number at the provider; "–" as long as none has been given out. |
| Status | The reservation's status in apaleo: "Confirmed", "In house", "Checked out", "Cancelled", "No-show". |
| Primary guest | The primary guest's name; "+1", "+2" … counts the other guests. |
| Registration state | See the next section. |

On a narrow screen "Departure", "Registration sheet" and "Status" sit behind the arrow at the start of the row.

## Registration state

| Registration state | Meaning | What to do |
| --- | --- | --- |
| "Data incomplete" | Mandatory data according to the [field matrix](setup.md) are missing. LeoFlex does not register this reservation. The mouse pointer on the state names what is missing. | Complete the guest data, in apaleo, in the guest registration tab or with "Edit guest data". |
| "Ready" | All mandatory data are there. LeoFlex registers on its own at check-in. | Nothing. To register earlier: "Send registration". |
| "Pre-registration sent" | feratel only: the reservation is pre-registered before arrival. | At check-in "Register", or LeoFlex waits for the check-in. |
| "Basic data sent" | The registration is sent with a registration number; the departure is still missing. | Nothing. The check-out completes the registration. |
| "Data outdated" | After the registration, guest data or the stay changed in apaleo. | "Update registration". |
| "Registration completed" | The registration is completed with the departure. No more changes are possible. | Nothing. |
| "Cancelled" | The registration was cancelled, for example because the check-in was reverted. | On a new check-in LeoFlex registers with a new number. |
| "Registration failed" | The provider rejected the registration or could not be reached. The mouse pointer on the state names the reason. | Fix the reason, then "Send registration". |
| "Not to be registered" | A no-show or a cancelled reservation, visible only with the filter "Show". Nothing is registered. | Nothing. |

While an action runs, the state shows "Transmitting ...", "Updating ...", "Registering ...", "Cancelling ..." or "In
progress".

The notes under the mouse pointer are written by the processing in English, for example "Primary guest: birth date is
required.".

## Actions of a reservation

1. Click the three dots in the row.
2. Choose the action.

Which actions the menu shows depends on the registration state and the provider.

| Action | When shown | What happens |
| --- | --- | --- |
| "Show protocol" | always | Opens the [log](logs.md), filtered to the reservation. |
| "Show data preview" | always | Shows the data LeoFlex prepares from apaleo for the registration. |
| "Open form" | feratel, "Enable signature form" is on, the registration is sent | Opens feratel's form for signing in a new window. |
| "Print registration form" | Feratel, depending on the [registration state](#feratel-printing) | Opens the registration form for printing. |
| "Print guest card" | Feratel, "Data sharing for guest cards" is on, depending on the [registration state](#feratel-printing) | Opens the guest card for printing. |
| "Download PDF" | myWinTOP, when a registration form exists | Downloads the registration form as PDF. |
| "Edit guest data" | as long as the registration is not completed | Opens the dialog "Edit guest data". |
| "Add to travel group" | "Data incomplete", "Ready", "Cancelled", "Registration failed" without a number | Opens the dialog "Add reservation to travel group". |
| "Pre-registration" | feratel, "Ready", no pre-registration yet | Pre-registers the reservation before arrival. |
| "Send registration" | without a registration number: every state except "Registration completed" and "Pre-registration sent"; with a number: "Ready" and "Cancelled" | Sends the registration now. |
| "Register" | "Pre-registration sent" | Turns the pre-registration into the registration, with a new registration number. |
| "Update registration" | with a registration number, not completed and not cancelled | Sends the current data under the same number. |
| "Cancel registration" | as "Update registration" | Cancels the registration at the provider, without asking. |

After every action a message at the bottom reports the result, for example "The guest registration was triggered."
or "The guest registration was cancelled." If the provider rejects, its message is shown.

A cancelled registration number is never given out again; the next registration gets a new one.

### Print a registration form or guest card {#feratel-printing}

The Feratel print actions appear once Feratel has accepted the pre-registration or the registration has a sheet
number and is in "Basic data sent" or "Registration completed". "Print guest card" additionally requires
["Data sharing for guest cards"](setup.md) to be enabled for the property. "Print registration form" is independent
of that setting.

1. In "Single reservations", open the three-dot action menu on the reservation row.
2. Select "Print registration form" (1) or "Print guest card" (2).
3. Print the document from your browser's PDF viewer or from the print view in the Feratel WebClient.
   Sign in to the WebClient if prompted.

![Action menu for a single reservation. Frame 1 marks "Print registration form", frame 2 "Print guest card".](bilder/status-actions-menu.png)

If your browser blocks the new tab, any PDF returned by Feratel is saved to your downloads. To open a WebClient print
view, allow new tabs for LeoFlex and select the print action again.

## Edit guest data

Missing data can be completed here without opening apaleo. LeoFlex saves them in apaleo.

1. Click the three dots in the row, then "Edit guest data".
2. Fill in the fields. An asterisk marks mandatory data according to the field matrix.
3. Click "Save guest data".

![The dialog "Edit guest data" for Sophie Martin from France. Under "Personal information" salutation, first name, last name, email and gender are filled in, the mandatory field "Birth date*" is empty. Below it "Address" with country France, postal code 69002, city Lyon, street and house number, "Travel purpose" with "Private", "Identification" and at the bottom "Cancel" and "Save guest data".](bilder/status-guest-data.png)

| Section | Fields |
| --- | --- |
| Personal information | "Salutation", "First name", "Last name", "Phone", "Email", "Birth date", "Gender" ("Male", "Female", "Diverse") |
| Address | "Country", "Postal code", "City", "Street", "House number" |
| Travel purpose | "Reason for travel" ("Business", "Private") and "Company name"; with "Business" the company name is mandatory. Single reservations only. |
| Identification | "ID type" ("Passport number", "Identity card number", "Driver license number", "Social insurance number"), "ID number", "Identification issue date", "Identification expiry date", "Nationality" |
| Additional guests | The same data per companion; "Add guest" and "Remove guest" |

The data are saved only when all mandatory data are filled in and every e-mail address is valid; otherwise "Please
correct the highlighted fields." appears. Afterwards LeoFlex recalculates the registration state.

## Travel groups

A travel group registers several reservations on one registration sheet, for example a ski club or a coach tour. The
tour guide is on the registration sheet; the registration closes only when the last member has left.

![The "Travel groups" tab with "Chorreise Linz" (apaleo group, "Data incomplete") and the opened group "Skiclub Wilten" (LeoFlex group, 3 members, "Basic data sent"). Frame 1 marks the name "Skiclub Wilten" with "LeoFlex group", frame 2 the opened area with departure Nov 29, 2026, registration sheet 120245 and the three reservations, frame 3 the "Tour guide" marker at Markus Hofer, frame 4 the group's three dots.](bilder/status-groups.png)

| No. | Area | Purpose |
| --- | --- | --- |
| 1 | Travel group | Name of the group. Below it "LeoFlex group" for a group LeoFlex manages, or "apaleo group" for one taken over from apaleo. |
| 2 | Members | The arrow at the start of the row opens the group's reservations, with status and "Data": "Complete", "Data missing" or "Not checked". |
| 3 | Tour guide | The reservation whose primary guest is on the registration sheet. |
| 4 | Actions | The group's actions. |

The group's actions correspond to those of a reservation; "Rename travel group" is added for a LeoFlex group. The
three dots of a reservation in the group offer "Choose as tour guide", "Edit guest data" and "Remove from travel
group".

### Print a travel group's registration form or guest card

The [Feratel printing requirements](#feratel-printing) apply to the group's shared registration.

1. Open "Travel groups" and click the three dots on the group's row.
2. Select "Print registration form" (1) or "Print guest card" (2) to open the group's document.

![Action menu for a travel group. Frame 1 marks "Print registration form", frame 2 "Print guest card".](bilder/status-group-print-actions.png)

### Add a reservation to a travel group

1. In the "Single reservations" tab click the three dots of the reservation.
2. Click "Add to travel group".
3. Choose "Create new travel group" and enter a name under "Travel group name", or choose "Add to existing travel
   group" and pick the group under "Existing travel group".
4. Click "Save travel group assignment".

A reservation fits only into a travel group with which it shares at least one night. The selection shows the shared
nights per group; groups without a shared night are grey. A group whose registration is completed takes no more
reservations.

## Filter

![The open "Filter" menu with the entries "Registration state", "Date range" and "Show"; next to it the active filter "Arrival date: Nov 16, 2026 - Nov 30, 2026".](bilder/status-filter.png)

| Filter | Values | Effect |
| --- | --- | --- |
| Registration state | the registration states of the table above | Shows only reservations with the chosen states. |
| Date range | "Filter by": "Arrival date" or "Departure date"; plus the period, at most one month | Which reservations are loaded. |
| Show | "Show no-shows", "Show cancelled" | Also shows no-shows and cancelled reservations, with "Not to be registered". Both are off by default. |

Every active filter shows as a chip below the search; "Remove all filters" restores the starting state.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "Guest registration is active, but the configuration is still incomplete." | No provider is saved for the hotel. | Set up the provider via the link "Settings" in the notice. |
| "The reservation overview could not be loaded." | apaleo or LeoFlex could not be reached. | Click "Refresh". |
| "The guest-registration action failed." | The action was not carried out. | Check the [log](logs.md) and try again. |
| "The reservation shares no night with the travel group’s period, so it cannot be added to the group." | The stays do not overlap in any night. | Choose another group or create a new one. |
| "Without reservation …, the other reservations of the travel group would no longer share a night. …" | Removing it would split the group into two stays. | First remove the reservations at the edge of the period. |
| "The registration PDF could not be loaded." | myWinTOP did not deliver the PDF. | Try again later. |

## What this function does not do

- It does not show reservations outside the chosen period; older registrations are in the [log](logs.md).
- It does not change a registration completed with "Registration completed".
- A cancellation here does not cancel the reservation in apaleo, only the registration.

## Related pages

- [Set up](setup.md) – provider and mandatory fields
- [In apaleo](apaleo-tab.md) – the same actions on the reservation in apaleo
- [Log](logs.md) – every transmission with the provider's answer
