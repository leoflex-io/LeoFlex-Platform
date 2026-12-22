---
title: Connect Expedia
summary: Select Channex in Expedia Partner Central under Connectivity settings as provider for prices, availability and bookings, replace a previous provider and connect the portal in LeoFlex.
description: "Connect Expedia to LeoFlex: select Channex under Connectivity settings in Partner Central or switch provider, property ID as hotel ID, common errors."
audience: users
area: frontend
language: en
updated: 2026-12-22
---

# Connect Expedia

Expedia accepts the connection only after the hotel has selected Channex as provider in Expedia Partner Central – for
prices and availability and for bookings. The hotel does this itself; then the portal is connected, mapped and
activated in LeoFlex.

::: warning The previous provider is disconnected at once
Channex accepts the request automatically, and Expedia disconnects the previous provider. The prices and availability
sent last stay at Expedia but no longer change until the portal is activated in LeoFlex. Overbookings can happen in
this time. Read [Before the switch](extranet.md#before-the-switch) first.
:::

## Requirements

- A contract with Expedia and a Partner Central login that may manage the property's connections. Expedia usually
  asks for a confirmation code for this.
- Room types the hotel no longer sells are deleted at Expedia. LeoFlex activates a portal only when every rate of the
  portal is mapped.
- The Channel Manager is set up in LeoFlex, see [Set up](setup.md).

## Enable Channex at Expedia

1. Sign in to [Expedia Partner Central](https://www.expediapartnercentral.com) and select the property.
2. Note the property ID (the property's Expedia ID). It is the hotel ID in LeoFlex.
3. Open "Rooms and rates" › "Connectivity settings".
4. If the property has no provider yet: click "Add a provider", search for and select "Channex", click "Next". For both
   services – prices and availability, and bookings – click "Connect", click "Next" and confirm with "Connect".
5. If the property already has a provider: open "Connected services" at the current provider, search for and select
   "Channex" and confirm with "Change provider". Then check that both services are set to Channex.

Expedia does not show this page the same way for every property; Expedia's own guide is called "Perform a connectivity
switch" and is in the Partner Central help.

## Result

Channex accepts the request automatically, and Expedia disconnects the previous provider. Existing bookings at Expedia
remain.

## Connect in LeoFlex

Right after, connect the portal under Channel Manager › Portals, see [Connect a portal](portals.md#connect-a-portal).
Enter the property ID from step 2 as hotel ID. Then create the [mapping](mapping.md) and activate the portal.

## Common errors

| Message or situation | Cause | Fix |
| --- | --- | --- |
| "Channex rejected the … connection test: …" | Channex is not selected at Expedia yet, selected for one of the two services only, or the property ID is wrong. | Check both services in "Connectivity settings"; compare the property ID. |
| "Connectivity settings" is missing in Partner Central. | The property is managed through a larger distribution partner that manages the connections itself, or the login may not manage them. | Sign in with the main login or ask Expedia support through Partner Central. |
| "The portal cannot be activated. Check whether the mapping is complete." | Expedia has rooms or rates that are not mapped. | Map them or delete them at Expedia, see [Mapping](mapping.md). |

## What this page does not cover

- The contract with Expedia and all other settings of Partner Central.

## Related pages

- [Enable Channex at the portal](extranet.md) – overview of all portals and how to prepare a switch
- [Connect portals](portals.md) – connect and activate the portal in LeoFlex
- [Mapping](mapping.md) – map rooms and rates
