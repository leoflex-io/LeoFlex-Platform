---
titel: Gästemeldung
kurzfassung: Was die elektronische Gästemeldung tut, welche Anbieter es je Land gibt, wann LeoFlex meldet und wo Einrichtung, Übersicht und Protokoll stehen.
description: "Gästemeldung in LeoFlex: Gäste aus apaleo beim Check-in und Check-out an feratel, Neuhold oder myWinTOP melden; Anbieter je Land und Seiten des Moduls."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Gästemeldung

Die Gästemeldung übermittelt die Meldedaten jedes Aufenthalts an das Meldesystem, das die Gemeinde oder der
Tourismusverband des Hotels vorgibt. LeoFlex nimmt die Daten aus der Reservierung in apaleo und meldet beim Check-in
und beim Check-out von selbst. Das Modul wird je Hotel gebucht, im Tarif Standard.

## Anbieter

Welcher Anbieter in Frage kommt, hängt vom Land des Hotels in apaleo ab. Das Modul gibt es für Hotels in Österreich,
Deutschland und der Schweiz.

| Anbieter in LeoFlex | Länder |
| --- | --- |
| Feratel Deskline | Österreich, Deutschland, Schweiz |
| Neuhold Datensysteme GmbH | Österreich |
| myWinTOP eMeldeschein | Deutschland |

Je Hotel gilt genau ein Anbieter. Er wird in den [Einstellungen](setup.md) gewählt.

## Wann LeoFlex meldet

| Ereignis in apaleo | Was LeoFlex tut |
| --- | --- |
| Check-in | Sendet die Meldung mit einer neuen Meldeblatt-Nummer, noch ohne Abreise. Status „Grunddaten gesendet“. |
| Check-out | Ergänzt dieselbe Meldung um die tatsächliche Abreise. Status „Meldung erfolgreich“. |
| Check-in rückgängig | Storniert die Meldung. Der nächste Check-in bekommt eine neue Nummer. |
| No-Show oder Storno | Nimmt zurück, was schon gesendet war, z. B. eine Voranmeldung. |

Eine Reservierung, deren Pflichtangaben fehlen, meldet LeoFlex nicht; sie steht unter „Gästemeldungen“ mit
„Daten unvollständig“. Lehnt der Anbieter eine automatische Meldung ab oder ist er nicht erreichbar, versucht
LeoFlex es etwa alle 30 Minuten erneut, bis die Meldung durchgeht oder jemand sie von Hand sendet.

Von Hand lässt sich jede Meldung auch früher senden, aktualisieren oder stornieren, siehe
[Gästemeldungen](status.md).

## Welche Daten LeoFlex verwendet

LeoFlex liest die Gästedaten für jede Meldung neu aus apaleo und speichert keine Adressen oder Ausweisnummern. Behalten
werden nur der Stand der Meldung, die Meldeblatt-Nummer, der Name des Hauptgastes und das Protokoll der Übermittlungen.
Wer Gästedaten in LeoFlex ändert, ändert sie in apaleo.

## Wo die Seiten stehen

Alle Seiten stehen in der Navigation des Hotels und sind nur für Benutzer sichtbar, die in apaleo
Account-Administrator sind.

| Navigation | Seite |
| --- | --- |
| „Gästemeldungen“ | Alle Reservierungen und Reisegruppen eines Zeitraums mit ihrem Meldestatus |
| „Einstellungen“ › „Gästemeldungen“ | Anbieter, Zugangsdaten, Meldenummernblock, Feldmatrix, Farben, apaleo |
| „Protokolle“ › „Gästemeldung“ | Jede Übermittlung mit Ergebnis |

In apaleo gibt es zusätzlich die Registerkarte „Gästemeldung“ an jeder Reservierung, siehe [In apaleo](apaleo-tab.md).

## Seiten dieses Kapitels

| Seite | Inhalt |
| --- | --- |
| [Einrichten](setup.md) | Anbieter wählen, Gemeinde- und Betriebsnummer, Zugangsdaten, Meldenummernblock, Feldmatrix, Einstellungen sperren |
| [Gästemeldungen](status.md) | Meldestatus lesen, Gästedaten ergänzen, Meldungen senden, aktualisieren, stornieren, Reisegruppen |
| [In apaleo](apaleo-tab.md) | Die Registerkarte „Gästemeldung“ an der Reservierung, das Menü „Gästemeldungen“ und die Widgets in apaleo |
| [Protokoll](logs.md) | Jede Übermittlung mit Auslöser, Meldeblatt, Status und Meldung des Anbieters |

## Erste Schritte

1. Den Anbieter einrichten und speichern, siehe [Einrichten](setup.md).
2. Die Einstellungen sperren, damit niemand sie unabsichtlich ändert.
3. Die Registerkarte in apaleo aktivieren, damit die Rezeption die Gästedaten dort ergänzt, siehe
   [In apaleo](apaleo-tab.md).
4. Täglich unter „Gästemeldungen“ prüfen, ob Reservierungen mit „Daten unvollständig“ oder „Meldungsfehler“ stehen.

## Benachrichtigungen und Widgets

- Unter „Account“ › „Benachrichtigungen“ legt jeder Benutzer fest, worüber er informiert wird: „Meldenummernblock fast
  erschöpft“, „Gästedaten unvollständig“, „Gästedaten mit Warnhinweis“, „Gästemeldung mit Warnung“ und
  „Gästemeldung fehlgeschlagen“. Siehe [Benachrichtigungen](../account/notifications.md).
- Für das Dashboard gibt es die Widgets „Meldestatus“, „Meldestatistik“ und „Offene Meldungen“. Siehe
  [Das Dashboard](../getting-started/dashboard.md).

## Was dieses Modul nicht tut

- Es ersetzt nicht die Anmeldung beim Anbieter: den Zugang und die Freigabe der Software erteilen Gemeinde,
  Tourismusverband oder Anbieter.
- Es berechnet keine Ortstaxe und erstellt keine Gästekarten.
- Es meldet keine Gäste, die nicht in apaleo erfasst sind.
