---
title: Connect HyperGuest
summary: Have the property created at HyperGuest, select Channex as ARI source in the HyperGuest extranet, enter the property ID as hotel ID and keep the codes stable when mapping.
description: "Connect HyperGuest to LeoFlex: have the property created, select Channex as ARI source in the extranet, property ID as hotel ID, mapping, errors."
audience: users
area: frontend
language: en
updated: 2026-12-22
---

# Connect HyperGuest

HyperGuest accepts the connection only after Channex is selected in the HyperGuest extranet as the source of
availability, rates and restrictions ("ARI source"). The hotel or its HyperGuest account manager does this; then the
portal is connected, mapped and activated in LeoFlex.

::: warning The previous source is replaced
HyperGuest accepts data from the selected source only. As soon as Channex is selected, prices and availability come
through LeoFlex only – and only once the portal is activated here. Read [Before the switch](extranet.md#before-the-switch)
first.
:::

## Requirements

- The property exists at HyperGuest. If it is new, HyperGuest onboarding creates it (onboarding@hyperguest.com) and
  names the property ID.
- A login to the HyperGuest extranet.
- The Channel Manager is set up in LeoFlex, see [Set up](setup.md).

## Enable Channex at HyperGuest

1. Sign in to the HyperGuest extranet.
2. Select Channex as the property's ARI source.
3. Note the property's property ID. It is the hotel ID in LeoFlex.

If the hotel cannot find the setting, the HyperGuest account manager changes it; requests to support@hyperguest.com.

## Result

Channex is the property's source at HyperGuest. Existing bookings remain.

## Connect in LeoFlex

Right after, connect the portal under Channel Manager › Portals, see [Connect a portal](portals.md#connect-a-portal).
Enter the property ID as hotel ID. Then create the [mapping](mapping.md) and activate the portal.

## Mind when mapping

- The hotel sets the room and rate codes in the HyperGuest extranet itself. Choose readable codes, such as "DBL" for
  the double room and "BAR" for the standard rate.
- Do not change the codes after mapping. A changed code needs a new mapping.

## Common errors

| Message or situation | Cause | Fix |
| --- | --- | --- |
| "Channex rejected the … connection test: …" | Channex is not selected as source at HyperGuest yet, or the property ID is wrong. | [Enable Channex at HyperGuest](#enable-channex-at-hyperguest); compare the property ID. |
| After a change at HyperGuest, no data arrives for a room. | The code of the room or rate was changed. | Create the mapping in LeoFlex again, see [Mapping](mapping.md). |

## What this page does not cover

- The contract with HyperGuest and all other settings of the extranet.

## Related pages

- [Enable Channex at the portal](extranet.md) – overview of all portals and how to prepare a switch
- [Connect portals](portals.md) – connect and activate the portal in LeoFlex
- [Mapping](mapping.md) – map rooms and rates
