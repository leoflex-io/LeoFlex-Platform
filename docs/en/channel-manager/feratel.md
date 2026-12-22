---
title: Connect Feratel
summary: Connect Channex in the feratel WebClient under Schnittstellen-Wartung or have the tourism association create the mapping codes, enter the hotel ID and mind the feratel rules when mapping.
description: "Connect Feratel to LeoFlex: connect Channex in the WebClient under Erweiterte Einstellungen › Schnittstellen-Wartung, mapping codes, hotel ID, common errors."
audience: users
area: frontend
language: en
updated: 2026-12-22
---

# Connect Feratel

Feratel (Deskline) accepts the connection only after an interface to Channex is set up for the property. The hotel
does this itself in the feratel WebClient, or the tourism association does it; then the portal is connected, mapped and
activated in LeoFlex.

::: warning Agree on an existing interface
If the property runs through another hotel program or channel manager today, agree with the tourism association when
that interface ends. Read [Before the switch](extranet.md#before-the-switch) first.
:::

## Requirements

- The property exists in feratel Deskline with all rooms or apartments and at least one rate. New room categories are
  usually created by the tourism association.
- A login to the feratel WebClient (the tourism association gives the link).
- The Channel Manager is set up in LeoFlex, see [Set up](setup.md).

## Enable Channex at Feratel

1. Sign in to the feratel WebClient.
2. Open "Datenwartung" › "Erweiterte Einstellungen" › "Schnittstellen-Wartung". The page lists the programs that have
   an interface to feratel.
3. Click "Verbinden" next to "Channex".
4. Tick the rooms and apartments that are to run through LeoFlex.
5. Feratel sends the mapping codes by e-mail.

Instead of steps 2 to 5, the hotel can request the mapping codes from the tourism association. It needs the exact
address of the property and the name of the channel manager: Channex.

The WebClient is shown in German here; the menu names are given as it shows them. If the property's hotel ID for
LeoFlex is not in the e-mail from feratel, the tourism association names it.

## Connect in LeoFlex

Connect the portal under Channel Manager › Portals, see [Connect a portal](portals.md#connect-a-portal). Enter the
feratel hotel ID as hotel ID. Then create the [mapping](mapping.md) and activate the portal.

## Mind when mapping

- Room categories and rates are best named the same in feratel and in apaleo; this makes mapping easier.
- If the property gets a new room category or rate in feratel, it needs a new mapping code and a new mapping in
  LeoFlex.
- The hotel keeps maintaining pictures, texts, criteria and basic settings in the feratel WebClient.

## Common errors

| Message or situation | Cause | Fix |
| --- | --- | --- |
| "Channex rejected the … connection test: …" | The interface to Channex is not set up at feratel yet, or the hotel ID is wrong. | [Enable Channex at Feratel](#enable-channex-at-feratel); compare the hotel ID with the tourism association. |
| "Channex" is not listed in the Schnittstellen-Wartung. | The login does not show the list, or the interface is not released for the region. | Ask the tourism association to create the mapping codes. |
| No data arrives for a room. | The room has no mapping code, for example because it is new. | Create a code in the Schnittstellen-Wartung or through the tourism association and complete the mapping. |

## What this page does not cover

- The contract with the tourism association or feratel and all other settings of the WebClient.

## Related pages

- [Enable Channex at the portal](extranet.md) – overview of all portals and how to prepare a switch
- [Connect portals](portals.md) – connect and activate the portal in LeoFlex
- [Mapping](mapping.md) – map rooms and rates
