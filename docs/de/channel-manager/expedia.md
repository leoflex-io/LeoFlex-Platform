---
titel: Expedia verbinden
kurzfassung: Channex in Expedia Partner Central unter Connectivity settings als Anbieter für Preise, Verfügbarkeiten und Buchungen wählen, einen bisherigen Anbieter ersetzen und das Portal in LeoFlex verbinden.
description: "Expedia mit LeoFlex verbinden: Channex in Partner Central unter Connectivity settings wählen oder Anbieter wechseln, Property ID als Hotel-ID, Fehler."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-22
---

# Expedia verbinden

Expedia nimmt die Verbindung erst an, wenn das Hotel in Expedia Partner Central Channex als Anbieter („provider“)
gewählt hat – für Preise und Verfügbarkeiten und für Buchungen. Das macht das Hotel selbst; danach wird das Portal in
LeoFlex verbunden, zugeordnet und aktiviert.

::: warning Der bisherige Anbieter wird sofort getrennt
Channex nimmt die Anfrage automatisch an, und Expedia trennt den bisherigen Anbieter. Die zuletzt gesendeten Preise
und Verfügbarkeiten bleiben bei Expedia stehen, ändern sich aber nicht mehr, bis das Portal in LeoFlex aktiviert ist.
In dieser Zeit kann es zu Überbuchungen kommen. Vorher [Vor dem Wechsel](extranet.md#vor-dem-wechsel) lesen.
:::

## Voraussetzungen

- Ein Vertrag mit Expedia und ein Zugang zu Expedia Partner Central, der die Verbindungen der Unterkunft verwalten
  darf. Expedia fragt dafür meist einen Bestätigungscode ab.
- Zimmertypen, die das Hotel nicht mehr verkauft, sind bei Expedia gelöscht. LeoFlex aktiviert ein Portal erst, wenn
  jede Rate des Portals zugeordnet ist.
- Der Channel Manager ist in LeoFlex eingerichtet, siehe [Einrichten](setup.md).

## Channex bei Expedia freischalten

1. In [Expedia Partner Central](https://www.expediapartnercentral.com) anmelden und die Unterkunft wählen.
2. Die Property ID (Expedia-ID der Unterkunft) notieren. Sie ist die Hotel-ID in LeoFlex.
3. „Rooms and rates“ › „Connectivity settings“ öffnen.
4. Hat die Unterkunft noch keinen Anbieter: „Add a provider“ anklicken, „Channex“ suchen und wählen, „Next“
   anklicken. Bei beiden Diensten – Preise und Verfügbarkeiten sowie Buchungen – „Connect“ anklicken, „Next“ anklicken
   und mit „Connect“ bestätigen.
5. Hat die Unterkunft schon einen Anbieter: beim bisherigen Anbieter „Connected services“ öffnen, „Channex“ suchen und
   wählen und mit „Change provider“ bestätigen. Danach prüfen, dass beide Dienste auf Channex stehen.

Die Menünamen stehen hier auf Englisch. Expedia zeigt die Seite nicht bei allen Unterkünften gleich; die Anleitung von
Expedia dazu heißt „Perform a connectivity switch“ und steht in der Hilfe von Partner Central.

## Ergebnis

Channex nimmt die Anfrage automatisch an, und Expedia trennt den bisherigen Anbieter. Bestehende Buchungen bei Expedia
bleiben erhalten.

## In LeoFlex verbinden

Gleich danach das Portal unter Channel Manager › Portale verbinden, siehe
[Ein Portal verbinden](portals.md#ein-portal-verbinden). Als Hotel-ID die Property ID aus Schritt 2 eintragen. Dann
das [Mapping](mapping.md) anlegen und das Portal aktivieren.

## Häufige Fehler

| Meldung oder Lage | Ursache | Abhilfe |
| --- | --- | --- |
| „Channex rejected the … connection test: …“ | Channex ist bei Expedia noch nicht gewählt, nur für einen der beiden Dienste gewählt, oder die Property ID stimmt nicht. | In „Connectivity settings“ beide Dienste prüfen; die Property ID vergleichen. |
| In Partner Central fehlt „Connectivity settings“. | Die Unterkunft wird über einen größeren Vertriebspartner geführt, der die Verbindungen selbst verwaltet, oder der Zugang darf sie nicht verwalten. | Mit dem Hauptzugang anmelden oder den Support von Expedia über Partner Central fragen. |
| „Das Portal kann nicht aktiviert werden. Prüfen Sie, ob das Mapping vollständig ist.“ | Bei Expedia stehen Zimmer oder Raten, die nicht zugeordnet sind. | Zuordnen oder bei Expedia löschen, siehe [Mapping](mapping.md). |

## Was diese Seite nicht beschreibt

- Den Vertrag mit Expedia und alle übrigen Einstellungen von Partner Central.

## Verwandte Seiten

- [Channex beim Portal freischalten](extranet.md) – Überblick über alle Portale und die Vorbereitung eines Wechsels
- [Portale verbinden](portals.md) – das Portal in LeoFlex verbinden und aktivieren
- [Mapping](mapping.md) – Zimmer und Raten zuordnen
