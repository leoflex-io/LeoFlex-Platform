---
titel: Protokoll der Gästemeldung
kurzfassung: Das Protokoll der Gästemeldung lesen, durchsuchen und filtern – jede Übermittlung an den Anbieter mit Auslöser, Ablaufschritt, Meldeblatt, Status und Meldung.
description: "Protokoll der Gästemeldung: jede Übermittlung an den Anbieter mit Ausführung, Ablaufschritt, Meldeblatt, Status und Antwort lesen, durchsuchen und filtern."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Protokoll der Gästemeldung

Das Protokoll zeigt jede Übermittlung an den Anbieter: automatisch beim Check-in und Check-out, von Hand gesendet,
aktualisiert oder storniert. Hier steht, was der Anbieter auf eine Meldung geantwortet hat.

## Voraussetzungen

- Die Gästemeldung ist für das Hotel gebucht.
- Der Benutzer ist in apaleo Account-Administrator.

## Protokoll öffnen

1. Oben in der Navigation das Hotel als Kontext wählen.
2. „Protokolle“ › „Gästemeldung“ anklicken.

Aus der Seite „Gästemeldungen“ führt „Protokoll anzeigen“ im Aktionsmenü einer Reservierung direkt hierher, schon
gefiltert. Die neuesten Einträge stehen oben.

![Das Protokoll „Gästemeldung“ von Alpenblick Innsbruck. Rahmen 1 markiert das Suchfeld „Protokolle durchsuchen“ und die Schaltfläche „Filter“, Rahmen 2 den aufgeklappten Bereich einer Zeile mit „Ausführung: Manuell gesendet, Check-in“ und „Meldeblatt: 120245“, Rahmen 3 den Status „Abgeschlossen“ derselben Zeile, Rahmen 4 den Protokolltext „The provider did not answer in time.“ mit „Check-in / Reservation/Send“ der ersten Zeile.](bilder/logs-overview.png)

| Nr. | Bereich | Wofür |
| --- | --- | --- |
| 1 | Suche und Filter | Einträge suchen; nach Status und Ausführung filtern. |
| 2 | Ausführung und Meldeblatt | Wie die Übermittlung ausgelöst wurde und unter welcher Nummer. Bei schmalem Fenster hinter dem Pfeil am Zeilenanfang. |
| 3 | Status | Das Ergebnis der Übermittlung. |
| 4 | Protokoll | Die Meldung des Anbieters oder der Ablaufschritt, darunter Schritt, Ereignis und Fehlercode. |

## Spalten

| Spalte | Inhalt |
| --- | --- |
| Zeitpunkt | Datum und Uhrzeit der Übermittlung. |
| Ausführung | Wer sie ausgelöst hat, siehe nächste Tabelle; darunter der Ablaufschritt: „Check-in“, „Check-out“, „Check-in rückgängig“ oder „Voranmeldung“. |
| Reservierung | Die Reservierungsnummer; bei einer Reisegruppe darunter deren Kennung. |
| Hauptgast | Der Name des Hauptgastes. |
| Meldeblatt | Die Meldeblatt-Nummer; „-“, wenn keine vergeben wurde. |
| Status | „Neu“, „Abgeschlossen“, „Warnung“ oder „Fehlgeschlagen“. |
| Protokoll | Die Meldung des Anbieters; ohne Meldung der Ablaufschritt. Darunter Schritt, Ereignis aus apaleo und gegebenenfalls ein Fehlercode. |

Die Meldungen schreiben Anbieter und Verarbeitung meist auf Englisch, auch in der deutschen Oberfläche.

### Ausführung

| Ausführung | Bedeutung |
| --- | --- |
| „Webhook“ | Automatisch, weil apaleo ein Ereignis gemeldet hat, z. B. einen Check-in. |
| „Manuell gesendet“ | Jemand hat „Meldung senden“, „Registrieren“ oder „Voranmeldung“ angeklickt. |
| „Manuell erneut gesendet“ | Eine Meldung wurde erneut gesendet. |
| „Manuell aktualisiert“ | Jemand hat „Meldung aktualisieren“ angeklickt. |
| „Manuell storniert“ | Jemand hat „Meldung stornieren“ angeklickt. |
| „Automatisch einzeln gemeldet“ | LeoFlex hat das letzte verbliebene Mitglied einer Reisegruppe einzeln gemeldet, weil die übrigen nicht angereist sind oder storniert haben. |
| „Automatisch aktualisiert“ | LeoFlex hat die Meldung einer Reisegruppe ohne No-Shows oder stornierte Reservierungen aktualisiert. |
| „Automatisch storniert“ | LeoFlex hat eine Meldung storniert, weil die Reservierung zum No-Show wurde oder storniert ist. |

### Status

| Status | Bedeutung | Was tun |
| --- | --- | --- |
| „Neu“ | Die Übermittlung läuft noch. | Warten. |
| „Abgeschlossen“ | Der Anbieter hat die Übermittlung angenommen. | Nichts. |
| „Warnung“ | Verarbeitet, aber mit einem Hinweis, z. B. das Ereignis eines Reisegruppen-Mitglieds, für das nichts gesendet wird, weil die Gruppe gemeinsam gemeldet ist. | Den Text unter „Protokoll“ lesen. |
| „Fehlgeschlagen“ | Der Anbieter hat abgelehnt oder war nicht erreichbar. Automatische Übermittlungen wiederholt LeoFlex etwa alle 30 Minuten. | Grund beheben, dann unter [Gästemeldungen](status.md) „Meldung senden“. |

## Suchen und filtern

1. In „Protokolle durchsuchen“ eine Reservierungsnummer, einen Namen oder eine Meldeblatt-Nummer eintippen.
2. Für Filter „Filter“ anklicken und „Status“ oder „Ausführung“ wählen.
3. Die gewünschten Werte anklicken. „Alles auswählen“ und „Auswahl löschen“ wirken auf den geöffneten Filter.

Jeder aktive Filter steht als Chip unter der Suche; „Alle Filter entfernen“ entfernt alle.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Für dieses Hotel ist aktuell keine aktive Gästemeldung vorhanden.“ | Das Modul ist für das Hotel nicht aktiv. | Unter „Module“ prüfen, siehe [Module aktivieren und verwalten](../account/modules.md). |
| „Die Protokolle der Gästemeldung konnten nicht geladen werden.“ | LeoFlex war nicht erreichbar. | „Erneut versuchen“ anklicken. |
| „Keine Protokolle passen zum aktuellen Filter.“ | Die Filter schließen alle Einträge aus. | „Alle Filter entfernen“ anklicken. |

## Was diese Funktion nicht tut

- Das Protokoll sendet nichts; Meldungen werden unter [Gästemeldungen](status.md) gesendet.
- Es zeigt keine Gästedaten außer dem Namen des Hauptgastes.

## Verwandte Seiten

- [Gästemeldungen](status.md) – Meldestatus und Aktionen
- [Benachrichtigungen](../account/notifications.md) – über fehlgeschlagene Meldungen informiert werden
