---
titel: Smart Locks
kurzfassung: Was das Modul Smart Locks tut, welche Hersteller die Tarife Standard und Premium anbinden, wo die Seiten des Moduls stehen und in welcher Reihenfolge es eingerichtet wird.
description: "Smart Locks in LeoFlex: PIN-Codes je apaleo-Reservierung auf die Schlösser, Tarif Standard mit NUKI und Tedee, Premium mit Seam, Reihenfolge der Einrichtung."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-08
---

# Smart Locks

Das Modul Smart Locks verbindet die PIN-fähigen Schlösser eines Hotels mit apaleo. Für jede Reservierung mit
zugewiesenem Zimmer schreibt LeoFlex einen PIN-Code auf das Schloss des Zimmers und auf die Schlösser der
Allgemeinbereiche (Haupteingang, Skiraum …). Der Code öffnet vom Anreisetag bis zum Abreisetag; danach löscht LeoFlex
ihn wieder vom Schloss. Dazu kommen Notfallcodes je Schloss und ein gemeinsamer Housekeeping-Code.

Das Modul wird je Hotel gebucht. Alle Seiten des Moduls im Dashboard sieht nur, wer in apaleo Account-Administrator ist.

## Tarife

Der Tarif entscheidet, welche Hersteller sich verbinden lassen.

| Tarif | Hersteller | Verbindungsarten |
| --- | --- | --- |
| Standard | NUKI, Tedee | NUKI: automatisch (Nuki Web) oder manuell mit API-Token; Tedee: automatisch |
| Premium | Seam – über Seam die Schlösser von 15 Herstellern, darunter Yale, Schlage und TTLock ([Liste](setup.md)) | automatisch über die Anmeldeseite von Seam |

Premium bietet ausschließlich Seam an, nicht zusätzlich NUKI und Tedee. Ein Hotel mit NUKI- oder Tedee-Schlössern bucht
Standard.

Beide Tarife rechnen je verbundenem Schloss und Monat ab, mindestens den Mindestbetrag des Tarifs. Jedes Schloss einer
Verbindung zählt, auch eines ohne Zuordnung zu einem Zimmer. Preise und Buchung: [Module](../account/modules.md).

## Wo das Modul im Dashboard steht

Alle Einträge stehen im Kontext des Hotels (Feld „Kontext“ oben in der Navigation).

| Navigation | Seite | Inhalt |
| --- | --- | --- |
| Smart Locks › Aufgabenqueue | [Status](status.md) | Verbindungen, Schlösser und die Aufträge an die Schlösser |
| Smart Locks › Zugangsverwaltung | [Codes](codes.md) | Reservierungscodes, Notfallcodes, Housekeeping-Code |
| Protokolle › Smart Locks | [Protokoll](logs.md) | Jeder Vorgang an einem Schloss mit Ergebnis |
| Einstellungen › Smart Locks | [Einrichten](setup.md), [Zuordnung](mapping.md), [In apaleo](apaleo.md) | Registerkarten „Mapping“, „Konfiguration“, „Verbindungen“, „apaleo-Einbindung“ |

## Einrichtung in dieser Reihenfolge

1. Smart Locks für das Hotel buchen ([Module](../account/modules.md)).
2. Beim Hersteller vorbereiten und die Verbindung herstellen ([Einrichten](setup.md)).
3. Jedes Schloss einem Zimmer oder einem Allgemeinbereich zuordnen ([Zuordnung](mapping.md)).
4. Vorlaufzeit, Uhrzeiten, Notfall- und Housekeeping-Codes festlegen ([Einrichten](setup.md#konfiguration)).
5. Die Einstellungen sperren ([Einrichten](setup.md#einstellungen-sperren-und-entsperren)).
6. Die Ansichten in apaleo freischalten ([In apaleo](apaleo.md)).

## Seiten dieses Kapitels

- [Einrichten](setup.md) – Hersteller vorbereiten, Verbindung herstellen, Konfiguration, Einstellungen sperren
- [Zuordnung](mapping.md) – Schlösser Zimmern und Allgemeinbereichen zuordnen
- [Status](status.md) – Verbindungen, Schlösser, Akkus und die Aufträge an die Schlösser
- [Codes](codes.md) – wie Gast-, Notfall- und Housekeeping-Codes entstehen, gelten und zum Gast kommen
- [In apaleo](apaleo.md) – die Registerkarte an der Reservierung, das Menü und die Dashboard-Kachel in apaleo
- [Protokoll](logs.md) – jeder Vorgang an einem Schloss, mit Fehlertext

## Was das Modul nicht tut

- Es öffnet und sperrt keine Schlösser aus der Ferne: Das Dashboard bietet dafür keine Schaltfläche.
- Es schickt dem Gast den Code nicht selbst. Der Code steht in apaleo und in LeoFlex zum Kopieren bereit; den Versand
  übernimmt das Hotel oder der KI-Concierge des Moduls Messaging, wenn er dafür freigegeben ist
  ([KI-Concierge](../messaging/ai-concierge.md)).
- Es verwaltet keine Schlüsselkarten und keine Schlösser ohne Tastenfeld (Keypad).

## Verwandte Seiten

- [Module](../account/modules.md) – Tarife buchen und kündigen
- [Benachrichtigungen](../account/notifications.md) – welche Smart-Lock-Ereignisse per E-Mail gemeldet werden
