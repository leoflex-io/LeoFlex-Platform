---
title: Hotels
summary: View, filter and open the account's hotels from apaleo and import new hotels from apaleo.
description: "Hotels of the LeoFlex account: view, filter and open the list from apaleo, hotel details read-only, import new hotels from apaleo with Synchronize."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Hotels

The "Hotels" page lists the account's hotels as LeoFlex imported them from apaleo. Name, address and status come
from apaleo and are maintained there; LeoFlex only shows them. "Synchronize" imports new hotels created in apaleo.

## Requirements

- Signed in, in the "Account" context.
- Every user sees the list. Account administrators see all hotels of the account, other users only the hotels apaleo
  assigns to them.
- Only account administrators see "Synchronize".

## The list

1. Click "Hotels" in the navigation.

![The "Hotels" page with the hotels "Alpenblick Innsbruck" and "Alpenblick Salzburg", both with status "Live". Frame 1 marks "Synchronize", frame 2 "Filter", frame 3 the menu with three dots, frame 4 the arrow that opens the hotel.](bilder/hotels-overview.png)

| No. | Element | Purpose |
| --- | --- | --- |
| 1 | Synchronize | Looks in apaleo for hotels LeoFlex does not know yet. |
| 2 | Filter | Shows only hotels with a status ("Live", "Test") or in a country. |
| 3 | Three dots | Opens the menu with "Information". |
| 4 | Arrow | "Open hotel": switches to the hotel's context and shows its dashboard. |

| Column | Content |
| --- | --- |
| Hotels | Name of the hotel, below it street, postal code, city and country from apaleo. |
| Status | "Live" for a hotel in operation, "Test" for a test hotel in apaleo. |

## View the hotel details

1. Click the three dots in the hotel's row.
2. Click "Information".

![The "Alpenblick Innsbruck" dialog with the note that the details are edited in apaleo, and the fields Name, Code, Status, Street and house number, Address line 2, Postal code, City and Country.](bilder/hotels-information.png)

| Field | Meaning |
| --- | --- |
| Name | The hotel's name in apaleo. |
| Code | The hotel's identifier in apaleo, for example `ALPB-INN`. It also appears in the address of the hotel's pages in the dashboard. |
| Status | "Live" or "Test", as in apaleo. |
| Street and house number, Address line 2, Postal code, City, Country | The hotel's address in apaleo. |

All fields are locked. The dialog says: "These details are read-only here and must be edited directly in apaleo."

## Import new hotels from apaleo

LeoFlex knows a hotel created in apaleo after the onboarding only once it is imported. Only then can a module be
activated for it.

1. Click "Synchronize" at the top right.
2. If LeoFlex finds no new hotels, the message "No new properties are currently available from apaleo." appears at
   the bottom. Nothing else needs to be done.
3. If LeoFlex finds new hotels, the "Import new properties" dialog opens with the name and status of each hotel found.
   Click "Import properties".

"Import properties" reconciles all hotels of the account with apaleo: the new ones are added, the name and address of
the known ones are taken from apaleo. A hotel archived in apaleo stays in the list; its modules are paused.

LeoFlex also shows the "Import new properties" dialog on its own to an account administrator, once after sign-in, when
apaleo has new hotels. "Close" postpones the import; "Synchronize" makes it up at any time.

## Result

After the import LeoFlex reports "The property inventory was synchronized successfully." The new hotels appear in the
list and in the "Context" selector.

## What this page does not do

- Create, rename or delete hotels: that is done in apaleo.
- Assign hotels to users: that is done in apaleo through the user's rights.
- Manage a hotel's modules: see [Activate and manage modules](modules.md).

## Related pages

- [Activate and manage modules](modules.md) – book a module for a hotel
- [The dashboard interface](../getting-started/interface.md) – switch between account and hotel
