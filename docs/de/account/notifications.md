---
titel: Benachrichtigungen
kurzfassung: Festlegen, welche Ereignisse LeoFlex im Dashboard und per E-Mail meldet, und die Benachrichtigungen unter der Glocke lesen und löschen.
description: "Benachrichtigungen in LeoFlex einstellen: je Ereignis wählen, ob es im Dashboard oder per E-Mail kommt; Meldungen unter der Glocke lesen und löschen."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Benachrichtigungen

LeoFlex meldet Ereignisse wie eine neue Buchung, eine fehlgeschlagene Gästemeldung oder eine schwache Schlossbatterie
auf zwei Wegen: unter der Glocke im Dashboard und per E-Mail. Auf der Seite „Benachrichtigungen“ legt jeder Benutzer
für sich fest, welche Ereignisse er auf welchem Weg bekommt.

## Voraussetzungen

- Angemeldet. Die Seite sehen alle Benutzer; die Einstellungen gelten nur für den angemeldeten Benutzer.

## Einstellungen

1. In der Navigation „Account“ aufklappen und „Benachrichtigungen“ anklicken.
2. Eine Gruppe anklicken, um ihre Benachrichtigungen zu sehen. Es ist immer eine Gruppe aufgeklappt.
3. In der Zeile einer Benachrichtigung die Schalter „Dashboard“ und „E-Mail“ an- oder ausschalten. LeoFlex speichert
   jede Änderung sofort.

![Die Seite „Benachrichtigungen“ mit der aufgeklappten Gruppe „Core-Benachrichtigungen“ (11 von 11 Benachrichtigungen) und Zeilen wie „Rechnungsprofil angelegt“ und „API Key erstellt“ mit je einem Schalter für Dashboard und E-Mail. Rahmen 1 markiert das Suchfeld, Rahmen 2 den Kopf der Gruppe, Rahmen 3 die Spalte „Dashboard“, Rahmen 4 die Spalte „E-Mail“.](bilder/notifications-settings.png)

| Nr. | Bereich | Wofür |
| --- | --- | --- |
| 1 | Suchen | Filtert die Benachrichtigungen nach Name und Beschreibung. |
| 2 | Gruppe | „Core-Benachrichtigungen“ für Ereignisse der Plattform, dazu eine Gruppe je aktivem Modul. Rechts: wie viele Benachrichtigungen der Gruppe die Suche zeigt. |
| 3 | Dashboard | An: die Benachrichtigung erscheint unter der Glocke. |
| 4 | E-Mail | An: LeoFlex sendet sie per E-Mail. |

Ein grauer, gesperrter Schalter heißt: Diese Benachrichtigung gibt es auf diesem Weg nicht.

### Die Gruppen

| Gruppe | Beispiele |
| --- | --- |
| Core-Benachrichtigungen | Rechnungsprofil angelegt, bearbeitet oder gelöscht; Zahlungsart zugeordnet; API Key erstellt, bearbeitet oder gelöscht; neues Support-Ticket und Antwort darauf; Webhook-Payload unsigniert oder mit Signaturfehler. |
| Channel Manager | Unbekannte OTA-Leistung, manuelle Rückerstattung offen, VKK-Belastung fehlgeschlagen, Reservierung direkt in apaleo storniert. |
| Smart Locks | Code konnte nicht erstellt werden, Batterie schwach, Schloss offline. |
| Automatische Zimmerzuweisung | Zuweisung fehlgeschlagen oder mit Warnung. |
| Gästemeldung | Übermittlung fehlgeschlagen, Meldenummernblock geht zur Neige. |

Welche Benachrichtigungen eine Gruppe hat, nennt ihre Liste; jede Zeile beschreibt unter dem Namen, wann sie kommt.
Die Gruppe eines Moduls erscheint, sobald das Modul aktiv ist.

## Die Glocke

Die Glocke rechts oben zeigt mit einer roten Zahl die ungelesenen Benachrichtigungen.

1. Die Glocke anklicken. Rechts öffnet sich die Liste „Benachrichtigungen“, neueste zuerst.
2. Eine Benachrichtigung anklicken: LeoFlex öffnet die Seite, die sie betrifft, sofern es eine gibt.

![Die geöffnete Liste „Benachrichtigungen“ mit „1 ungelesen“: „Neue Buchung von Booking.com“ (vor 33 Minuten, hervorgehoben) und „Rechnung November 2026 erstellt“ (vor 1 Tag); unten „Alle löschen“ und „Einstellungen öffnen“.](bilder/notifications-inbox.png)

| Element | Wofür |
| --- | --- |
| Hervorgehobene Zeile | Eine ungelesene Benachrichtigung. Fünf Sekunden nach dem Öffnen der Liste gelten alle als gelesen. |
| Papierkorb am Zeilenende | „Benachrichtigung löschen“: entfernt die eine Benachrichtigung. Er erscheint beim Darüberfahren. |
| Alle löschen | Leert die Liste. |
| Einstellungen öffnen | Öffnet die Seite „Benachrichtigungen“. |

Benachrichtigungen erscheinen in der Sprache, die im Benutzermenü unter „Sprache wählen“ eingestellt ist.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Die Benachrichtigungseinstellung konnte nicht gespeichert werden.“ | Die Änderung kam nicht an. | Den Schalter erneut anklicken. |
| „Die Benachrichtigungseinstellungen konnten nicht geladen werden.“ | Die Seite war nicht abrufbar. | „Erneut versuchen“ bzw. die Seite neu laden. |
| „Keine Benachrichtigungseinstellungen für den aktuellen Filter gefunden.“ | Die Suche trifft nichts. | Das Suchfeld leeren. |

## Was diese Funktion nicht tut

- Benachrichtigungen für andere Benutzer einstellen: jeder Benutzer stellt seine eigenen ein.
- Gäste benachrichtigen: Nachrichten an Gäste laufen über das Messaging-Modul.

## Verwandte Seiten

- [Die Oberfläche](../getting-started/interface.md) – Glocke und Benutzermenü in der Kopfleiste
