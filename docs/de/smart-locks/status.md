---
titel: Status der Smart Locks
kurzfassung: Die Seite „Aufgabenqueue“ – Verbindungen, erreichbare Schlösser und jeder Auftrag, den LeoFlex an ein Schloss schickt, mit Status, Filtern und Eingriffen; dazu wo Akku und Verbindung sonst stehen.
description: "Status der Smart Locks unter „Aufgabenqueue“: Verbindungen, erreichbare Schlösser, jeder Auftrag mit Status, Filtern und Eingriffen; Akku und Verbindung."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Status der Smart Locks

Jede Änderung an einem Schloss ist ein Auftrag: Code erstellen, Code aktualisieren, Code löschen, Löschung prüfen.
Die Seite „Smart Locks“ › „Aufgabenqueue“ zeigt oben den Zustand der Verbindungen und Schlösser und darunter alle
Aufträge des Hotels. Hier ist zu sehen, ob ein Code auf dem Schloss angekommen ist, und hier lässt sich ein
gescheiterter Auftrag wiederholen.

## Voraussetzungen

- Smart Locks ist für das Hotel gebucht und mindestens eine Verbindung besteht ([Einrichten](setup.md)).
- Der Benutzer ist in apaleo Account-Administrator.

## Die Kennzahlen

![Die Seite „Aufgabenqueue“. Rahmen 1 markiert die Kachel „Verbindungen“ mit 2 und den Namen „NUKI: Haupthaus“ und „Tedee: Anbau“, Rahmen 2 „SmartLocks“ mit 11, Rahmen 3 „In Arbeit“ mit 1, Rahmen 4 „Geplant“ mit 3, Rahmen 5 „Fehlgeschlagen“ mit 1. Darunter Suchfeld, „Filter“ und die Tabelle der Aufträge.](bilder/status-overview.png)

| Nr. | Kachel | Bedeutung |
| --- | --- | --- |
| 1 | Verbindungen | Anzahl der aktiven Verbindungen; daneben Hersteller und Name der ersten beiden, „+ 1 weitere“ usw. für alle anderen. |
| 2 | SmartLocks | Anzahl der Schlösser, die gerade erreichbar sind. Ist die Kachel breit genug, stehen daneben „online“ und wie viele Schlösser aktiviert, deaktiviert und offline sind. |
| 3 | In Arbeit | Aufträge, die LeoFlex gerade ausführt oder die fällig sind. |
| 4 | Geplant | Aufträge mit einem späteren Termin, dazu Aufträge, deren nächster Versuch geplant ist. |
| 5 | Fehlgeschlagen | Aufträge, die nach allen Versuchen gescheitert sind. |

Eine Kachel mit einem Wert über 0 ist farbig hinterlegt. Die Seite aktualisiert sich selbst, sobald sich ein Auftrag
ändert; „Aktualisieren“ rechts oben lädt sie sofort neu.

## Die Aufträge

| Spalte | Inhalt |
| --- | --- |
| Empfangen | Wann der Auftrag angelegt wurde. Die Tabelle ist danach sortiert, der neueste oben. |
| Ziel | Das Schloss und darunter Hersteller und Name der Verbindung. |
| Typ | „Code erstellen“, „Code aktualisieren“, „Code löschen“, „Löschung prüfen“ (bei NUKI: ob der Code wirklich vom Schloss ist), „Bereinigung prüfen“. |
| PIN-Typ | „Reservierungscode“, „Notfallcode“ oder „Housekeeping-Code“, darunter der Name des Codes (beginnt mit `LF_`). |
| Reservierung | Die Reservierungsnummer aus apaleo. |
| Status | siehe unten |

Bei einem Fenster von üblicher Breite stehen „PIN-Typ“ und „Reservierung“ nicht in der Tabelle: Der Pfeil links in der
Zeile klappt sie auf.

| Status | Bedeutung |
| --- | --- |
| Geplant | Der Auftrag wartet auf seinen Termin, z. B. ein Gastcode zwei Tage vor der Anreise. Beim Darüberfahren steht „Geplante Ausführung:“ mit Datum. |
| Wartend | Der Auftrag ist fällig und kommt als Nächstes dran. |
| In Arbeit | LeoFlex schreibt gerade auf das Schloss. |
| Wiederholung geplant | Ein Versuch ist gescheitert; der nächste ist geplant (Zeitpunkt beim Darüberfahren). |
| Abgeschlossen | Das Schloss hat den Auftrag ausgeführt. |
| Fehlerhaft | Alle Versuche sind gescheitert. Beim Darüberfahren steht der Fehlertext des Herstellers. |
| Abgebrochen | Jemand hat den Auftrag abgebrochen, oder er wurde überflüssig, etwa weil die Reservierung storniert wurde. |

