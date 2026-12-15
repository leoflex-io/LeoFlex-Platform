---
title: Guest registration
summary: What electronic guest registration does, which providers exist per country, when LeoFlex registers, and where setup, overview and log are.
description: "Guest registration in LeoFlex: register guests from apaleo at check-in and check-out with feratel, Neuhold or myWinTOP; providers per country, module pages."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Guest registration

Guest registration transmits the registration data of every stay to the registration system that the hotel's
municipality or tourism association prescribes. LeoFlex takes the data from the reservation in apaleo and registers on
its own at check-in and at check-out. The module is booked per hotel, on the Standard plan.

## Providers

Which provider qualifies depends on the hotel's country in apaleo. The module is available for hotels in Austria,
Germany and Switzerland.

| Provider in LeoFlex | Countries |
| --- | --- |
| Feratel Deskline | Austria, Germany, Switzerland |
| Neuhold Datensysteme GmbH | Austria |
| myWinTOP eMeldeschein | Germany |

Each hotel has exactly one provider. It is chosen in the [settings](setup.md).

## When LeoFlex registers

| Event in apaleo | What LeoFlex does |
| --- | --- |
| Check-in | Sends the registration with a new registration number, still without departure. Status "Basic data sent". |
| Check-out | Adds the actual departure to the same registration. Status "Registration completed". |
| Check-in reverted | Cancels the registration. The next check-in gets a new number. |
| No-show or cancellation | Withdraws whatever was already sent, for example a pre-registration. |

LeoFlex does not register a reservation whose mandatory data are missing; it shows under "Guest registrations" as
"Data incomplete". If the provider rejects an automatic registration or cannot be reached, LeoFlex tries again about
every 30 minutes until the registration goes through or someone sends it by hand.

Every registration can also be sent earlier, updated or cancelled by hand, see [Guest registrations](status.md).

## Which data LeoFlex uses

LeoFlex reads the guest data from apaleo anew for every registration and stores no addresses or ID numbers. It keeps
only the state of the registration, the registration number, the primary guest's name and the log of transmissions.
Whoever changes guest data in LeoFlex changes them in apaleo.

## Where the pages are

All pages are in the hotel's navigation and visible only to users who are account administrators in apaleo.

| Navigation | Page |
| --- | --- |
| "Guest registrations" | All reservations and travel groups of a period with their registration state |
| "Settings" › "Guest registrations" | Provider, credentials, registration number block, field matrix, colors, apaleo |
| "Logs" › "Guest registration" | Every transmission with its result |

In apaleo there is also the tab "Guest Registration" on every reservation, see [In apaleo](apaleo-tab.md).

## Pages of this chapter

| Page | Content |
| --- | --- |
| [Set up](setup.md) | Choose the provider, municipality and operation number, credentials, registration number block, field matrix, lock the settings |
| [Guest registrations](status.md) | Read the registration state, complete guest data, send, update and cancel registrations, travel groups |
| [In apaleo](apaleo-tab.md) | The guest registration tab on the reservation, the menu entry and the widgets in apaleo |
| [Log](logs.md) | Every transmission with dispatch, registration sheet, status and the provider's message |

## First steps

1. Set up and save the provider, see [Set up](setup.md).
2. Lock the settings so nobody changes them by accident.
3. Activate the tab in apaleo so the front desk completes the guest data there, see [In apaleo](apaleo-tab.md).
4. Check "Guest registrations" daily for reservations with "Data incomplete" or "Registration failed".

## Notifications and widgets

- Under "Account" › "Notifications" each user decides what they are told about: "Registration number block running
  low", "Guest data incomplete", "Guest data warning", "Guest registration warning" and "Guest registration failed".
  See [Notifications](../account/notifications.md).
- The dashboard offers the widgets "Registration status", "Registration statistics" and "Open registrations". See
  [The dashboard](../getting-started/dashboard.md).

## What this module does not do

- It does not replace the registration with the provider: access and approval of the software are granted by the
  municipality, the tourism association or the provider.
- It does not calculate a tourist tax and does not create guest cards.
- It does not register guests who are not recorded in apaleo.
