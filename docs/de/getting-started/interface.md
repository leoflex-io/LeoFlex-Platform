---
titel: Die Oberfläche des Dashboards
kurzfassung: Wo im LeoFlex-Dashboard was steht – Kontextauswahl, Navigation, Kopfleiste mit Hilfe, Benachrichtigungen und Benutzermenü.
description: "Die Oberfläche des LeoFlex-Dashboards: Kontext Account oder Hotel, Navigation je Kontext, Kopfleiste mit Hilfe-Menü, Benachrichtigungen und Benutzermenü."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-21
---

# Die Oberfläche des Dashboards

Das Dashboard hat links die Navigation und rechts die geöffnete Seite. Welche Seiten die Navigation anbietet, hängt
vom gewählten **Kontext** ab: dem ganzen Account oder einem einzelnen Hotel.

![Die Seite „Module“ im Kontext „Account“. Rahmen 1 markiert das Feld „Kontext“, Rahmen 2 die Navigation, Rahmen 3 den Pfad „Alpenblick Hotels GmbH / Module“, Rahmen 4 die Symbole der Kopfleiste, Rahmen 5 den Seitentitel „Module“, Rahmen 6 die Schaltfläche „Neues Modul“.](bilder/interface-overview.png)

| Nr. | Bereich | Wofür |
| --- | --- | --- |
| 1 | Kontext | Wechselt zwischen dem Account und einem Hotel. |
| 2 | Navigation | Die Seiten des gewählten Kontexts. Ein Eintrag mit Pfeil klappt seine Unterseiten auf. |
| 3 | Pfad | Zeigt den Kontext und die geöffnete Seite. |
| 4 | Kopfleiste | Hilfe, Release Notes, Benachrichtigungen und Benutzermenü. |
| 5 | Seitentitel | Der Name der geöffneten Seite. |
| 6 | Seitenaktionen | Die Schaltflächen der Seite, hier „Neues Modul“. |

## Account und Hotel

LeoFlex trennt, was für das ganze Unternehmen gilt, von dem, was ein einzelnes Haus betrifft.

| Kontext | Was dort verwaltet wird |
| --- | --- |
| Account | Hotels, Module aller Häuser, Messaging (gilt für alle Häuser gemeinsam), Abrechnung, Vertrag, Berechtigungen, API-Zugang, Support |
| Hotel | Das Dashboard des Hauses und die Module, die für dieses Haus gebucht sind: Channel Manager, Smart Locks, Gästemeldungen, Zimmerzuweisung |

### Kontext wechseln

1. Das Feld „Kontext“ oben in der Navigation anklicken.
2. Das Hotel anklicken. Zurück zum Account führt der Eintrag „Account“.

![Die geöffnete Kontextauswahl mit dem Eintrag „Account“ und darunter, unter „Live“, den Hotels „Alpenblick Innsbruck“ (ALPB-INN, Rahmen 1) und „Alpenblick Salzburg“ (ALPB-SZG).](bilder/context-switch.png)

Bei vielen Hotels filtert das Suchfeld über der Liste nach Name oder Code. Die Hotels sind nach ihrem Status in
apaleo gruppiert: „Live“ für Häuser im Betrieb, „Test“ für Testhäuser.

## Die Navigation im Account

Was ein Benutzer sieht, hängt von seiner Rolle in apaleo ab. Einträge mit „nur Admin“ sieht nur, wer in apaleo
Account-Administrator ist.

| Eintrag | Inhalt | Sichtbar |
| --- | --- | --- |
| Dashboard | Übersicht mit den Widgets der aktiven Module | alle |
| Hotels | Die Hotels des Accounts aus apaleo | alle |
| Module | Alle gebuchten Module, Tarife und Monatsbeträge; neue Module aktivieren | nur Admin, sobald ein Modul gebucht ist |
| Webhook Queue | Eingehende Ereignisse aus apaleo und ihre Verarbeitung | nur Admin, sobald Webhooks eingerichtet sind |
| Messaging | Posteingang und Reservierungen des Messaging-Moduls | nur Admin, sobald Messaging gebucht ist |
| Account | „apaleo Berechtigungen“, „Benachrichtigungen“, „Vertrag“, „Datenschutz & Tracking“, „Support-Freigaben“ | „Benachrichtigungen“ alle, sonst nur Admin |
| Abrechnung | „Rechnungsprofile“ und „Abrechnung“ (Rechnungen) | nur Admin |
| API Zugang | Zugänge für eigene Programme an der LeoFlex-API | nur Admin |
| Protokolle | Die Protokolle der Account-Module, z. B. Messaging | sobald ein solches Modul gebucht ist |
| Einstellungen | Die Einstellungen der Account-Module, z. B. Messaging | sobald ein solches Modul gebucht ist |
| Support | Die Supportanfragen des Accounts, auch die anderer Benutzer, mit Antworten und Verlauf | alle |