Jeder Auftrag hat drei Versuche. Scheitert die Erstellung eines Gastcodes nach allen Versuchen, nimmt LeoFlex sie bis
zum Beginn der Gültigkeit stündlich wieder auf. Ist der Code zwei Stunden vor Beginn noch nicht auf dem Schloss, meldet
LeoFlex das dem Team ([Benachrichtigungen](../account/notifications.md)).

## Einen Auftrag bearbeiten

1. In der Zeile des Auftrags das Menü mit den drei Punkten anklicken.
2. Den Eintrag wählen.

![Die aufgeklappte Zeile eines Auftrags „Code erstellen“ für Zimmer 109 mit Status „Fehlerhaft“ und das geöffnete Menü mit „Zum Protokoll“, „Wiederholen“ und „Fertigmelden“; darunter beginnen die aufgeklappten Felder „PIN-Typ“ und „Reservierung“.](bilder/status-job-menu.png)

| Eintrag | Erscheint bei | Wirkung |
| --- | --- | --- |
| Zum Protokoll | jedem Auftrag | Öffnet das [Protokoll](logs.md), gefiltert auf diesen Auftrag. |
| Jetzt ausführen | Geplant, Wartend, Wiederholung geplant | Führt den Auftrag sofort aus statt zu seinem Termin. |
| Wiederholen | Fehlerhaft, Abgebrochen | Führt den Auftrag erneut aus, mit neuen Versuchen. |
| Abbrechen | Geplant, Wartend, Wiederholung geplant | Der Auftrag wird nicht ausgeführt. |
| Fertigmelden | Fehlerhaft | Markiert den Auftrag als erledigt, ohne das Schloss anzufassen. Nach der Bestätigung im Dialog „Job fertigmelden“ mit „Jetzt fertigmelden“ ist das endgültig. Tipp: nur, wenn das Problem am Schloss von Hand gelöst ist, z. B. der Code in der App des Herstellers angelegt wurde. |

## Suchen und filtern

- Das Suchfeld „Suche nach Reservierung, Gerät oder Fehler“ findet Reservierungsnummer, Schlossname und Fehlertext.
- „Filter“ schränkt nach „Status“, „Aktionstyp“ und „Provider“ ein. Gewählte Filter stehen als Chips über der
  Tabelle; das Kreuz am Chip entfernt einen, „Alle Filter entfernen“ alle.

Der Filter „Provider“ bietet die Hersteller an, die LeoFlex dem Hotel anbietet: im Tarif Standard NUKI und Tedee, im
Tarif Premium Seam.

## Akku und Verbindung

| Was | Wo |
| --- | --- |
| Akku je Schloss, Keypad-Akku | Registerkarte „Mapping“, Spalte „Akkustand“ ([Zuordnung](mapping.md#akkustand)); Registerkarte an der Reservierung in apaleo ([In apaleo](apaleo.md)) |
| Schloss erreichbar oder nicht | Registerkarte „Mapping“, Spalte „Status“; Kachel „SmartLocks“ hier |
| Verbindung zum Hersteller | Registerkarte „Verbindungen“ ([Einrichten](setup.md#verbindungen-verwalten)); Kachel „Verbindungen“ hier |
| Meldung bei schwachem Akku, offline gegangenem Schloss, abgelaufener Verbindung | [Benachrichtigungen](../account/notifications.md) |

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Keine ausstehenden Jobs.“ | Es gibt noch keinen Auftrag – noch keine Reservierung mit zugeordnetem Zimmer. | – |
| „Keine Jobs für die aktuellen Filter gefunden.“ | Die Filter schließen alles aus. | „Alle Filter entfernen“. |
| „Dieser Auftrag existiert nicht mehr. Die Liste wurde aktualisiert.“ | Der Auftrag war schon erledigt oder entfernt. | – |
| „Job konnte nicht erneut ausgeführt werden.“ | LeoFlex konnte den Auftrag nicht annehmen. | Seite aktualisieren und erneut versuchen. |
| Status „Fehlerhaft“ mit „Lock is disconnected“ o. Ä. | Das Schloss oder seine Bridge ist offline. | Schloss und Bridge in der App des Herstellers prüfen, dann „Wiederholen“. |

## Was diese Seite nicht tut

- Sie öffnet und sperrt keine Schlösser.
- Sie zeigt keine PIN-Codes; die stehen unter [Codes](codes.md).

## Verwandte Seiten

- [Protokoll](logs.md) – jeder einzelne Schritt eines Auftrags
- [Codes](codes.md) – die Codes, die diese Aufträge schreiben
