---
titel: Booking.com verbinden
kurzfassung: Channex im Extranet von Booking.com als Channel Manager hinterlegen, was beim Wechsel passiert, welche Hotel-ID LeoFlex braucht und was nach dem Aktivieren zu prüfen ist.
description: "Booking.com mit LeoFlex verbinden: Channex im Extranet unter Connectivity provider hinterlegen, Unterkunfts-ID als Hotel-ID, Folgen des Wechsels, Fehler."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-22
---

# Booking.com verbinden

Booking.com nimmt die Verbindung erst an, wenn das Hotel im Extranet Channex als Channel Manager hinterlegt hat. Das
macht das Hotel selbst; danach wird das Portal in LeoFlex verbunden, zugeordnet und aktiviert.

::: warning Der bisherige Channel Manager wird sofort getrennt
Channex nimmt die Anfrage automatisch an. Booking.com trennt den bisherigen Channel Manager und löscht alle Preise und
Verfügbarkeiten der Unterkunft, bis LeoFlex sie nach dem Aktivieren sendet. Bis dahin ist das Hotel bei Booking.com
nicht buchbar. Vorher [Vor dem Wechsel](extranet.md#vor-dem-wechsel) lesen.
:::

## Voraussetzungen

- Ein Vertrag mit Booking.com und ein Zugang zum Extranet, der die Verbindungen der Unterkunft verwalten darf.
- Ein Telefon für den Bestätigungscode der Anmeldung.
- Der Channel Manager ist in LeoFlex eingerichtet, siehe [Einrichten](setup.md).

## Channex bei Booking.com freischalten

1. Unter [admin.booking.com](https://admin.booking.com) anmelden und die Unterkunft wählen.
2. Die Unterkunfts-ID oben in der Navigation notieren. Sie ist die Hotel-ID in LeoFlex.
3. Oben rechts auf das Symbol „Account“ klicken und „Connectivity provider“ wählen.
4. „Search“ anklicken und „Channex“ als ganzes Wort eintragen. Teile des Namens findet die Suche nicht.
5. „Channex.io“ wählen und im Kasten mit der Zusammenfassung „Next“ anklicken.
6. Im „XML Service Agreement“ das Kästchen zum Annehmen der Bedingungen anhaken und „Yes, I accept“ anklicken.
   Weitere Felder dieses Formulars sind nicht nötig.

Die Menünamen stehen hier auf Englisch; in der deutschen Ansicht des Extranets heißen sie ähnlich.

## Ergebnis

Channex nimmt die Anfrage automatisch an. Booking.com trennt den bisherigen Channel Manager und löscht die Preise und
Verfügbarkeiten, bis LeoFlex sie sendet. Bestehende Buchungen bei Booking.com bleiben erhalten.

## In LeoFlex verbinden

Gleich danach das Portal unter Channel Manager › Portale verbinden, siehe
[Ein Portal verbinden](portals.md#ein-portal-verbinden). Als Hotel-ID die Unterkunfts-ID aus Schritt 2 eintragen.
Dann das [Mapping](mapping.md) anlegen und das Portal aktivieren.

Nach dem Aktivieren im Extranet den Mindestaufenthalt und die übrigen Einstellungen der abgeleiteten Raten prüfen:
Booking.com ändert sie beim Verbinden eines Channel Managers manchmal.

## Häufige Fehler

| Meldung oder Lage | Ursache | Abhilfe |
| --- | --- | --- |
| „Mit diesem Hotel kann keine Verbindung hergestellt werden. Aktivieren Sie bitte unter admin.booking.com den Channelmanager "Channex.io".“ | Channex ist bei Booking.com für diese Unterkunft noch nicht hinterlegt. | [Channex bei Booking.com freischalten](#channex-bei-booking-com-freischalten), dann in LeoFlex erneut verbinden. |
| Die Suche im Extranet findet Channex nicht. | Nur ein Teil des Namens eingetragen. | „Channex“ als ganzes Wort eintragen. |
| Im Extranet fehlt „Connectivity provider“. | Der Zugang darf die Verbindungen nicht verwalten. | Mit dem Hauptzugang der Unterkunft anmelden oder den Ansprechpartner bei Booking.com fragen. |
| „Das Portal kann nicht aktiviert werden. Prüfen Sie, ob das Mapping vollständig ist.“ | Bei Booking.com stehen Zimmer oder Raten, die nicht zugeordnet sind. | Zuordnen oder im Extranet löschen, siehe [Mapping](mapping.md). |

## Was diese Seite nicht beschreibt

- Den Vertrag mit Booking.com und alle übrigen Einstellungen des Extranets.

## Verwandte Seiten

- [Channex beim Portal freischalten](extranet.md) – Überblick über alle Portale und die Vorbereitung eines Wechsels
- [Portale verbinden](portals.md) – das Portal in LeoFlex verbinden und aktivieren
- [Mapping](mapping.md) – Zimmer und Raten zuordnen