## Die Navigation im Hotel

![Die Navigation im Kontext „Alpenblick Innsbruck“ mit den Einträgen Dashboard, Module, Gästemeldungen, Smart Locks, Channel Manager, Protokolle und Einstellungen.](bilder/hotel-navigation.png)

Die Navigation eines Hotels zeigt immer „Dashboard“ und „Module“. Jedes Modul, das für das Haus gebucht ist, fügt
seine Einträge hinzu: seine Seiten unter dem eigenen Namen, sein Protokoll unter „Protokolle“, seine Einstellungen
unter „Einstellungen“. Ein Hotel ohne gebuchte Module zeigt nur die beiden festen Einträge.

## Die Kopfleiste

Die Symbole rechts oben stehen auf jeder Seite.

| Symbol | Name | Wofür |
| --- | --- | --- |
| Fragezeichen | Support | Öffnet das Hilfe-Menü. |
| Geschenk | Release Notes | Neuerungen von LeoFlex. |
| Glocke | Benachrichtigungen | Die letzten Benachrichtigungen; die rote Zahl nennt die ungelesenen. |
| Person | Benutzermenü | Account, Benutzer, Sprache, Abmelden. |

### Hilfe-Menü

![Das geöffnete Hilfe-Menü auf der Seite „Module“ mit den Einträgen „Hilfe zu dieser Seite“, „Benutzerhandbuch“, „API Dokumentation“ und „Support anfragen“.](bilder/help-menu.png)

| Eintrag | Wofür |
| --- | --- |
| Hilfe zu dieser Seite | Öffnet die Stelle dieser Anleitung, die die offene Seite beschreibt, in einem neuen Fenster. Fehlt auf Seiten, die die Anleitung nicht beschreibt. |
| Benutzerhandbuch | Öffnet diese Anleitung in einem neuen Fenster, in der Sprache des Dashboards. |
| API Dokumentation | Die technische Beschreibung der LeoFlex-API für Entwickler. |
| Support anfragen | Schreibt eine Anfrage an den LeoFlex-Support, wahlweise mit Screenshot. Siehe [Supportanfrage senden](../help/support-request.md). |

In Dialogen und Reitern führen Fragen mit einem Pfeil-Symbol, etwa „Wie werden Zimmer und Raten zugeordnet?“, direkt
zur passenden Stelle dieser Anleitung.

### Benutzermenü

![Das geöffnete Benutzermenü: Account „Alpenblick Hotels GmbH“ (ALPB), Benutzer „Lena Moser“ mit E-Mail-Adresse und Rolle „Account Admin“, die Uhrzeit des Browsers, darunter „Systemstatus“, „Sprache wählen“ und „Von LeoFlex abmelden“.](bilder/user-menu.png)

| Bereich | Wofür |
| --- | --- |
| Account | Name und Code des apaleo-Accounts. |
| Benutzer | Name, E-Mail-Adresse und Rolle des angemeldeten Benutzers. |
| Uhrzeit des Browsers | Datum, Uhrzeit und Zeitzone, die der Computer meldet. |
| Systemstatus | Öffnet die Statusseite [status.leoflex.io](https://status.leoflex.io) mit dem Zustand aller Dienste von LeoFlex. |
| Sprache wählen | Stellt das Dashboard auf Deutsch oder Englisch. Die Wahl wird beim Benutzer gespeichert und gilt auch für die Benachrichtigungen. |
| Von LeoFlex abmelden | Beendet die Sitzung im Dashboard. Die Anmeldung bei apaleo selbst bleibt bestehen. |

## Menü ausblenden

„Menü ausblenden“ unten in der Navigation verkleinert sie auf die Symbole; die Seite bekommt mehr Platz. „Menü
einblenden“ an derselben Stelle stellt die volle Breite wieder her. Auf einem schmalen Bildschirm öffnet das Symbol
mit den drei Strichen links oben die Navigation.

## Was diese Seite nicht beschreibt

- Die einzelnen Seiten der Navigation: jede hat ihr eigenes Kapitel, siehe [Inhaltsverzeichnis](../).
- Die Rollen selbst: sie werden in apaleo vergeben, nicht in LeoFlex.

## Verwandte Seiten

- [Anmelden](sign-in.md) – mit dem apaleo-Konto ins Dashboard
- [Supportanfrage senden](../help/support-request.md) – Hilfe anfordern, mit Screenshot
